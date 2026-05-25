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

## Testes e Resultados Obtidos

Esta seção registra os testes executados no ambiente local para comprovar que a infraestrutura foi criada corretamente, que o container subiu em background, que o pgvector está ativo e que o `init.sql` executou a criação da tabela de exemplo.

### 1. Subida do container

Comando executado:

```bash
docker-compose up -d
```

Resultado obtido:

```text
[+] up 3/3
 ✔ Network banco_vetorizado_para_ia_default Created
 ✔ Volume banco_vetorizado_para_ia_pg_data  Created
 ✔ Container ia-vector-db                   Started
```

O resultado confirma que a rede Docker foi criada, o volume persistente `pg_data` foi gerado e o container `ia-vector-db` iniciou corretamente.

> Observação: durante a execução apareceu o aviso de que o atributo `version` no `docker-compose.yml` está obsoleto. Esse aviso não impede a execução do projeto, apenas indica que versões mais novas do Docker Compose ignoram esse campo.

### 2. Verificação do container em execução

Comando executado:

```bash
docker ps
```

Resultado obtido:

```text
CONTAINER ID   IMAGE                    COMMAND                  STATUS              NAMES
9a2a94b0d710   pgvector/pgvector:pg16   "docker-entrypoint.s…"   Up About a minute   ia-vector-db
```

O resultado confirma que o container está ativo e utilizando a imagem correta `pgvector/pgvector:pg16`.

### 3. Verificação da extensão pgvector

Comando executado:

```bash
docker exec ia-vector-db psql -U admin -d vector_db -c "\dx"
```

Resultado obtido:

```text
List of installed extensions
  Name   | Version |   Schema   | Description
---------+---------+------------+------------------------------------------------------
 plpgsql | 1.0     | pg_catalog | PL/pgSQL procedural language
 vector  | 0.8.2   | public     | vector data type and ivfflat and hnsw access methods
(2 rows)
```

O resultado confirma que a extensão `vector` está instalada e ativa no banco `vector_db`. Isso valida o principal requisito da atividade, pois o PostgreSQL está pronto para armazenar embeddings e realizar buscas vetoriais.

### 4. Verificação da tabela criada pelo init.sql

Comando executado:

```bash
docker exec ia-vector-db psql -U admin -d vector_db -c "\dt"
```

Resultado obtido:

```text
List of relations
 Schema |   Name    | Type  | Owner
--------+-----------+-------+-------
 public | documents | table | admin
(1 row)
```

O resultado confirma que o arquivo `init.sql` foi executado corretamente na primeira inicialização e criou a tabela `documents`.

### 5. Verificação dos logs do container

Comando executado:

```bash
docker logs ia-vector-db
```

Trechos principais do resultado:

```text
/usr/local/bin/docker-entrypoint.sh: running /docker-entrypoint-initdb.d/init.sql
CREATE EXTENSION
CREATE TABLE
CREATE INDEX
Banco de dados inicializado com sucesso!
Extensão pgvector está ativa.
database system is ready to accept connections
```

Os logs confirmam que o PostgreSQL iniciou corretamente, executou o script `init.sql`, ativou a extensão `pgvector`, criou a tabela e deixou o banco pronto para receber conexões.

### 6. Destruição da infraestrutura para reinício limpo

Comando executado:

```bash
docker-compose down -v
```

Resultado obtido:

```text
[+] down 3/3
 ✔ Container ia-vector-db                   Removed
 ✔ Network banco_vetorizado_para_ia_default Removed
 ✔ Volume banco_vetorizado_para_ia_pg_data  Removed
```

O resultado confirma que o container, a rede e o volume foram removidos. Como o volume foi apagado com `-v`, na próxima execução do `docker-compose up -d` o banco será criado do zero e o `init.sql` será executado novamente.

### Resultado final dos testes

| Teste | Resultado |
|------|-----------|
| Container iniciado | Aprovado |
| Volume persistente criado | Aprovado |
| Imagem `pgvector/pgvector:pg16` utilizada | Aprovado |
| Extensão `vector` ativa | Aprovado |
| Tabela `documents` criada | Aprovado |
| Logs confirmando execução do `init.sql` | Aprovado |
| Infraestrutura removida com `down -v` | Aprovado |

Com base nos testes executados, a infraestrutura está funcionando corretamente e atende ao objetivo da atividade: disponibilizar um banco PostgreSQL com pgvector em Docker, de forma reproduzível, portável e Plug & Play para projetos de IA.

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