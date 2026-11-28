# stock-ai-agent-n8n-
Agente de IA para gestão de produtos e estoque utilizando n8n, Gemini e Supabase.


# Stock AI Agent — Gestão Inteligente de Produtos e Estoque

## Sobre o projeto

O Stock AI Agent é um agente de inteligência artificial desenvolvido no n8n, integrado ao Google Gemini e ao Supabase, para gerenciamento de produtos por meio de linguagem natural.

## Objetivo

Automatizar operações de cadastro, consulta, atualização e exclusão de produtos, proporcionando uma interface conversacional para interação com o banco de dados.

## Tecnologias utilizadas

- n8n — Automação e orquestração.
- Google Gemini 3.1 Flash Lite — Modelo de linguagem.
- Supabase — Banco de dados.
- PostgreSQL — Armazenamento dos registros.
- Simple Memory — Memória conversacional.
- Docker — Ambiente Self Hosted.
- GitHub — Versionamento e documentação.

## Arquitetura

O workflow é composto por um Chat Trigger conectado a um AI Agent, que utiliza o Gemini como modelo de linguagem, Simple Memory para manter o contexto da conversa e ferramentas Supabase para executar operações CRUD.

## Funcionalidades

- Cadastro de produtos.
- Consulta de produtos.
- Atualização de registros.
- Exclusão de registros.
- Identificação de produtos homônimos.
- Confirmação antes da exclusão.
- Gerenciamento de estoque.

## Estrutura do banco de dados

Tabela: produtos

| Campo | Tipo | Descrição |
|---|---|---|
| id | int8 | Identificador único |
| produtos | text | Nome do produto |
| ean | numeric(13,0) | Código de barras |
| preco | numeric(10,2) | Preço do produto |
| estoque | int4 | Quantidade disponível |

## Regras de negócio

- Identificar o registro correto antes de atualizar.
- Solicitar a escolha do usuário quando existirem produtos homônimos.
- Atualizar registros pelo ID.
- Solicitar confirmação antes de excluir.
- Não permitir estoque negativo.
- Não inventar informações.
- Preservar os campos que não foram solicitados para atualização.

## Exemplos de interação

**Cadastro:**

Cadastre um Monitor 15 polegadas com EAN 124235345346, preço de R$ 499,90 e estoque de 10 unidades.

**Consulta:**

Consulte os produtos cadastrados com o nome Monitor 15 polegadas.

**Atualização:**

Atualize o preço do produto de ID 1 para R$ 450,00.

**Estoque:**

Atualize o estoque do produto de ID 1 para 20 unidades.

**Exclusão:**

Exclua o produto de ID 1.

O agente deverá solicitar confirmação antes de executar a exclusão.

## Como executar

1. Instalar ou acessar o n8n.
2. Criar um projeto no Supabase.
3. Criar a tabela de produtos.
4. Importar o workflow JSON.
5. Configurar as credenciais do Gemini e do Supabase.
6. Executar os testes pelo chat.
7. Publicar o workflow em um ambiente protegido.

## Segurança

As credenciais não devem ser armazenadas no repositório.

O banco de dados deve manter o RLS habilitado. A confirmação de exclusão pelo System Message não substitui mecanismos de autorização e validação no workflow.

## Status do projeto

- [x] Conexão com Supabase.
- [x] Cadastro de produtos.
- [x] Validação completa do CRUD.
- [x] Validação de produtos homônimos.
- [x] Confirmação de exclusão.


## Finalidade

Projeto educacional desenvolvido para aprofundar conhecimentos em automação, agentes de inteligência artificial, integração de APIs e bancos de dados, destinado ao portfólio profissional.
