# Modelo do Banco de Dados

## 1. Vídeo Explicativo
[https://youtu.be/ryt-n5FjzaQ](https://youtu.be/ryt-n5FjzaQ)

## 2. Diagrama do Banco de Dados
O modelo de banco de dados foi projetado e normalizado para suportar as funcionalidades essenciais e os fluxos de processos do sistema **Reservas Acadêmicas**.

<img width="1211" height="807" alt="imagem" src="https://github.com/user-attachments/assets/a5c9c2fe-f1c6-405f-ba7b-a40f29043011" />


### Domínios e Valores Restritos (Enums)

Para garantir a consistência e integridade dos dados, o banco de dados restringe os valores aceites em campos críticos através do tipo `ENUM`:

| Campo | Tabela | Valores Permitidos | Finalidade |
| :--- | :--- | :--- | :--- |
| `profile` | `users` | `discente`, `docente`, `tecnico` | Define a hierarquia de acesso e as permissões de solicitação e aprovação. |
| `status` | `reservations` | `pendente`, `deferido`, `indeferido`, `cancelado` | Controla o ciclo de vida da solicitação (toda nova reserva nasce como `pendente`). |

---

### 3. Suporte aos Diagramas de Atividades

A modelagem do banco de dados foi estruturada especificamente para viabilizar as lógicas mapeadas nos diagramas de atividades do projeto:

#### Reserva Recorrente
Para suportar o fluxo de **"Iniciar Nova Reserva Recorrente"** (múltiplas datas e dias da semana), o banco separa a *"Capa da Solicitação"* dos seus *"Horários"*:
* Uma única requisição (com motivo, utilizador e recurso) é registada na tabela `reservations`.
* Simultaneamente, todos os dias e horários selecionados geram múltiplos registos na tabela `reservation_schedules`, vinculados via `reservation_id`.

Isso permite agrupar dezenas de datas numa única solicitação, exigindo do aprovador apenas uma única ação de deferimento ou indeferimento.

#### Solicitação com Subdivisões e Orientador
O fluxo apresenta um desvio condicional onde os discentes são obrigados a **"Selecionar um Responsável Orientador"**:
* No banco de dados, isto é resolvido através da coluna `advisor_id` na tabela `reservations`, que atua como uma segunda chave estrangeira (`FK`) para a tabela `users`.
* O campo é flexível (permite valores nulos no banco para atender a solicitações de docentes e técnicos), mas a obrigatoriedade de preenchimento para discentes é assegurada pelas regras de negócio no *back-end* (PHP).
* A tabela *pivot* `reservation_subdivision` resolve a seleção de locais parciais, enquanto o cruzamento com `reservation_schedules` previne choque de horários simultâneos.

---

## 4. Atendimento aos Requisitos do Banco de Dados

O banco de dados garante o atendimento completo dos seguintes requisitos estipulados para o projeto:

1. **Autenticação:** Gerenciada pela tabela `users`. A segurança é garantida armazenando a senha na coluna `password_hash` e impedindo a duplicidade de contas através da restrição `UNIQUE` no campo `email`.
2. **CRUD:** O modelo permite as quatro operações básicas (Criação, Leitura, Atualização, Exclusão) nas entidades principais: Ambientes (`resources`), Subdivisões, Categorias e Reservas.
3. **Galeria de imagens (Relação 1xN):** A tabela `resource_images` possui uma relação **1 para N** com a tabela `resources`, permitindo atrelar diversas fotos a um mesmo ambiente/laboratório de forma independente.
4. **Relação NxN com Ajax:** A tabela pivot `reservation_subdivision` resolve a cardinalidade **N para N** entre as reservas e as subdivisões. Na interface, requisições assíncronas via Ajax buscarão as subdivisões ativas de um recurso para que o solicitante as selecione dinamicamente.

---

## 5. Mapeamento de Tipos de Campos

Os atributos do banco refletirão os seguintes componentes nos formulários do sistema:

### Campos de Entrada (Inputs)
- **text:** `users.name`, `reservations.motive`, `reservations.justification`, `resources.name`.
- **email:** `users.email` (com validação front-end e `UNIQUE` no banco).
- **password:** `users.password_hash` (input do tipo password mascarado).
- **date / time:** `reservation_schedules.scheduled_date`, `reservation_schedules.start_time`, e `reservation_schedules.end_time`.
- **file:** `resource_images.file_path` (upload de arquivos de imagem do ambiente).

### Campos de Seleção
- **select**: Dropdowns para selecionar chaves estrangeiras, como a categoria do ambiente (resources.resource_category_id), a categoria da reserva (reservations.reservation_category_id), e o professor orientador (reservations.advisor_id, listando usuários com perfil docente).
- **checkbox:** Opções múltiplas utilizadas na interface para a seleção associativa das partes de um ambiente (tabela pivot `reservation_subdivision`) e dias da semana recorrentes.
- **radio:** Escolha única utilizada para o cadastro do perfil do usuário (`users.profile`), decisão do status de aprovação (`reservations.status`) e alternância de ativação de recursos (`resources.active`, `subdivisions.active`).

---

## 6. Padronização

O modelo obedece estritamente às convenções impostas no enunciado:
- **Nomenclatura (Tabelas e Colunas):** Todos os termos estão em inglês. As tabelas estão no plural (`users`, `resources`) e as colunas seguem o padrão *snake_case* (`password_hash`, `scheduled_date`).
- **Tabelas Pivot:** Nomeadas com os modelos no singular e em **ordem alfabética** (`reservation_subdivision`).
- **Chaves Primárias e Estrangeiras:** As PKs são nomeadas exclusivamente como `id`. As FKs seguem a regra do nome da tabela referenciada no singular seguida de `_id` (ex: `resource_id`).

---

## 7. Uso de Inteligência Artificial

A estruturação desta etapa do projeto contou com o auxílio de ferramentas de IA para otimização de tempo e validação de boas práticas:

| Ferramenta | Finalidade | Exemplo de Prompt | Resultado Obtido |
| :--- | :--- | :--- | :--- |
| **Gemini** | Conversão das regras de negócio em script DBML (Database Markup Language) para geração do diagrama. | *"Gere um código para o dbdiagram.io relacionando a tabela de reservas com uma tabela de cronogramas para suportar múltiplas datas, mantendo as chaves estrangeiras no padrão tabela_id."* | Geração ágil do script DBML respeitando as convenções de plural, *snake_case* e organização visual do diagrama Entidade-Relacionamento. |
---

## 8. Atualizações da Entrega 4.2 (CRUD de Reservas)

### Remoção do horário junto com a reserva

A chave estrangeira `reservation_schedules.reservation_id` passou a usar **`ON DELETE CASCADE`**. O horário faz parte
da reserva: ao remover uma reserva, os seus horários são apagados junto, em vez de a remoção ser bloqueada por eles.
As demais chaves estrangeiras continuam com `RESTRICT`, para que um recurso, uma categoria ou um usuário com reservas
não possa ser apagado.

### Regra de conflito de horário

Uma reserva não pode ser solicitada (nem editada) se já existir outra reserva **do mesmo recurso**, na **mesma
data**, com status `pendente` ou `deferido` e com **horário sobreposto**. Reservas `indeferido` e `cancelado` não
ocupam o horário. Dois intervalos se sobrepõem quando cada um começa antes do fim do outro:

```sql
SELECT COUNT(*) FROM reservation_schedules s
JOIN reservations r ON r.id = s.reservation_id
WHERE r.resource_id = :resource_id
  AND r.status IN ('pendente', 'deferido')
  AND s.scheduled_date = :scheduled_date
  AND s.start_time < :end_time
  AND s.end_time > :start_time
```

Na edição, a própria reserva é excluída da consulta (`AND r.id <> :id`). Uma reserva que termina às 10:00 não
conflita com outra que começa às 10:00. O índice `idx_schedule_conflict` (`scheduled_date`, `start_time`,
`end_time`, `reservation_id`) atende essa consulta.

---

## 9. Atualizações da Entrega 4.3 (Galeria de Imagens)

### Tabela `resource_images` (relação 1×N com `resources`)

| Coluna | Tipo | Regra |
| :--- | :--- | :--- |
| `id` | `INT AUTO_INCREMENT` | Chave primária |
| `resource_id` | `INT NOT NULL` | Chave estrangeira para `resources.id`, com `ON DELETE CASCADE` e índice `idx_resource_images_resource` |
| `file_path` | `VARCHAR(255) NOT NULL` | Caminho relativo à pasta de uploads: `resources/{id do recurso}/{nome aleatório}.{jpg ou png}` |
| `mime_type` | `VARCHAR(100) NOT NULL` | Tipo detectado pelo conteúdo do arquivo: `image/jpeg` ou `image/png` |

O arquivo em si fica no disco, em `public/assets/uploads/resources/{id do recurso}/`. O tamanho máximo (2 MB) e os
tipos aceitos são regras da aplicação, conferidas antes de gravar. Legenda e ordem das imagens não foram incluídas,
porque a galeria não precisa delas por enquanto.

### Exclusão e dependências de `resources`

O que acontece com cada tabela filha quando um recurso é excluído:

| Tabela | Chave estrangeira | `ON DELETE` | Efeito |
| :--- | :--- | :--- | :--- |
| `resource_images` | `resource_id` | `CASCADE` | As imagens são apagadas junto; a aplicação apaga os arquivos do disco depois que o banco confirma |
| `subdivisions` | `resource_id` | `CASCADE` | As subdivisões são apagadas junto |
| `reservations` | `resource_id` | `RESTRICT` | A exclusão é recusada se o recurso já foi usado em alguma reserva (RF09) |

A aplicação confere as reservas antes de tentar excluir e mostra "Não é possível remover um recurso que já foi usado
em reservas.", em vez de deixar o banco recusar com erro.

A chave estrangeira também impede imagem para uma galeria inexistente: um `INSERT` em `resource_images` com
`resource_id` que não existe em `resources` falha com o erro 1452 (*foreign key constraint fails*).

---

## 10. Atualizações da Entrega 4.4 (Subdivisões das Reservas)

### Tabela pivô `reservation_subdivision` (relação N×N entre `reservations` e `subdivisions`)

A pivô deixou de ter chave primária composta e passou a ter **`id` próprio + índice único** no par de chaves
estrangeiras. O `Model` do framework depende de um `id` para gravar, buscar e remover registros, e o índice único
continua impedindo a mesma ligação duas vezes, como a avaliação da Entrega 3 pede ("PK composta ou restrição
`UNIQUE(reservation_id, subdivision_id)`").

```sql
CREATE TABLE reservation_subdivision (
    id INT AUTO_INCREMENT PRIMARY KEY,
    reservation_id INT NOT NULL,
    subdivision_id INT NOT NULL,
    UNIQUE KEY uq_reservation_subdivision (reservation_id, subdivision_id),
    KEY idx_reservation_subdivision_subdivision (subdivision_id),
    CONSTRAINT fk_reservation_subdivision_reservation
        FOREIGN KEY (reservation_id) REFERENCES reservations (id)
        ON DELETE CASCADE ON UPDATE RESTRICT,
    CONSTRAINT fk_reservation_subdivision_subdivision
        FOREIGN KEY (subdivision_id) REFERENCES subdivisions (id)
        ON DELETE RESTRICT ON UPDATE RESTRICT
) ENGINE=InnoDB;
```

| Coluna | Tipo | Regra |
| :--- | :--- | :--- |
| `id` | `INT AUTO_INCREMENT` | Chave primária |
| `reservation_id` | `INT NOT NULL` | FK para `reservations.id`, `ON DELETE CASCADE` |
| `subdivision_id` | `INT NOT NULL` | FK para `subdivisions.id`, `ON DELETE RESTRICT`, índice `idx_reservation_subdivision_subdivision` |
| (`reservation_id`, `subdivision_id`) | — | `UNIQUE KEY uq_reservation_subdivision`: a mesma subdivisão não entra duas vezes na mesma reserva (erro 1062) |

A tabela `subdivisions` não mudou: `resource_id` com `ON DELETE CASCADE`, `UNIQUE (resource_id, name)` e `active`.

### `ON DELETE` de cada lado

| Ao excluir... | Efeito em `reservation_subdivision` | Por quê |
| :--- | :--- | :--- |
| uma **reserva** | `CASCADE`: as ligações são apagadas junto | A escolha das subdivisões faz parte da reserva, como o horário |
| uma **subdivisão** | `RESTRICT`: a exclusão é recusada se houver ligação (erro 1451) | A reserva é histórico; a aplicação confere antes e mostra "Não é possível remover uma subdivisão que já foi usada em reservas." |
| um **recurso** sem reservas | Nada: sem reservas não há ligação; as subdivisões saem em `CASCADE` | — |

Nenhuma ligação na pivô significa que a reserva é do **recurso inteiro**.

### Regra de conflito por subdivisão

A consulta de conflito da Entrega 4.2 ganhou uma condição. Com subdivisões escolhidas, a nova reserva só conflita com
uma reserva existente (`r`) do mesmo recurso, data e horário se ela for do recurso inteiro ou tiver alguma subdivisão
em comum:

```sql
AND (
    NOT EXISTS (SELECT 1 FROM reservation_subdivision rs WHERE rs.reservation_id = r.id)
    OR EXISTS (SELECT 1 FROM reservation_subdivision rs
               WHERE rs.reservation_id = r.id AND rs.subdivision_id IN (:subdivision_0, :subdivision_1, ...))
)
```

Sem subdivisões escolhidas (recurso inteiro), a condição não é acrescentada: a nova reserva conflita com qualquer
reserva sobreposta do recurso.

### Requisição Ajax das subdivisões

O formulário da reserva busca as subdivisões ativas do recurso escolhido, sem recarregar a página:

```
GET /resources/{resource_id}/subdivisions
Accept: application/json
```

| Situação | Status | Corpo |
| :--- | :--- | :--- |
| Recurso ativo | `200` | `{"resource": {"id", "name"}, "subdivisions": [{"id", "name"}, ...]}`, só as ativas, ordenadas por nome |
| Recurso sem subdivisões | `200` | `"subdivisions": []` |
| Recurso inexistente, inativo ou id não numérico | `404` | Página de erro (HTML) |
| Sem login | `302` | Redireciona para `/login` |

Exemplo:

```json
{
  "resource": { "id": 1, "name": "Laboratório de Informática 1" },
  "subdivisions": [
    { "id": 1, "name": "Bancada 1" },
    { "id": 2, "name": "Bancada 2" },
    { "id": 3, "name": "Bancada 3" }
  ]
}
```

As subdivisões escolhidas são gravadas pelo formulário da reserva, no campo `reservation[subdivision_ids][]`.
