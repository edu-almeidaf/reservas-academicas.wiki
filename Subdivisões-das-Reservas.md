## Vídeo Explicativo: [https://youtu.be/me_I4z45t8Y](https://youtu.be/me_I4z45t8Y)

## Descrição Geral

A Entrega 4.4 implementa as **subdivisões das reservas** do Reservas Acadêmicas, uma relação **N×N** com **Ajax**: uma
reserva pode usar só algumas partes de um recurso (as bancadas de um laboratório, o palco ou a plateia de um
auditório), e cada subdivisão aparece em várias reservas, em horários diferentes.

```
reservations (1) ──< (N) reservation_subdivision (N) >── (1) subdivisions >── (1) resources
```

É o que o RF02 prevê ("a reserva poderá contemplar o ambiente completo ou apenas uma de suas subdivisões"). Com isso,
duas turmas podem usar bancadas diferentes do mesmo laboratório ao mesmo tempo, sem que uma bloqueie a outra. As
subdivisões dependem do recurso escolhido, por isso o formulário as busca **por Ajax** ao trocar o recurso, sem
recarregar a página.

### O que foi entregue

**Usuário (discente, docente e técnico), em Minhas Reservas:**

| Ação | O que o usuário faz | Regra |
|------|---------------------|-------|
| **Registrar a relação** | Em "Nova Reserva" (ou na edição), escolhe o recurso; as subdivisões ativas aparecem como caixas de seleção, carregadas por Ajax | Nenhuma marcada = **recurso inteiro**; recurso sem subdivisões só é reservado inteiro |
| **Ver a relação** | Vê as subdivisões na página da reserva e na coluna "Subdivisões" da listagem | Sem ligações aparece "Recurso inteiro" |
| **Remover a relação** | Clica em "Remover" ao lado da subdivisão, na página da reserva, ou a desmarca na edição | Só em reserva **pendente**; apaga só a ligação, nunca a subdivisão |

**Técnico, na página do recurso (Recursos → recurso):**

| Ação | O que o técnico faz | Regra |
|------|---------------------|-------|
| **Cadastrar subdivisão** | Preenche "Nova subdivisão" e clica em "Cadastrar subdivisão" | Nome obrigatório e único dentro do recurso |
| **Remover subdivisão** | Clica em "Remover" na tabela de subdivisões e confirma | **Bloqueada** se a subdivisão já foi usada em alguma reserva |

### Regra de conflito por subdivisão

Duas reservas `pendente` ou `deferido` do **mesmo recurso**, na **mesma data** e com **horário sobreposto** só
conflitam se disputarem a mesma parte do recurso:

| Nova reserva | Reserva existente | Conflita? |
|--------------|-------------------|-----------|
| recurso inteiro | qualquer | **sim** |
| com subdivisões | recurso inteiro | **sim** |
| com subdivisões | com subdivisões, alguma em comum | **sim** |
| com subdivisões | com subdivisões, nenhuma em comum | não |

A mensagem continua "Horário indisponível para reserva.".

### Remoção com dependências

- **Subdivisão usada em reservas:** a remoção é bloqueada com "Não é possível remover uma subdivisão que já foi usada
  em reservas.". A aplicação confere a pivô **antes** de tentar apagar; no banco, a FK
  `reservation_subdivision.subdivision_id` é `RESTRICT`, e o `DELETE` direto falha com o erro 1451.
- **Reserva removida:** as ligações saem junto (`ON DELETE CASCADE`), porque a escolha das subdivisões faz parte da
  reserva.
- **Ligação removida da reserva:** só a linha da pivô sai; a subdivisão continua existindo.

### Requisição Ajax

O arquivo `public/assets/js/reservation_subdivisions.js` busca as subdivisões ao abrir o formulário (se já houver
recurso) e a cada troca do campo "Recurso", com `fetch` e `async`/`await`:

```
GET /resources/{resource_id}/subdivisions
Accept: application/json
```

Resposta (`200`, `Content-Type: application/json`), só com as subdivisões **ativas**, ordenadas por nome:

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

| Situação | Resposta | O que a tela mostra |
|----------|----------|---------------------|
| Recurso com subdivisões ativas | `200` com a lista | Uma caixa de seleção por subdivisão |
| Recurso sem subdivisões | `200` com `"subdivisions": []` | "Este recurso não tem subdivisões: a reserva será do recurso inteiro." |
| Recurso inexistente ou inativo | `404` | "Não foi possível carregar as subdivisões." |
| Sem login | `302` para `/login` | "Não foi possível carregar as subdivisões." |
| Durante a requisição | — | "Carregando subdivisões..." |

A URL vem da rota nomeada, gerada pelo PHP no atributo `data-url-template` do formulário, e os nomes das subdivisões
entram na página com `textContent` (nunca como HTML). A gravação continua pelo formulário: as caixas marcadas vão em
`reservation[subdivision_ids][]`, e o controller aceita só uma lista de ids numéricos (ausente = recurso inteiro;
qualquer outra forma é recusada com "não é um valor válido!").

### Rotas RESTful

| Verbo | URI | Nome | Acesso | O que faz |
|-------|-----|------|--------|-----------|
| GET | `/resources/{resource_id}/subdivisions` | `subdivisions.index` | qualquer usuário logado | Subdivisões ativas do recurso, em **JSON** (Ajax) |
| DELETE | `/reservations/{reservation_id}/subdivisions/{id}` | `reservation_subdivisions.destroy` | dono da reserva | Remove a ligação da reserva com a subdivisão |
| POST | `/resources/{resource_id}/subdivisions` | `subdivisions.create` | técnico | Cadastra uma subdivisão |
| DELETE | `/resources/{resource_id}/subdivisions/{id}` | `subdivisions.destroy` | técnico | Remove uma subdivisão sem reservas |

O registro e a edição da relação usam as rotas da reserva (`reservations.create` e `reservations.update`): as
subdivisões vão no mesmo formulário.

### Banco de dados

| Tabela | Colunas | Regras |
|--------|---------|--------|
| `subdivisions` | `id`, `resource_id`, `name`, `active` | FK para `resources` com `CASCADE`; `UNIQUE (resource_id, name)` |
| `reservation_subdivision` (pivô) | `id`, `reservation_id`, `subdivision_id` | `UNIQUE (reservation_id, subdivision_id)`; FK para `reservations` com `CASCADE` e para `subdivisions` com `RESTRICT` |

O detalhamento está na página **Modelo do Banco de Dados**, seção "Atualizações da Entrega 4.4".

### Testes automatizados

- **Aceitação** (Codeception + Selenium): carregamento por Ajax ao trocar o recurso (com espera pela resposta),
  registro da reserva com duas bancadas, visualização, remoção da ligação, desmarcar na edição, cadastro e remoção de
  subdivisão, bloqueio da subdivisão usada em reservas e as duas regras de conflito (subdivisões diferentes no mesmo
  horário são aceitas; a mesma subdivisão é recusada).
- **Unitários (models):** `Subdivision` (validações, `reservations()`, `hasReservations()`), `ReservationSubdivision`
  (validações, índice único no model e no banco, `CASCADE` e `RESTRICT`), `Resource` (`subdivisions()`,
  `activeSubdivisionOptions()`), `Reservation` (`subdivisions()`, gravação e sincronização da pivô) e
  `ReservationSchedule` (as quatro linhas da regra de conflito).
- **Integração:** o endpoint JSON (formato, ordem, só ativas, 404), o payload `subdivision_ids` do formulário, a
  remoção da ligação (reserva de outro usuário, reserva deferida) e o cadastro e a remoção pelo técnico.
- **Acesso:** sem login, todas as rotas redirecionam para o login; os três perfis recebem o JSON; cadastro e remoção de
  subdivisão só para o técnico.

## Pull Request Principal

[#46 — feat(reservation): entrega 4.4 — subdivisões das reservas com Ajax](https://github.com/edu-almeidaf/reservas-academicas/pull/46) (`epic/subdivisoes-reservas` → `main`)

PRs internas da entrega (todas integradas na branch `epic/subdivisoes-reservas`):

| PR | Título |
|----|--------|
| [#36](https://github.com/edu-almeidaf/reservas-academicas/pull/36) | feat(subdivision): adiciona models de subdivisão com relação NxN com as reservas |
| [#37](https://github.com/edu-almeidaf/reservas-academicas/pull/37) | feat(reservation): adiciona subdivisões à reserva com conflito por subdivisão |
| [#38](https://github.com/edu-almeidaf/reservas-academicas/pull/38) | feat(subdivision): adiciona endpoint JSON das subdivisões do recurso |
| [#41](https://github.com/edu-almeidaf/reservas-academicas/pull/41) | feat(reservation): adiciona escolha de subdivisões por Ajax no formulário da reserva |
| [#42](https://github.com/edu-almeidaf/reservas-academicas/pull/42) | feat(reservation): adiciona visualização e remoção das subdivisões da reserva |
| [#43](https://github.com/edu-almeidaf/reservas-academicas/pull/43) | feat(subdivision): adiciona cadastro e remoção de subdivisões com bloqueio por reservas |
| [#44](https://github.com/edu-almeidaf/reservas-academicas/pull/44) | test(subdivision): adiciona testes de aceitação das subdivisões da reserva |
| [#45](https://github.com/edu-almeidaf/reservas-academicas/pull/45) | docs: adiciona as subdivisões das reservas ao README |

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

### Dados de acesso

| Perfil | E-mail | Senha |
|--------|--------|-------|
| Discente | `discente@utfpr.edu.br` | `12345678` |
| Docente | `docente@utfpr.edu.br` | `12345678` |
| Técnico (admin) | `tecnico@utfpr.edu.br` | `12345678` |

O populate cria 9 subdivisões:

| Recurso | Subdivisões |
|---------|-------------|
| Laboratório de Informática 1 | Bancada 1, Bancada 2, Bancada 3, Bancada 4 (inativa) |
| Laboratório de Redes | Bancada A, Bancada B, Rack de servidores |
| Auditório Central | Palco, Plateia |

A `Bancada 1` e a `Bancada A` já estão em reservas do discente (por exemplo, as #11 e #13, pendentes) e servem para
testar o bloqueio da remoção; as demais estão livres.

### Reservar uma subdivisão e ver o Ajax

1. Entre com qualquer usuário, clique em **Minhas Reservas** → **Nova Reserva**.
2. Abra o DevTools (F12), aba **Network**, filtro **Fetch/XHR**.
3. Escolha o **Laboratório de Informática 1**: aparece a requisição `subdivisions`. Clique nela para ver a URL, o
   método `GET`, o cabeçalho `Accept: application/json`, o status `200`, o JSON (abas **Preview** e **Response**) e o
   tempo (aba **Timing**).
4. Marque duas bancadas, preencha o resto e clique em **Solicitar**. A página da reserva mostra as subdivisões, cada
   uma com o botão **Remover**.
5. Entre como técnico, abra **Recursos** → **Laboratório de Informática 1** e tente remover a `Bancada 1`.

### Ver o banco

```
./run db:console
SELECT * FROM reservation_subdivision;
SELECT r.id, s.name FROM reservations r
  JOIN reservation_subdivision rs ON rs.reservation_id = r.id
  JOIN subdivisions s ON s.id = rs.subdivision_id;
```

### Testes e qualidade

```
./run test           # unitários e de integração
./run test:browser   # aceitação (Codeception + Selenium)
./run phpcs
./run phpstan
```

## Conceitos e Referências

Conceitos aplicados nesta entrega, cada um com uma referência de livro: o trecho, a tradução, a seção e como o
conceito aparece no projeto. As traduções são livres. Os livros têm acesso aberto: o *Database Design* tem licença
Creative Commons (a edição on-line na Wikibooks tem o mesmo texto) e o *Eloquent JavaScript* é publicado
gratuitamente pelo autor em https://eloquentjavascript.net/ (a 4. ed., de 2024, e a 1. ed., de 2007, usada no
conceito 6 porque trata do `XMLHttpRequest`). Os trechos foram copiados das edições on-line.

### Resumo

| # | Conceito | Livro | Seção |
|---|----------|-------|-------|
| 1 | Relação N×N | Watt e Eng, *Database Design* | cap. 8, "Many to many (M:N) relationships" |
| 2 | `index unique: true` (índice único) | Watt e Eng, *Database Design* (+ Manual do MySQL) | cap. 8, "Candidate key" e "Alternate key" |
| 3 | Ajax | Haverbeke, *Eloquent JavaScript* (+ Garrett, 2005) | cap. 18, "HTTP and Forms" |
| 4 | Requisição síncrona × assíncrona | Haverbeke, *Eloquent JavaScript* | cap. 11, "Asynchronous Programming" |
| 5 | JSON | Haverbeke, *Eloquent JavaScript* | cap. 4, seção "JSON" |
| 6 | Estados da requisição (`readyState`) | Haverbeke, *Eloquent JavaScript*, 1. ed. (+ XMLHttpRequest Standard) | cap. 14, "HTTP requests" |
| 7 | `async`, *promise* e `await` | Haverbeke, *Eloquent JavaScript* | cap. 11, "Promises" e "Async functions" |

### 1. Definição conceitual de N×N

**Livro:** WATT, Adrienne; ENG, Nelson. *Database Design*. 2. ed. BCcampus, 2014. Cap. 8, "The Entity Relationship
Data Model", seção "Many to many (M:N) relationships". Livro: https://opentextbc.ca/dbdesign01/ · texto on-line:
https://en.wikibooks.org/wiki/Database_Design/The_Entity_Relationship_Data_Model

> "For a many to many relationship, consider the following points:
> - It cannot be implemented as such in the relational model.
> - It can be changed into two 1:M relationships. [...]
> - The composite entity table must contain at least the primary keys of the original tables.
> - The linking table contains multiple occurrences of the foreign key values. [...]
>
> For example, [...] a student can have many classes and a class can hold many students."

**Tradução:** "Num relacionamento muitos para muitos, considere os pontos a seguir: ele não pode ser implementado
diretamente no modelo relacional; ele pode ser transformado em dois relacionamentos 1:N; a tabela da entidade composta
precisa conter pelo menos as chaves primárias das tabelas originais; a tabela de ligação contém várias ocorrências dos
valores das chaves estrangeiras. Por exemplo, um aluno pode ter muitas turmas e uma turma pode ter muitos alunos."

**No projeto:** uma **reserva** pode usar várias **subdivisões** (a Bancada 1 e a Bancada 2 do Laboratório de
Informática 1), e uma subdivisão aparece em várias reservas (em dias ou horários diferentes). Como o livro diz, isso
não cabe numa coluna de nenhuma das duas tabelas: a relação vira a tabela de ligação (pivô) `reservation_subdivision`,
com as chaves das duas tabelas originais. Cada linha da pivô é uma ligação "esta reserva usa esta subdivisão", e a N×N
se decompõe em dois 1×N:

```
reservations (1) ──< (N) reservation_subdivision (N) >── (1) subdivisions
```

No framework, a relação aparece nos dois lados com `BelongsToMany`:

```php
// app/Models/Reservation.php — a reserva usa muitas subdivisões
public function subdivisions(): BelongsToMany
{
    return $this->belongsToMany(Subdivision::class, 'reservation_subdivision', 'reservation_id', 'subdivision_id');
}

// app/Models/Subdivision.php — a subdivisão aparece em muitas reservas
public function reservations(): BelongsToMany
{
    return $this->belongsToMany(Reservation::class, 'reservation_subdivision', 'subdivision_id', 'reservation_id');
}
```

### 2. `index unique: true`. A aplicação usa? Por quê?

**Livro:** WATT; ENG. *Database Design*. Cap. 8, seções "Candidate key" e "Alternate key".

> "A candidate key is a simple or composite key that is unique and minimal. It is unique because no two rows in a
> table may have the same value at any time. It is minimal because every column is necessary in order to attain
> uniqueness."
>
> "Alternate keys are all candidate keys not chosen as the primary key."

**Tradução:** "Uma chave candidata é uma chave simples ou composta que é única e mínima. É única porque duas linhas da
tabela nunca podem ter o mesmo valor. É mínima porque todas as colunas são necessárias para garantir a unicidade." /
"Chaves alternativas são todas as chaves candidatas que não foram escolhidas como chave primária."

**Documentação oficial do MySQL:** *MySQL 8.0 Reference Manual*, 15.1.15 "CREATE INDEX Statement", "Unique Indexes":
https://dev.mysql.com/doc/refman/8.0/en/create-index.html

> "A UNIQUE index creates a constraint such that all values in the index must be distinct. An error occurs if you try
> to add a new row with a key value that matches an existing row."

**Tradução:** "Um índice UNIQUE cria uma restrição pela qual todos os valores do índice precisam ser distintos. Ocorre
um erro se você tentar inserir uma linha nova com um valor de chave igual ao de uma linha existente."

**No projeto: sim, usa.** `index unique: true` é como o Rails escreve o índice único numa *migration*; no nosso
`database/schema.sql` ele é o `UNIQUE KEY`. A pivô tem `id` próprio como chave primária (o `Model` do framework depende
de um `id` para `save`, `destroy` e `findById`), e o par `(reservation_id, subdivision_id)` é a **chave alternativa**
do livro: composta, única e mínima.

```sql
CREATE TABLE reservation_subdivision (
    id INT AUTO_INCREMENT PRIMARY KEY,
    reservation_id INT NOT NULL,
    subdivision_id INT NOT NULL,
    UNIQUE KEY uq_reservation_subdivision (reservation_id, subdivision_id),
    ...
```

**Por quê:** sem o índice, a mesma subdivisão poderia ser ligada duas vezes à mesma reserva. O model já confere isso
(`Validations::uniqueness(['reservation_id', 'subdivision_id'], $this)`), mas a validação é um `SELECT` seguido de um
`INSERT`: duas requisições ao mesmo tempo podem passar as duas pelo `SELECT` antes de qualquer `INSERT`. O índice
único é a garantia no banco: o segundo `INSERT` falha com o erro 1062 (*Duplicate entry*). O mesmo vale para
`UNIQUE (resource_id, name)` em `subdivisions`: um recurso não tem duas subdivisões com o mesmo nome. O índice também
acelera a busca das ligações de uma reserva, porque `reservation_id` é a primeira coluna dele.

### 3. Definição de Ajax

**Livro:** HAVERBEKE, Marijn. *Eloquent JavaScript*. 4. ed. No Starch Press, 2024. Cap. 18, "HTTP and Forms",
seções "Fetch" e "Form fields". Texto on-line: https://eloquentjavascript.net/18_http.html

> "The interface through which browser JavaScript can make HTTP requests is called fetch."
>
> "[...] we can disable the regular way of submitting the form entirely [...] and have our program handle the input,
> possibly using fetch to send it to a server without reloading the page."

**Tradução:** "A interface pela qual o JavaScript do navegador faz requisições HTTP se chama `fetch`." / "Podemos
desativar o envio normal do formulário e deixar o nosso programa tratar os dados, possivelmente usando `fetch` para
enviá-los ao servidor sem recarregar a página."

**Origem do termo:** GARRETT, Jesse James. *Ajax: A New Approach to Web Applications*. Adaptive Path, 18 fev. 2005.
https://web.archive.org/web/2008/http://www.adaptivepath.com/ideas/essays/archives/000385.php

> "Ajax isn't a technology. It's really several technologies, each flourishing in its own right, coming together in
> powerful new ways. Ajax incorporates: standards-based presentation using XHTML and CSS; dynamic display and
> interaction using the Document Object Model; data interchange and manipulation using XML and XSLT; asynchronous data
> retrieval using XMLHttpRequest; and JavaScript binding everything together."

**Tradução:** "Ajax não é uma tecnologia. São várias tecnologias, cada uma forte por si só, que se juntam de um jeito
novo: apresentação com XHTML e CSS; exibição e interação dinâmicas com o DOM; troca de dados com XML e XSLT; busca
assíncrona de dados com `XMLHttpRequest`; e o JavaScript ligando tudo."

Ajax significa *Asynchronous JavaScript and XML*. Hoje o XML deu lugar ao JSON e o `XMLHttpRequest` ao `fetch`, mas a
ideia é a mesma: o JavaScript da página conversa com o servidor por baixo e atualiza só um pedaço da tela.

**No projeto:** no formulário da reserva, ao trocar o **Recurso**, o `public/assets/js/reservation_subdivisions.js`
faz `GET /resources/{id}/subdivisions` com `fetch`, recebe o JSON e monta as caixas de seleção das subdivisões no DOM.
A página não recarrega e o que o usuário já digitou (motivo, data, horário) continua no formulário.

### 4. Diferença entre requisição síncrona e assíncrona

**Livro:** HAVERBEKE. *Eloquent JavaScript*. Cap. 11, "Asynchronous Programming", seção "Asynchronicity". Texto
on-line: https://eloquentjavascript.net/11_async.html

> "In a synchronous programming model, things happen one at a time. When you call a function that performs a
> long-running action, it returns only when the action has finished and it can return the result. This stops your
> program for the time the action takes."
>
> "An asynchronous model allows multiple things to happen at the same time. When you start an action, your program
> continues to run. When the action finishes, the program is informed and gets access to the result [...]."

**Tradução:** "No modelo síncrono, as coisas acontecem uma de cada vez. Quando você chama uma função que executa uma
ação demorada, ela só retorna quando a ação termina e pode devolver o resultado. Isso para o programa durante todo o
tempo da ação." / "O modelo assíncrono permite que várias coisas aconteçam ao mesmo tempo. Quando você inicia uma
ação, o programa continua rodando. Quando a ação termina, o programa é avisado e recebe o resultado."

**No projeto:**

| | Envio do formulário (síncrono) | `fetch` das subdivisões (assíncrono) |
|---|---|---|
| Quem faz a requisição | O navegador, ao clicar em "Solicitar" | O nosso JavaScript, ao trocar o recurso |
| O que acontece com a página | É descartada e substituída pela resposta (o redirect do PRG) | Continua na tela e respondendo; só a lista de subdivisões muda |
| Resposta | HTML de uma página inteira | JSON com os dados |
| No DevTools (Network) | Tipo `document` | Tipo `fetch` |

Enquanto o `fetch` espera, a tela mostra "Carregando subdivisões..." e o usuário pode continuar digitando o motivo: a
espera é explícita, sob nosso controle, como diz o livro.

### 5. Definição e estrutura do JSON

**Livro:** HAVERBEKE. *Eloquent JavaScript*. Cap. 4, "Data Structures: Objects and Arrays", seção "JSON". Texto
on-line: https://eloquentjavascript.net/04_data.html

> "A popular serialization format is called JSON (pronounced "Jason"), which stands for JavaScript Object Notation. It
> is widely used as a data storage and communication format on the web, even with languages other than JavaScript."
>
> "JSON looks similar to JavaScript's way of writing arrays and objects, with a few restrictions. All property names
> have to be surrounded by double quotes, and only simple data expressions are allowed—no function calls, bindings, or
> anything that involves actual computation. Comments are not allowed in JSON."

**Tradução:** "Um formato de serialização popular se chama JSON (pronuncia-se 'Jason'), sigla de *JavaScript Object
Notation*. Ele é muito usado para guardar e trocar dados na web, inclusive com outras linguagens além do JavaScript." /
"O JSON se parece com o jeito de o JavaScript escrever listas e objetos, com algumas restrições: todo nome de
propriedade fica entre aspas duplas e só são permitidos dados simples, sem chamadas de função, variáveis ou qualquer
cálculo. Comentários não são permitidos."

**Estrutura:** um valor JSON é um **objeto** (`{ "chave": valor }`), uma **lista** (`[valor, valor]`), uma **string**
(aspas duplas), um **número**, `true`/`false` ou `null`. Objetos e listas se aninham. A especificação formal é a
RFC 8259 (https://www.rfc-editor.org/rfc/rfc8259).

**No projeto:** a resposta do endpoint é um objeto com duas chaves: `resource` (objeto) e `subdivisions` (lista de
objetos, cada um com `id` numérico e `name` string):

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

No PHP, a view `app/views/subdivisions/index.json.php` monta um array e o `renderJson` do framework chama
`json_encode`. A view monta `subdivisions` como **lista** (`[]`) de propósito: se mandasse o array `[id => nome]`
direto, o `json_encode` o transformaria num objeto (`{"1": "Bancada 1"}`), porque as chaves não começam em 0. No
JavaScript, `response.json()` faz o caminho inverso (o equivalente ao `JSON.parse` do livro).

### 6. Estados da requisição (`readyState`)

**Livro:** HAVERBEKE, Marijn. *Eloquent JavaScript*. 1. ed. 2007. Cap. 14, "HTTP requests" (texto e nota 3). Texto
on-line: https://eloquentjavascript.net/1st_edition/chapter14.html

> "When the third argument to open is true, the request is set to be 'asynchronous'. This means that send will return
> right away, while the request happens in the background. [...] A request object has a readyState property,
> indicating the state it is in. This will become 4 when the document has been fully loaded, and have a smaller value
> before that. To react to changes in this status, you can set the onreadystatechange property of the object to a
> function. This function will be called every time the state changes."
>
> "0 ('uninitialized') is the state of the object before open is called on it. Calling open moves it to 1 ('open').
> Calling send makes it proceed to 2 ('sent'). When the server responds, it goes to 3 ('receiving'). Finally, 4 means
> 'loaded'."

**Tradução:** "Quando o terceiro argumento do `open` é `true`, a requisição passa a ser 'assíncrona': o `send` retorna
na hora, enquanto a requisição acontece em segundo plano. [...] O objeto da requisição tem a propriedade `readyState`,
que indica o estado em que ele está. Ela vira 4 quando o documento foi totalmente carregado e tem um valor menor antes
disso. Para reagir às mudanças desse estado, atribui-se uma função à propriedade `onreadystatechange`, que é chamada a
cada mudança." / "0 ('não inicializado') é o estado do objeto antes de o `open` ser chamado. Chamar `open` o leva a 1
('aberto'). Chamar `send` o leva a 2 ('enviado'). Quando o servidor responde, ele vai para 3 ('recebendo'). Por fim, 4
significa 'carregado'."

Os nomes do livro (de 2007) são os que os navegadores usavam na época; a especificação atual deu nomes novos aos
mesmos cinco valores:

| Valor | Livro (2007) | Especificação atual |
|-------|--------------|---------------------|
| 0 | uninitialized | `UNSENT` |
| 1 | open | `OPENED` |
| 2 | sent | `HEADERS_RECEIVED` |
| 3 | receiving | `LOADING` |
| 4 | loaded | `DONE` |

**Especificação oficial:** WHATWG, *XMLHttpRequest Standard*, seção 3.4 "States": https://xhr.spec.whatwg.org/#states

> "unsent (numeric value 0): The object has been constructed.
> opened (numeric value 1): The open() method has been successfully invoked. During this state request headers can be
> set using setRequestHeader() and the fetch can be initiated using the send() method.
> headers received (numeric value 2): All redirects (if any) have been followed and all headers of a response have been
> received.
> loading (numeric value 3): The response body is being received.
> done (numeric value 4): The data transfer has been completed or something went wrong during the transfer (e.g.,
> infinite redirects)."

**Tradução:** "0, não enviada: o objeto foi criado. 1, aberta: o `open()` foi chamado; nesse estado é possível definir
cabeçalhos com `setRequestHeader()` e iniciar a requisição com `send()`. 2, cabeçalhos recebidos: os redirecionamentos
foram seguidos e todos os cabeçalhos da resposta chegaram. 3, carregando: o corpo da resposta está sendo recebido. 4,
concluída: a transferência terminou, ou algo deu errado durante ela."

**No projeto:** o `readyState` é uma propriedade do `XMLHttpRequest`, a API original do Ajax. O nosso código usa
`fetch`, a API atual, que não expõe esses estados: em vez de observar o `readyState` mudar, o `fetch` devolve uma
*promise* que se resolve quando os cabeçalhos chegam (o estado 2), e o `response.json()` outra que se resolve quando o
corpo termina de chegar (o estado 4). A mesma busca das subdivisões, escrita com `XMLHttpRequest`:

```js
const xhr = new XMLHttpRequest();                 // readyState 0 (UNSENT)
xhr.open('GET', '/resources/1/subdivisions');     // readyState 1 (OPENED)
xhr.setRequestHeader('Accept', 'application/json');
xhr.onreadystatechange = function () {
  // 2 (HEADERS_RECEIVED) → 3 (LOADING) → 4 (DONE)
  if (xhr.readyState === XMLHttpRequest.DONE) {
    if (xhr.status === 200) {
      const data = JSON.parse(xhr.responseText);
      console.log(data.subdivisions);
    } else {
      console.log('Não foi possível carregar as subdivisões.');
    }
  }
};
xhr.send();
```

Para mostrar os estados no vídeo, dá para colar esse código no Console do DevTools (logado, na página do formulário)
trocando o `if` por `console.log(xhr.readyState)`.

### 7. `async`, *promise* e `await`

**Livro:** HAVERBEKE. *Eloquent JavaScript*. Cap. 11, seções "Promises", "Failure" e "Async functions".

> "A promise is a receipt representing a value that may not be available yet. It provides a then method that allows
> you to register a function that should be called when the action for which it is waiting finishes."
>
> "Promises [...] can be either resolved (the action finished successfully) or rejected (it failed)."
>
> "An async function is marked by the word async before the function keyword. [...] When such a function or method is
> called, it returns a promise. As soon as the function returns something, that promise is resolved. If the body
> throws an exception, the promise is rejected."
>
> "Inside an async function, the word await can be put in front of an expression to wait for a promise to resolve and
> only then continue the execution of the function. If the promise rejects, an exception is raised at the point of the
> await."

**Tradução:** "Uma *promise* é um recibo que representa um valor que talvez ainda não esteja disponível. Ela tem o
método `then`, que registra uma função a ser chamada quando a ação esperada terminar." / "Uma *promise* pode ser
resolvida (a ação terminou com sucesso) ou rejeitada (falhou)." / "Uma função `async` é marcada pela palavra `async`
antes de `function`. Quando ela é chamada, devolve uma *promise*. Quando a função retorna algo, essa *promise* é
resolvida; se o corpo lança uma exceção, ela é rejeitada." / "Dentro de uma função `async`, a palavra `await` pode ser
colocada antes de uma expressão para esperar uma *promise* se resolver e só então continuar a função. Se a *promise*
for rejeitada, uma exceção é lançada no ponto do `await`."

**No projeto** (`public/assets/js/reservation_subdivisions.js`):

```js
async function loadSubdivisions(resourceId) {
  const url = container.dataset.urlTemplate.replace("__resource_id__", resourceId);
  const response = await fetch(url, { headers: { Accept: "application/json" } }); // 1ª promise: a resposta

  if (!response.ok) {
    throw new Error(`HTTP ${response.status}`);   // rejeita a promise de loadSubdivisions
  }

  const data = await response.json();             // 2ª promise: o corpo convertido do JSON
  return data.subdivisions;                       // resolve a promise de loadSubdivisions
}

async function refresh() {
  showMessage("Carregando subdivisões...");
  try {
    renderSubdivisions(await loadSubdivisions(select.value));
  } catch (error) {
    showMessage("Não foi possível carregar as subdivisões.");
  }
}
```

- `fetch` devolve uma *promise*; `await` pausa só a `loadSubdivisions`, não a página.
- O livro avisa que a *promise* do `fetch` se resolve "mesmo se o servidor respondeu com um código de erro"; por isso o
  código confere `response.ok` e lança um erro, que rejeita a *promise* da função.
- No `refresh`, o `await` dentro do `try/catch` transforma a rejeição (erro de rede, 404, 302 do login) numa exceção
  comum, e a tela mostra a mensagem de erro.

### Referências (ABNT)

HAVERBEKE, Marijn. **Eloquent JavaScript**. 1. ed. 2007. Disponível em:
https://eloquentjavascript.net/1st_edition/.

HAVERBEKE, Marijn. **Eloquent JavaScript**: a modern introduction to programming. 4. ed. San Francisco: No Starch
Press, 2024. Disponível em: https://eloquentjavascript.net/.

WATT, Adrienne; ENG, Nelson. **Database Design**. 2. ed. Victoria: BCcampus, 2014. Disponível em:
https://opentextbc.ca/dbdesign01/.

Fontes complementares (artigo, especificações e documentação oficial):

- BRAY, T. (ed.). **RFC 8259**: The JavaScript Object Notation (JSON) Data Interchange Format. IETF, 2017. Disponível
  em: https://www.rfc-editor.org/rfc/rfc8259.
- GARRETT, Jesse James. **Ajax**: a new approach to web applications. Adaptive Path, 18 fev. 2005. Disponível em:
  https://web.archive.org/web/2008/http://www.adaptivepath.com/ideas/essays/archives/000385.php.
- MYSQL. **MySQL 8.0 Reference Manual**: CREATE INDEX Statement. Disponível em:
  https://dev.mysql.com/doc/refman/8.0/en/create-index.html.
- WHATWG. **XMLHttpRequest Standard**. Disponível em: https://xhr.spec.whatwg.org/.

## Uso de Inteligência Artificial

### Ferramentas utilizadas

- **Claude Code** (Anthropic), usado na extensão do VS Code, em todas as PRs da entrega (#36 a #38 e #41 a #45) e na
  documentação.

### Finalidade

| Atividade | PR | Contribuição da IA |
|-----------|----|--------------------|
| Pivô e models | #36 | Ajuste da pivô (`id` + índice único), models `Subdivision` e `ReservationSubdivision`, relações `BelongsToMany` nos dois lados, seed e testes do índice único, do `CASCADE` e do `RESTRICT` no banco |
| Reserva com subdivisões | #37 | Atributo `subdivision_ids` (`null` = não mexer, `[]` = recurso inteiro), sincronização da pivô no `save()`, consulta de conflito por subdivisão e testes das quatro combinações |
| Endpoint JSON | #38 | `SubdivisionsController@index`, view `index.json.php` e testes de integração e de acesso |
| Formulário com Ajax | #41 | `reservation_subdivisions.js` com `fetch` e `async`/`await`, validação da lista no controller e testes |
| Visualização e remoção da relação | #42 | `ReservationSubdivisionsController@destroy`, nomes das subdivisões na listagem numa consulta só e testes |
| Gestão de subdivisões | #43 | `SubdivisionsController@create` e `destroy` com a validação do formulário no controller, o bloqueio por `hasReservations()` antes do `DELETE`, a seção de subdivisões na página do recurso e os testes de integração e de acesso |
| Testes de aceitação | #44 | Cests do carregamento por Ajax (com espera pela resposta), do registro, da visualização e da remoção da relação, da gestão de subdivisões e das regras de conflito |
| Documentação | #45, #46 | Redação do README, da descrição da PR final e desta página, e levantamento das referências dos conceitos |

### Exemplos de prompts e resultados

1. **Prompt:** "Ajuste a pivô reservation_subdivision para ter id e índice único, crie os models Subdivision e
   ReservationSubdivision com as relações BelongsToMany nos dois lados e o seed das subdivisões"
   **Resultado:** a ferramenta seguiu o model da pivô do projeto de referência (`ProblemUserReinforce`), criou os dois
   models, as relações em `Resource`, `Reservation` e `Subdivision`, o seed com 9 subdivisões e testes que gravam
   direto no banco para provar o índice único, o `CASCADE` e o `RESTRICT`.
2. **Prompt:** "Faça a reserva receber as subdivisões escolhidas, validar que são do recurso, gravar e remover as
   ligações da pivô ao salvar e considerar as subdivisões no conflito de horário"
   **Resultado:** o atributo `subdivision_ids` diferenciando "não mexer" (`null`) de "recurso inteiro" (`[]`), para
   que uma troca de status não apagasse as ligações, e a consulta de conflito com `EXISTS`/`NOT EXISTS`.
3. **Prompt:** "No formulário da reserva, carregue por Ajax as subdivisões do recurso escolhido e mostre uma caixa de
   seleção para cada uma, marcando as já escolhidas na edição, e valide no controller a lista enviada"
   **Resultado:** o JavaScript com `fetch`, a URL vinda da rota nomeada e os estados de carregando, vazio e erro. Um
   teste no navegador mostrou que o formulário mais comprido deixava o botão "Solicitar" fora da janela do navegador
   headless, quebrando 4 cenários de aceitação das reservas; a janela foi aumentada nesses testes.
4. **Prompt:** "Mostre as subdivisões da reserva na visualização e na listagem sem uma consulta por linha, e crie a
   remoção de uma subdivisão da reserva apagando só a ligação da pivô, apenas para reservas pendentes do usuário"
   **Resultado:** a remoção com a busca escopada pelo usuário e a guarda de reserva pendente, e uma consulta única para
   os nomes das subdivisões de toda a página da listagem.
5. **Prompt:** "Na página do recurso, permita ao técnico cadastrar e remover subdivisões, validando o formulário no
   controller e bloqueando com mensagem a remoção de uma subdivisão que já foi usada em reservas"
   **Resultado:** o cadastro e a remoção com a busca da subdivisão pela relação do recurso (subdivisão de outro recurso
   responde 404) e a conferência de `hasReservations()` antes do `destroy()`, para que o `RESTRICT` do banco não vire
   um erro 500.
6. **Prompt:** "Escreva os testes de aceitação da relação entre reservas e subdivisões, incluindo o carregamento por
   Ajax ao trocar o recurso, sem esperas fixas"
   **Resultado:** os Cests com `waitForElement`/`waitForText` esperando a resposta assíncrona antes de conferir a
   página. Cada Cest novo foi rodado três vezes seguidas para garantir que os testes não eram instáveis.

### Revisão e validação

Toda contribuição da IA foi revisada pelo autor da PR antes de pedir a revisão do time: leitura do diff, teste no
navegador (troca de recurso, solicitação com bancadas, edição e remoção), conferência da requisição no DevTools e da
tabela `reservation_subdivision` no banco, e os três jobs do CI (testes, testes de aceitação e qualidade de código).
Nenhuma PR foi integrada sem a aprovação de outro membro. As decisões de modelagem foram do time: a pivô com `id` e
índice único, `CASCADE` do lado da reserva e `RESTRICT` do lado da subdivisão, a regra de conflito por subdivisão e o
uso do Ajax só para carregar as subdivisões.
