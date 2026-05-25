# Banco Vetorizado para IA — PostgreSQL + pgvector

> **Infraestrutura Plug & Play** de banco de dados vetorizado para projetos de IA com busca semântica e RAG (Retrieval-Augmented Generation).
>
> Clone → Execute um comando → Banco pronto para qualquer projeto de IA.

---

## Arquitetura da Solução

```
┌─────────────────────────────────────────────┐
│              Docker Compose                 │
│                                             │
│  ┌─────────────────────────────────────┐    │
│  │   Container: ia-vector-db           │    │
│  │   Imagem: pgvector/pgvector:pg16    │    │
│  │                                     │    │
│  │   PostgreSQL 16                     │    │
│  │   + Extensão pgvector               │    │
│  │                                     │    │
│  │   Porta: 5432 ──────────────────────┼────┼──► localhost:5432
│  └─────────────────────────────────────┘    │
│                                             │
│  Volumes:                                   │
│  pg_data ──► /var/lib/postgresql/data       │
│  init.sql ──► /docker-entrypoint-initdb.d/  │
└─────────────────────────────────────────────┘
```

**Por que `pgvector/pgvector:pg16` e não `postgres:latest`?**
A imagem `postgres:latest` não inclui o pgvector — seria necessário compilar a extensão em C manualmente. A imagem `pgvector/pgvector:pg16` já vem com tudo configurado e pronto.

---

## Como Subir a Infraestrutura

```bash
docker-compose up -d
```

O flag `-d` executa os containers em modo *detached* (background). Na primeira execução, o Docker irá:
1. Baixar a imagem `pgvector/pgvector:pg16`
2. Criar o volume de dados `pg_data`
3. Iniciar o container `ia-vector-db`
4. Executar automaticamente o `init.sql` (cria a extensão e a tabela de exemplo)

---

## Como Destruir a Infraestrutura

```bash
docker-compose down -v
```

O flag `-v` remove também o **volume de dados** — útil para reiniciar do zero (forçar re-execução do `init.sql`). Omita o `-v` se quiser preservar os dados entre reinicializações.

---

## Credenciais Padrão

| Parâmetro | Valor |
|-----------|-------|
| Host | `localhost` |
| Porta | `5432` |
| Usuário | `admin` |
| Senha | `senha123` |
| Banco de dados | `vector_db` |

---

## Verificações Pós-Inicialização

### 1. Verificar se o container está rodando

```bash
docker ps
```

Você deve ver `ia-vector-db` com status `Up`.

### 2. Verificar se a extensão pgvector está ativa

```bash
docker exec ia-vector-db psql -U admin -d vector_db -c "\dx"
```

A saída deve conter `vector` na lista de extensões instaladas:

```
                             List of installed extensions
  Name   | Version |   Schema   |                    Description
---------+---------+------------+----------------------------------------------------
 plpgsql | 1.0     | pg_catalog | PL/pgSQL procedural language
 vector  | 0.8.x   | public     | vector data type and ivfflat and hnsw access methods
```

### 3. Verificar a tabela de exemplo criada

```bash
docker exec ia-vector-db psql -U admin -d vector_db -c "\dt"
```

Deve exibir a tabela `documents` criada pelo `init.sql`.

### 4. Acessar o banco interativamente (psql)

```bash
docker exec -it ia-vector-db psql -U admin -d vector_db
```

---

## Estrutura do Repositório

```
.
├── docker-compose.yml   # Orquestração do container PostgreSQL + pgvector
├── init.sql             # Script de inicialização (extensão + tabela de embeddings)
└── README.md            # Documentação completa do projeto
```

### `docker-compose.yml`
Define o serviço `pgvector-db` com:
- Imagem `pgvector/pgvector:pg16` (PostgreSQL 16 com pgvector pré-compilado)
- Variáveis de ambiente para credenciais
- Mapeamento de porta `5432:5432`
- Volume persistente `pg_data` para os dados
- Volume bind do `init.sql` para execução automática na primeira inicialização

### `init.sql`
Executado automaticamente pelo PostgreSQL na primeira vez que o container sobe:
- `CREATE EXTENSION IF NOT EXISTS vector` — ativa o pgvector
- Cria a tabela `documents` com coluna `embedding vector(1536)` (dimensão padrão OpenAI/compatível)
- Cria índice `ivfflat` para buscas vetoriais eficientes com distância cosseno

---

### O que são Embeddings?

Embeddings são **representações numéricas de texto** (ou imagens/áudio) na forma de vetores de alta dimensão. Palavras ou frases com significados parecidos ficam **matematicamente próximas** no espaço vetorial.

```
"gato persegue rato"    → [0.12, -0.45, 0.83, ..., 0.21]  (1536 números)
"felino caça roedor"    → [0.11, -0.43, 0.81, ..., 0.20]  ← próximo!
"eu gosto de sanduíche" → [-0.67, 0.92, -0.14, ..., 0.55] ← distante
```

### O que é RAG?

**RAG (Retrieval-Augmented Generation)** é uma técnica que combina busca vetorial com geração de texto:

```
1. PRÉ-PROCESSAMENTO
   Documento → Modelo de Embedding → Vetor → Salvo no banco (pgvector)

2. CONSULTA
   Pergunta do usuário → Vetor → Busca por similaridade → Top-N documentos relevantes

3. GERAÇÃO
   Documentos relevantes + Pergunta → LLM (GPT, Gemini...) → Resposta precisa e contextualizada
```

### Por que pgvector?

| Solução | Problema |
|---------|----------|
| CSV / arquivo local | Não escala, sem busca eficiente |
| PostgreSQL puro | Sem suporte nativo a vetores |
| **pgvector + PostgreSQL** | Busca vetorial eficiente dentro do banco relacional |

O pgvector adiciona o tipo de dado `vector` e operadores de distância:
- `<->` — Distância Euclidiana
- `<#>` — Produto interno negativo
- `<=>` — **Distância Cosseno** (mais usada com embeddings normalizados)

---

## Troubleshooting

| Erro | Causa | Solução |
|------|-------|---------|
| `Port 5432 is already in use` | PostgreSQL rodando localmente na máquina | Mude para `5433:5432` no `docker-compose.yml` |
| `extension "vector" does not exist` | Usou a imagem `postgres:latest` | Troque para `pgvector/pgvector:pg16` |
| `init.sql` não foi executado / tabela não existe | Container já existia de execução anterior | `docker-compose down -v && docker-compose up -d` |
| `Connection refused` ao conectar | PostgreSQL demora ~5s para inicializar | Aguarde e tente novamente |
| `docker: command not found` | Docker não instalado | Instale o [Docker Desktop](https://www.docker.com/products/docker-desktop/) |

---