## Vídeo Explicativo: [https://youtu.be/GaPFARYYNXk](https://youtu.be/GaPFARYYNXk)

## Descrição Geral

A Entrega 4.2 implementa o **CRUD de Reservas** do Reservas Acadêmicas. A reserva é o fluxo central do sistema: o
usuário logado solicita um ambiente ou recurso (laboratório, sala, auditório, equipamento) para uma data e um horário,
e a solicitação fica `pendente` até a análise. As próximas entregas partem desse CRUD: a galeria de imagens dos
recursos (1xN) e a escolha das subdivisões de um ambiente na reserva (NxN com Ajax).

Os três perfis (discente, docente e técnico) usam o CRUD da mesma forma, cada um enxergando **só as próprias
reservas**. O link **Minhas Reservas** fica na barra superior e na área de cada perfil.

### O que foi entregue

| Operação | O que o usuário faz | Regra |
|----------|---------------------|-------|
| **Create** | Solicita uma reserva: recurso, categoria, motivo, data, início e fim | Toda reserva nasce `pendente` |
| **Read** | Lista as próprias reservas (10 por página) e abre os detalhes de uma delas | Reserva de outro usuário, inexistente ou página inválida respondem 404 |
| **Update** | Edita uma reserva | Só enquanto estiver `pendente` |
| **Delete** | Remove uma reserva | Só enquanto estiver `pendente`; o horário é apagado junto |

**Regras de negócio da solicitação e da edição:**
- todos os campos são obrigatórios, e o recurso e a categoria precisam existir;
- a data não pode estar no passado, e o horário de fim deve ser depois do de início;
- o recurso precisa estar ativo (os inativos nem aparecem no formulário);
- **conflito de horário:** não pode existir outra reserva `pendente` ou `deferido` do mesmo recurso, na mesma data,
  com horário sobreposto. Nesse caso o sistema mostra "Horário indisponível para reserva.". Na edição, a própria
  reserva não conta como conflito.

O status nunca vem do formulário: ele só é definido pelo sistema, e um campo `status` forjado na requisição é
ignorado.

### Rotas RESTful

Todas as rotas ficam no grupo do middleware `auth` (sem login, o usuário vai para a tela de login). Os nomes seguem o
padrão `recurso.acao`, e `PUT` e `DELETE` são enviados por formulário `POST` com o campo oculto `_method`.

| Verbo | URI | Nome | Ação do controller | O que faz |
|-------|-----|------|--------------------|-----------|
| GET | `/reservations` | `reservations.index` | `index` | Lista as reservas (1ª página) |
| GET | `/reservations/page/{page}` | `reservations.paginate` | `index` | Lista uma página |
| GET | `/reservations/new` | `reservations.new` | `new` | Formulário de solicitação |
| POST | `/reservations` | `reservations.create` | `create` | Salva a nova reserva |
| GET | `/reservations/{id}` | `reservations.show` | `show` | Detalhes da reserva |
| GET | `/reservations/{id}/edit` | `reservations.edit` | `edit` | Formulário de edição |
| PUT | `/reservations/{id}` | `reservations.update` | `update` | Salva a edição |
| DELETE | `/reservations/{id}` | `reservations.destroy` | `destroy` | Remove a reserva |

### Testes automatizados

- **Aceitação** (Codeception + Selenium): os sete cenários do CRUD (cadastro com dados incorretos e com sucesso,
  atualização com dados incorretos e com sucesso, listagem, remoção e paginação) e três regras (conflito de horário,
  reserva deferida sem edição e remoção, e reservas de outro usuário fora da listagem).
- **Acesso:** todas as rotas do CRUD redirecionam para o login sem sessão, e a reserva de outro usuário responde 404.
- **Integração** do `ReservationsController`: cada ação com dados válidos, inválidos, payload malformado e campos
  forjados.
- **Unitários:** models (`Reservation`, `ReservationSchedule`, `Resource`, categorias e a relação do `User`), as
  validações novas e o `Paginator`.

## Pull Request Principal

[#25 — feat(reservation): entrega 4.2 — CRUD de reservas](https://github.com/edu-almeidaf/reservas-academicas/pull/25) (`epic/crud-reservas` → `main`)

PRs internas da entrega (todas integradas na branch `epic/crud-reservas`):

| PR | Título |
|----|--------|
| [#17](https://github.com/edu-almeidaf/reservas-academicas/pull/17) | feat(reservation): adiciona catálogo de recursos e categorias para as reservas |
| [#18](https://github.com/edu-almeidaf/reservas-academicas/pull/18) | feat(reservation): adiciona models de reserva com validações e conflito de horário |
| [#19](https://github.com/edu-almeidaf/reservas-academicas/pull/19) | feat(reservation): adiciona listagem paginada das reservas do usuário |
| [#20](https://github.com/edu-almeidaf/reservas-academicas/pull/20) | feat(reservation): adiciona visualização de reserva com 404 fora do escopo do usuário |
| [#21](https://github.com/edu-almeidaf/reservas-academicas/pull/21) | feat(reservation): adiciona solicitação de reservas |
| [#22](https://github.com/edu-almeidaf/reservas-academicas/pull/22) | feat(reservation): adiciona edição de reservas pendentes |
| [#23](https://github.com/edu-almeidaf/reservas-academicas/pull/23) | feat(reservation): adiciona remoção de reservas pendentes |
| [#24](https://github.com/edu-almeidaf/reservas-academicas/pull/24) | test(reservation): adiciona testes de aceitação do CRUD de reservas |
| [#26](https://github.com/edu-almeidaf/reservas-academicas/pull/26) | docs: adiciona a solicitação de reservas ao README |

## Como Executar

Dependências: **Docker** e **Docker Compose**, com as portas `80`, `8080` e `4444` livres.

### Download

```
git clone https://github.com/edu-almeidaf/reservas-academicas.git
cd reservas-academicas
```

### Execução

```
cp .env.example .env
./run composer install
./run codecept build
./run up -d
```

### Banco de dados e populate

```
./run db:reset
./run db:populate
```

Logo após o `up`, o MySQL pode levar alguns segundos para aceitar conexões. Se o `db:reset` falhar, aguarde e rode
de novo. Depois, acesse [http://localhost](http://localhost).

O populate cria:
- um usuário de cada perfil;
- o catálogo: categorias de recurso, 12 recursos (2 inativos, que não aparecem no formulário) e as categorias de
  reserva;
- 33 reservas futuras: 25 do discente (3 páginas na listagem, 2 delas já deferidas), 5 do docente e 3 do técnico.

### Dados de acesso

| Perfil | E-mail | Senha |
|--------|--------|-------|
| Discente | `discente@utfpr.edu.br` | `12345678` |
| Docente | `docente@utfpr.edu.br` | `12345678` |
| Técnico (admin) | `tecnico@utfpr.edu.br` | `12345678` |

Depois de entrar, clique em **Minhas Reservas**. O discente tem reservas suficientes para navegar entre as páginas.

### Testes e qualidade

```
./run test           # unitários e de integração
./run test:browser   # aceitação (Codeception + Selenium)
./run phpcs
./run phpstan
```

## Conceitos e Referências

Conceitos aplicados nesta entrega, cada um com uma referência de livro: o trecho, a tradução, a página e como o
conceito aparece no projeto. As traduções são livres. Os livros *RESTful Web Services* e *Learning JavaScript Design
Patterns* foram liberados gratuitamente pelos autores, e a tese de Fielding está disponível no site da UC Irvine; as
páginas seguem a numeração impressa dos PDFs.

### Resumo

| # | Conceito | Livro | Página |
|---|----------|-------|--------|
| 1 | Definição de CRUD | Richardson e Ruby, *RESTful Web Services* (+ Martin, origem do termo) | p. 74–75 |
| 2 | Definição do MVC | Gamma et al., *Design Patterns* (+ Fowler, *Padrões de arquitetura de aplicações corporativas*) | p. 4 |
| 3 | MVC × MVP × MVVM × HMVC | Osmani, *Learning JavaScript Design Patterns* (+ artigos de origem do MVVM e do HMVC) | cap. "MV* Patterns" |
| 4 | Rotas RESTful | Fielding, tese de doutorado (cap. 5) e Richardson e Ruby, *RESTful Web Services* | p. 81–82 e p. 174 |

### 1. Definição de CRUD

**Origem do termo:** MARTIN, James. *Managing the Data-base Environment*. Prentice-Hall, 1983, p. 381. O livro
popularizou a sigla para as quatro operações básicas sobre dados persistentes: **C**reate (criar), **R**ead (ler),
**U**pdate (atualizar) e **D**elete (remover).

**Livro:** RICHARDSON; RUBY. *RESTful Web Services*. Cap. 3, **p. 74–75**, ao comparar o ActiveRecord do Rails com
um serviço web. PDF do livro: https://www.crummy.com/writing/RESTful-Web-Services/

> "With ActiveRecord, the objects live in a database and are exposed through SQL, with its SELECT, INSERT, UPDATE,
> and DELETE. With ActiveResource, they live in a Rails application and are exposed through HTTP, with its GET,
> POST, PUT, and DELETE."

**Tradução:** "Com o ActiveRecord, os objetos ficam num banco de dados e são expostos por SQL, com seus SELECT,
INSERT, UPDATE e DELETE. Com o ActiveResource, eles ficam numa aplicação Rails e são expostos por HTTP, com seus GET,
POST, PUT e DELETE."

**Complemento**, com a definição em uma frase: FOWLER, Martin. *CQRS* (2011):
https://martinfowler.com/bliki/CQRS.html

> "[...] we have mental model of some record structure where we can create new records, read records, update
> existing records, and delete records when we're done with them."

**Tradução:** "[...] temos o modelo mental de uma estrutura de registros em que podemos criar registros novos, ler
registros, atualizar registros existentes e remover registros quando não precisamos mais deles."

**No projeto:** a mesma operação aparece em cada camada. O `Model` do framework é um Active Record, como o do trecho:

| CRUD | SQL (`Model`) | HTTP | Ação do `ReservationsController` |
|------|---------------|------|----------------------------------|
| Create | `INSERT` (`save()` de registro novo) | `POST /reservations` | `create` |
| Read | `SELECT` (`paginate()`, `findById()`) | `GET /reservations`, `GET /reservations/{id}` | `index`, `show` |
| Update | `UPDATE` (`save()` de registro existente) | `PUT /reservations/{id}` | `update` |
| Delete | `DELETE` (`destroy()`) | `DELETE /reservations/{id}` | `destroy` |

O `save()` decide entre `INSERT` e `UPDATE` pelo `newRecord()`: se o objeto ainda não tem `id`, é um registro novo.

### 2. Definição do MVC

**Livro:** GAMMA; HELM; JOHNSON; VLISSIDES. *Design Patterns: Elements of Reusable Object-Oriented Software*.
Cap. 1, seção 1.2, "Design Patterns in Smalltalk MVC", **p. 4** (edição em inglês; em português, *Padrões de
Projeto*, Bookman).

> "MVC consists of three kinds of objects. The Model is the application object, the View is its screen
> presentation, and the Controller defines the way the user interface reacts to user input. Before MVC, user
> interface designs tended to lump these objects together. MVC decouples them to increase flexibility and reuse."

**Tradução:** "O MVC é formado por três tipos de objeto. O Model é o objeto da aplicação, a View é a sua apresentação
na tela, e o Controller define como a interface reage à entrada do usuário. Antes do MVC, os projetos de interface
costumavam misturar esses objetos. O MVC os desacopla para aumentar a flexibilidade e o reuso."

**Complemento**, com o MVC na web: FOWLER. *Padrões de arquitetura de aplicações corporativas*. Cap. 14, padrão
**Model View Controller** (p. 330 na edição em inglês). Resumo do padrão no site do autor:
https://martinfowler.com/eaaCatalog/modelViewController.html

> "Splits user interface interaction into three distinct roles."

**Tradução:** "Divide a interação com a interface do usuário em três papéis distintos."

**No projeto:**
- **Model:** `app/Models/Reservation.php` e `ReservationSchedule.php`. Guardam os dados, as validações e as regras
  (data futura, recurso ativo, conflito de horário) e conversam com o banco pelo Active Record do framework.
- **View:** `app/views/reservations/` (`index`, `show`, `new`, `edit` e o formulário `_form.phtml`). Só exibem os
  dados que recebem; não consultam o banco.
- **Controller:** `app/Controllers/ReservationsController.php`. Recebe a requisição, valida o formato do payload,
  chama o model e escolhe a view ou o redirecionamento.
- Antes do controller, o *front controller* `public/index.php` e o `Router` escolhem a rota, e o middleware `auth`
  barra quem não está logado.

### 3. MVC × MVP × MVVM × HMVC

**Livro:** OSMANI, Addy. *Learning JavaScript Design Patterns*. O'Reilly, 2012. Capítulo "MV* Patterns", seções
"MVP", "MVVM" e "MVC Vs. MVP Vs. MVVM". Livro on-line (licença Creative Commons):
https://github.com/addyosmani/essential-js-design-patterns

**MVP:**

> "Model-view-presenter (MVP) is a derivative of the MVC design pattern which focuses on improving presentation
> logic. [...] Unlike MVC, invocations from the view are delegated to the presenter, which are decoupled from the
> view and instead talk to it through an interface."

**Tradução:** "O MVP é um derivado do MVC focado em melhorar a lógica de apresentação. [...] Diferente do MVC, as
chamadas da view são delegadas ao presenter, que fica desacoplado da view e conversa com ela por meio de uma
interface."

**MVVM:**

> "MVVM (Model View ViewModel) is an architectural pattern based on MVC and MVP, which attempts to more clearly
> separate the development of user-interfaces (UI) from that of the business logic [...]. To this end, many
> implementations of this pattern make use of declarative data bindings [...]."

**Tradução:** "O MVVM é um padrão de arquitetura baseado no MVC e no MVP que tenta separar com mais clareza o
desenvolvimento da interface do da lógica de negócio. Para isso, muitas implementações usam *data binding*
declarativo."

**Comparação ("MVC Vs. MVP Vs. MVVM"):**

> "Both MVP and MVVM are derivatives of MVC. The key difference between it and its derivatives is the dependency
> each layer has on other layers as well as how tightly bound they are to each other."

**Tradução:** "O MVP e o MVVM são derivados do MVC. A diferença principal entre eles está na dependência que cada
camada tem das outras e no quanto estão acopladas entre si."

**HMVC** (não é tratado no livro; fonte de origem do padrão): CAI, Jason; KAPILA, Ranjit; PAL, Gaurav. *HMVC: The
layered pattern for developing strong client tiers*. JavaWorld, 2000:
https://www.infoworld.com/article/2076128/hmvc--the-layered-pattern-for-developing-strong-client-tiers.html

> "The HMVC pattern decomposes the client tier into a hierarchy of parent-child MVC layers."

**Tradução:** "O padrão HMVC decompõe a camada cliente em uma hierarquia de camadas MVC pai-filho."

**Fontes complementares:** FOWLER, Martin. *GUI Architectures* (2006), que compara o MVC clássico com o MVP e o
*Presentation Model* ("também conhecido como MVVM"): https://martinfowler.com/eaaDev/uiArchs.html · GOSSMAN, John.
*Introduction to Model/View/ViewModel pattern for building WPF apps* (2005), que criou o nome MVVM:
https://learn.microsoft.com/en-us/archive/blogs/johngossman/introduction-to-modelviewviewmodel-pattern-for-building-wpf-apps

**Comparação:**

| | MVC | MVP | MVVM | HMVC |
|---|---|---|---|---|
| Quem recebe a ação do usuário | Controller | View, que repassa ao Presenter | View, ligada ao ViewModel por *data binding* | Controller de cada tríade |
| Como a view recebe os dados | O controller entrega os dados do model para a view | O presenter atualiza a view por uma interface | A view se liga às propriedades do ViewModel e se atualiza sozinha | Como no MVC, em cada tríade |
| A view conhece o model? | Pode conhecer | Não: só o presenter fala com o model | Não: só o ViewModel | Pode conhecer, dentro da tríade |
| Ideia central | Separar dados, apresentação e entrada | View passiva e testável com uma view falsa | *Data binding* entre view e ViewModel | Tríades MVC aninhadas (pai e filho), como *widgets* |
| Onde é comum | Frameworks web no servidor (Rails, Laravel) | Interfaces desktop e Android (sem *data binding*) | WPF, Angular, Vue, Knockout | Componentes reaproveitáveis em PHP (Kohana, módulos do CodeIgniter) |

**No projeto:** o framework segue o **MVC web**. Cada requisição passa por um controller, que usa o model e
renderiza uma view PHP (`Controller::render`). Não é MVP, porque a view é um template que recebe variáveis e não há
presenter conversando com ela por interface. Não é MVVM, porque não há *data binding*: a página é gerada inteira no
servidor. Não é HMVC, porque não há tríades aninhadas: um controller não chama outro para montar pedaços da página.

### 4. Rotas RESTful

**Livro:** FIELDING, Roy Thomas. *Architectural Styles and the Design of Network-based Software Architectures*. Tese
(Doutorado), University of California, Irvine, 2000. Cap. 5, seção 5.1.5, **p. 81–82**, e seção 5.2.1.1, **p. 88**.
PDF: https://ics.uci.edu/~fielding/pubs/dissertation/fielding_dissertation.pdf

> "The central feature that distinguishes the REST architectural style from other network-based styles is its
> emphasis on a uniform interface between components [...]. REST is defined by four interface constraints:
> identification of resources; manipulation of resources through representations; self-descriptive messages; and,
> hypermedia as the engine of application state."
>
> "The key abstraction of information in REST is a resource. Any information that can be named can be a resource
> [...]."

**Tradução:** "A característica central que distingue o estilo REST de outros estilos baseados em rede é a ênfase em
uma interface uniforme entre os componentes. O REST é definido por quatro restrições de interface: identificação de
recursos; manipulação de recursos por meio de representações; mensagens autodescritivas; e hipermídia como motor do
estado da aplicação." / "A abstração central de informação no REST é o recurso. Qualquer informação que possa ser
nomeada pode ser um recurso."

**Livro**, com as rotas na prática: RICHARDSON; RUBY. *RESTful Web Services*. Cap. 4, **p. 96–97** (interface
uniforme), cap. 7, **p. 174** (Tabela 7-1) e cap. 8, **p. 252** (`_method`).

> "All across the Web, there are only a few basic things you can do to a resource. HTTP provides four basic methods
> for the four most common operations [...]"

**Tradução:** "Em toda a Web, há poucas coisas básicas que se pode fazer com um recurso. O HTTP oferece quatro métodos
básicos para as quatro operações mais comuns." Ler com `GET`, criar com `POST` (ou `PUT`), modificar com `PUT` e
remover com `DELETE`.

A Tabela 7-1 (p. 174) mostra como o Rails liga cada operação a uma URI, um verbo e uma ação do controller:

| Operação | Ação HTTP | Método do Rails |
|----------|-----------|-----------------|
| Listar os usuários | `GET /users` | `UsersController#index` |
| Criar um usuário | `POST /users` | `UsersController#create` |
| Ver um usuário | `GET /users/52` | `UsersController#show` |
| Modificar um usuário | `PUT /users/52` | `UsersController#update` |
| Remover um usuário | `DELETE /users/52` | `UsersController#destroy` |

Sobre o `_method` (p. 252):

> "Ruby on Rails defines a hidden form field called _method which references the "real" HTTP method."

**Tradução:** "O Ruby on Rails define um campo oculto de formulário chamado `_method`, que indica o método HTTP
'real'."

**Complemento**, com as sete ações e os nomes das rotas: Rails Guides, *Rails Routing from the Outside In*, seção
"CRUD, Verbs, and Actions": https://guides.rubyonrails.org/routing.html#crud-verbs-and-actions

**No projeto:**
- O **recurso** é a reserva, identificado pela URI: `/reservations` é a coleção e `/reservations/{id}` é uma reserva.
- O **verbo** diz a operação, e a URI não tem verbos (`/reservations/{id}` com `DELETE`, e não `/reservations/delete`).
- As ações seguem o padrão da Tabela 7-1, com as duas que mostram formulários (`new` e `edit`), e os nomes seguem o
  padrão `recurso.acao` (`reservations.index`, `reservations.update`...). As views usam `route('reservations.show',
  ['id' => ...])` em vez de escrever a URL na mão.
- O HTML só envia `GET` e `POST`. Para atualizar e remover, o formulário envia `POST` com
  `<input type="hidden" name="_method" value="PUT">` (ou `DELETE`), e o `Request` do framework troca o método antes
  do `Router` escolher a rota, como no trecho da p. 252.
- `/reservations/new` vem antes de `/reservations/{id}` no `config/routes.php`, para que `new` não seja lido como um
  `id`.

### Referências (ABNT)

FIELDING, Roy Thomas. **Architectural Styles and the Design of Network-based Software Architectures**. 2000. Tese
(Doutorado em Information and Computer Science) — University of California, Irvine, 2000. Disponível em:
https://ics.uci.edu/~fielding/pubs/dissertation/top.htm.

FOWLER, Martin. **Padrões de arquitetura de aplicações corporativas**. Porto Alegre: Bookman, 2006.

GAMMA, Erich; HELM, Richard; JOHNSON, Ralph; VLISSIDES, John. **Padrões de projeto**: soluções reutilizáveis de
software orientado a objetos. Porto Alegre: Bookman, 2000.

MARTIN, James. **Managing the Data-base Environment**. Englewood Cliffs: Prentice-Hall, 1983.

OSMANI, Addy. **Learning JavaScript Design Patterns**. Sebastopol: O'Reilly Media, 2012. Disponível em:
https://github.com/addyosmani/essential-js-design-patterns.

RICHARDSON, Leonard; RUBY, Sam. **RESTful Web Services**. Sebastopol: O'Reilly Media, 2007. Disponível em:
https://www.crummy.com/writing/RESTful-Web-Services/.

Fontes complementares (artigos e documentação oficial):

- CAI, Jason; KAPILA, Ranjit; PAL, Gaurav. **HMVC**: the layered pattern for developing strong client tiers.
  JavaWorld, 21 jul. 2000. Disponível em:
  https://www.infoworld.com/article/2076128/hmvc--the-layered-pattern-for-developing-strong-client-tiers.html.
- FOWLER, Martin. **CQRS**. 2011. Disponível em: https://martinfowler.com/bliki/CQRS.html.
- FOWLER, Martin. **GUI Architectures**. 2006. Disponível em: https://martinfowler.com/eaaDev/uiArchs.html.
- GOSSMAN, John. **Introduction to Model/View/ViewModel pattern for building WPF apps**. 2005. Disponível em:
  https://learn.microsoft.com/en-us/archive/blogs/johngossman/introduction-to-modelviewviewmodel-pattern-for-building-wpf-apps.
- RUBY ON RAILS. **Rails Routing from the Outside In**. Disponível em: https://guides.rubyonrails.org/routing.html.

## Uso de Inteligência Artificial

### Ferramentas utilizadas

- **Claude Code** (Anthropic), usado no terminal e na extensão do VS Code, nas PRs #17 a #22, na revisão de código
  da #23 e na documentação.
- **Codex** (OpenAI), nas PRs #23 e #24.

### Finalidade

| Atividade | PR | Contribuição da IA |
|-----------|----|--------------------|
| Catálogo | #17 | Criou os models de recursos e categorias, a validação `existsIn`, os seeds e 24 testes; conferiu no banco a cascata do horário |
| Models de reserva | #18 | Criou `Reservation` e `ReservationSchedule`, a consulta de conflito com *prepared statement*, as validações `date` e `time` e 29 testes |
| Listagem paginada | #19 | Implementou o `index` com o `paginate` da relação do usuário, a navegação entre páginas, o 404 para página inválida e 21 testes |
| Visualização | #20 | Criou o `show` com a busca escopada pelo usuário (404 fora do escopo) e os testes de controller e de acesso |
| Solicitação | #21 | Implementou `new`/`create`, a validação do formato do payload no controller, o formulário reaproveitável e 12 testes |
| Edição | #22 | Implementou `edit`/`update` com a regra de reserva pendente e 10 testes |
| Remoção | #23 | Apoio na implementação do `destroy` e dos testes; revisão de código com sugestões de correção |
| Testes de aceitação | #24 | Apoio na escrita dos Cests dos sete cenários do CRUD e das regras |
| Documentação | #25 | Redigiu a descrição da PR final e esta página, e levantou as referências dos conceitos |

### Exemplos de prompts e resultados

1. **Prompt:** "Crie os models de reserva e horário com a data e os horários como atributos virtuais, as validações
   de data, horário, recurso ativo e conflito de horário, e o seed com reservas futuras"
   **Resultado:** os dois models, a consulta de conflito e 29 testes. Os testes pegaram dois problemas corrigidos na
   própria PR: com a data ou o fim vazios, as regras seguintes sobrescreviam a mensagem "não pode ser vazio!", e a
   checagem de recurso ativo rodava sem recurso informado.
2. **Prompt:** "Crie a listagem paginada das reservas do usuário logado no padrão do index do problem-track, com 404
   para página inválida e sem uma consulta por linha"
   **Resultado:** o `index` com o `paginate` da relação `reservations()` e os horários da página carregados numa
   consulta só. A ferramenta validou com `curl`: discente com 25 reservas em 3 páginas, docente só com as 5 dele e
   página inválida com 404.
3. **Prompt:** "Crie a visualização de reserva no padrão do show do problem-track, buscando só entre as reservas do
   usuário logado e respondendo 404 para reserva inexistente ou de outro usuário"
   **Resultado:** o `show` e o `findReservation()`. A primeira versão do teste de acesso passava só porque a reserva
   não existia; o teste foi corrigido para criar uma reserva do docente e conferir 200 para ele e 404 para o discente.
4. **Prompt:** "Crie a solicitação de reserva no padrão do new/create do problem-track, criando a reserva pela relação
   do usuário logado, validando o payload no controller sem fallback e com o formulário em um partial"
   **Resultado:** `reservationAttributes()` com a lista fechada de campos, o `renderForm()`, o partial do formulário e
   testes com payload malformado e campos forjados (inclusive `status` e `user_id`).
5. **Prompt:** "Faça um code review da branch de remoção de reservas"
   **Resultado:** a revisão apontou, entre outros pontos, que o retorno do `destroy()` não era verificado e que a
   mensagem de bloqueio falava em edição também na remoção. As correções entraram na própria PR #23.

### Revisão e validação

Toda contribuição da IA foi revisada pelo autor da PR antes de pedir a revisão do time: leitura do diff, teste do
fluxo no navegador com mais de um perfil e conferência dos três jobs do CI (testes, testes de aceitação e qualidade
de código). Nenhuma PR foi integrada sem a aprovação de outro membro. A IA acelerou a escrita do código e dos testes,
mas errou em pontos que só a revisão pegou, como o teste que passava pelo motivo errado (exemplo 3), e as decisões
de regra de negócio (quem pode editar, o que conta como conflito, o que acontece com o horário ao remover) foram do
time.
