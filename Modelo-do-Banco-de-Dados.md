# Modelo do Banco de Dados

## Vídeo Explicativo


## Sobre o Modelo do Banco

O modelo de banco de dados foi projetado e normalizado para suportar as funcionalidades essenciais e os fluxos de processos do sistema **Reservas Acadêmicas**. 

Dados de domínio como perfis de usuário, status, categorias de ambientes e categorias de reserva foram extraídos para tabelas próprias (`profiles`, `reservation_statuses`, `resource_categories`, `reservation_categories`). O modelo suporta **reservas recorrentes** através do desmembramento das datas na tabela `reservation_schedules`, permite a alocação granular através da tabela `subdivisions`, e gerencia o fluxo de aprovação e tempo de resposta registrando a data de criação (`created_at`), o status e a `justification` diretamente nas solicitações.

## Modelo
<img width="1080" height="951" alt="Untitled (1)" src="https://github.com/user-attachments/assets/1b4eea30-ff51-4131-af94-45f33f661821" />


---

## Atendimento aos Requisitos Funcionais e Técnicos

Conforme os critérios de avaliação da disciplina, o banco de dados garante o atendimento dos seguintes requisitos:

1. **Autenticação:** Gerenciada pela tabela `users`, que armazena as credenciais seguras (`email` e `password`) e se relaciona com `profiles` para autorização e controle de acesso.
2. **CRUD:** O sistema permite operações completas nas entidades principais e de domínio (Ambientes, Subdivisões, Categorias e Reservas). O banco suporta validações lógicas, como impedir a exclusão de um `resource` que possua dependências na tabela `reservations`.
3. **Galeria de imagens (Relação 1xN):** A tabela `resource_images` possui uma relação **1 para N** com a tabela `resources`, permitindo o upload de múltiplas fotos para um mesmo ambiente.
4. **Relações NxN com Ajax:** A tabela pivot `reservation_subdivision` resolve a cardinalidade **N para N** entre `reservations` e `subdivisions`. Durante a solicitação, o usuário pode selecionar dinamicamente (via requisições Ajax) múltiplas subdivisões vinculadas ao ambiente escolhido.

---

## Mapeamento dos Tipos de Campos na Interface

Os atributos do banco refletirão os seguintes componentes nos formulários HTML:

### 1. Campos de Entrada (Input)
- **text:** `users.name`, `reservations.motive`, `reservations.justification`, `resources.name`.
- **email:** `users.email`.
- **password:** `users.password`.
- **date:** `reservation_schedules.scheduled_date`.
- **file:** `resource_images.file_path`.

### 2. Campos de Seleção e Opções
- **select:** Seleção de chaves estrangeiras como `resources.resource_category_id`, `reservations.reservation_category_id` e atualização de `reservations.reservation_status_id`.
- **checkbox:** `reservations.term_accepted` (aceite de termo obrigatório) e seleção múltipla de `subdivisions` vinculadas à reserva.
- **radio:** `users.profile_id` (escolha única do perfil), `resources.is_active` e `subdivisions.is_active` (controle de status Ativo/Inativo).

---

## Padronização e Nomenclatura

O modelo segue rigorosamente as convenções exigidas pelo projeto:

- **Tabelas e Colunas:** Nomenclatura totalmente em inglês. As tabelas estão no plural (ex: `subdivisions`, `reservation_statuses`) e as colunas utilizam o padrão *snake_case* (`scheduled_date`, `created_at`).
- **Tabelas Pivot:** A tabela relacional foi nomeada utilizando os modelos no singular e em **ordem alfabética**, resultando em `reservation_subdivision` (R antes de S).
- **Chaves Primárias (PK):** Padronizadas exclusivamente como `id` em todas as entidades.
- **Chaves Estrangeiras (FK):** Nomeadas com a tabela referenciada no singular seguida de `_id` (ex: `resource_id`, `reservation_status_id`).