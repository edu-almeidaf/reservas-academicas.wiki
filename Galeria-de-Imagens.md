## Vídeo Explicativo: [https://youtu.be/YqfVvppOH3s](https://youtu.be/YqfVvppOH3s)

## Descrição Geral

A Entrega 4.3 implementa a **galeria de imagens dos recursos** do Reservas Acadêmicas, uma relação **1×N**: um
recurso (laboratório, sala, auditório, equipamento) tem várias imagens, e cada imagem pertence a um único recurso.

```
resources (1) ──────< (N) resource_images
```

Com as fotos, quem vai reservar conhece o ambiente antes de pedir. A galeria é gerenciada pelo **técnico**, na área
administrativa (RNF05: só ele gerencia os ambientes). O link **Recursos** fica na barra superior e na área do técnico.

### O que foi entregue

| Ação | O que o técnico faz | Regra |
|------|---------------------|-------|
| **Listar recursos** | Vê todos os recursos com categoria e situação | Só o técnico acessa |
| **Ver a galeria** | Abre um recurso e vê as miniaturas das imagens | Galeria vazia mostra "Nenhuma imagem cadastrada." |
| **Enviar imagem** | Escolhe um arquivo e clica em "Enviar imagem" | JPEG ou PNG, até 2 MB, um por envio |
| **Remover imagem** | Clica em "Remover" na miniatura e confirma | Apaga o registro e o arquivo do disco |
| **Remover recurso** | Clica em "Remover recurso" e confirma | Só se o recurso nunca foi usado em reservas (RF09) |

### Validação do arquivo no backend

O serviço `App\Services\ResourceGallery`, equivalente ao `ProfileAvatar` do framework, valida todo envio. Ele para no
primeiro erro e mostra a mensagem no próprio campo:

| # | Regra | Mensagem |
|---|-------|----------|
| 1 | Um arquivo foi enviado | Selecione uma imagem. |
| 2 | Tamanho de até 2 MB | O arquivo deve ter no máximo 2 MB. |
| 3 | O upload chegou completo | Não foi possível enviar o arquivo. |
| 4 | Extensão `jpg`, `jpeg` ou `png` | Formato inválido. Envie uma imagem JPEG ou PNG. |
| 5 | Tipo MIME lido do **conteúdo** do arquivo (`finfo`) é `image/jpeg` ou `image/png` | O conteúdo do arquivo não é uma imagem JPEG ou PNG. |
| 6 | O arquivo é uma imagem de verdade (`getimagesize`) | O conteúdo do arquivo não é uma imagem JPEG ou PNG. |

**Como isto barra upload malicioso:**
- um `shell.php` é recusado pela extensão (regra 4);
- um `shell.php` renomeado para `foto.jpg` é recusado pelo conteúdo: o `finfo` lê `text/x-php` (regra 5);
- o tipo informado pelo navegador (`$_FILES[...]['type']`) **nunca** é usado, porque quem envia pode escrever
  qualquer coisa nele;
- o nome do arquivo é gerado pelo sistema (16 caracteres aleatórios) e a extensão gravada vem do MIME real. O nome
  enviado nunca vira nome de arquivo;
- o servidor web só entrega como arquivo estático as extensões de imagem, e nunca executa o que foi enviado.

Antes de chamar o serviço, o controller confere o formato de `$_FILES`. Um envio vazio ou montado de forma errada cai
direto no erro "Selecione uma imagem.".

### Integridade das relações

- **Excluir a entidade principal (o recurso):**
  - sem reservas: o banco apaga as imagens em cascata (`ON DELETE CASCADE`) e a aplicação apaga a pasta com os
    arquivos. O banco é apagado primeiro e os arquivos só depois que ele confirma;
  - com reservas: a exclusão é bloqueada com "Não é possível remover um recurso que já foi usado em reservas.", sem
    apagar nada. A aplicação confere as reservas **antes** de tentar apagar, porque no banco `reservations.resource_id`
    é `RESTRICT`.
- **Imagem para uma galeria inexistente**, barrada em três camadas:
  - na rota: `POST /resources/999/images` responde 404 "Recurso não encontrado";
  - no model: um `ResourceImage` com `resource_id` inexistente não é salvo ("não é um valor válido!");
  - no banco: `INSERT INTO resource_images (resource_id, ...) VALUES (999, ...)` falha com o erro 1452 da chave
    estrangeira.

### Rotas RESTful

Todas ficam no grupo do middleware `admin`: sem login, o usuário vai para o login; discente e docente voltam para a
própria área. A imagem é um recurso **aninhado** no recurso, o que deixa a relação 1×N visível na URL.

| Verbo | URI | Nome | O que faz |
|-------|-----|------|-----------|
| GET | `/resources` | `resources.index` | Lista os recursos |
| GET | `/resources/{id}` | `resources.show` | Galeria do recurso |
| DELETE | `/resources/{id}` | `resources.destroy` | Remove o recurso |
| POST | `/resources/{resource_id}/images` | `resource_images.create` | Envia uma imagem |
| DELETE | `/resources/{resource_id}/images/{id}` | `resource_images.destroy` | Remove uma imagem |

### Banco de dados

A tabela `resource_images` já existia no modelo do banco (ver **Modelo do Banco de Dados**):

| Coluna | Tipo | Uso |
|--------|------|-----|
| `id` | `INT` PK | Identificador da imagem |
| `resource_id` | `INT NOT NULL` FK → `resources.id` | A qual recurso a imagem pertence (`ON DELETE CASCADE`) |
| `file_path` | `VARCHAR(255)` | Caminho relativo à pasta de uploads: `resources/{id do recurso}/{nome aleatório}.{jpg ou png}` |
| `mime_type` | `VARCHAR(100)` | `image/jpeg` ou `image/png`, detectado pelo conteúdo |

O arquivo fica em `public/assets/uploads/resources/{id do recurso}/`, uma pasta por recurso.

### Testes automatizados

- **Aceitação** (Codeception + Selenium): os três cenários da planilha (upload, visualização e remoção de imagem, com
  o arquivo saindo do disco) e as regras: script disfarçado de imagem, extensão `.php`, envio sem arquivo, exclusão de
  recurso sem reservas e bloqueio do recurso reservado.
- **Unitários:**
  - models: `ResourceImage` (validações, relação `resource()`, URL e caminho do arquivo, FK e cascata no banco) e
    `Resource` (`images()`, `hasReservations()`, `statusLabel()`);
  - serviço de upload `ResourceGallery`: JPEG e PNG aceitos, nome aleatório, remoção e limpeza da pasta;
  - validações do arquivo: cada uma das seis regras, inclusive o script com extensão `.jpg` e o tipo falso enviado
    pelo navegador.
- **Integração:** upload real por HTTP (arquivo no disco e registro no banco), formatos errados de `$_FILES`, remoção
  de imagem (imagem de outro recurso responde 404) e exclusão do recurso com e sem reservas.
- **Acesso:** todas as rotas redirecionam para o login sem sessão e para a própria área no caso de discente e docente.

## Pull Request Principal

[#35 — feat(resource): entrega 4.3 — galeria de imagens dos recursos](https://github.com/edu-almeidaf/reservas-academicas/pull/35) (`epic/galeria-recursos` → `main`)

PRs internas da entrega (todas integradas na branch `epic/galeria-recursos`):

| PR | Título |
|----|--------|
| [#27](https://github.com/edu-almeidaf/reservas-academicas/pull/27) | feat(resource): adiciona model de imagens com relação 1xN com os recursos |
| [#28](https://github.com/edu-almeidaf/reservas-academicas/pull/28) | feat(resource): adiciona serviço de upload da galeria com validação de arquivo |
| [#29](https://github.com/edu-almeidaf/reservas-academicas/pull/29) | feat(resource): adiciona listagem de recursos e galeria na área administrativa |
| [#30](https://github.com/edu-almeidaf/reservas-academicas/pull/30) | feat(resource): adiciona envio de imagens para a galeria do recurso |
| [#31](https://github.com/edu-almeidaf/reservas-academicas/pull/31) | feat(resource): adiciona remoção de imagens da galeria do recurso |
| [#32](https://github.com/edu-almeidaf/reservas-academicas/pull/32) | feat(resource): adiciona exclusão de recursos com remoção da galeria |
| [#33](https://github.com/edu-almeidaf/reservas-academicas/pull/33) | test(resource): adiciona testes de aceitação da galeria de imagens |
| [#34](https://github.com/edu-almeidaf/reservas-academicas/pull/34) | docs: adiciona a galeria de imagens dos recursos ao README |

## Correções Posteriores

Integradas direto na `main`, depois da entrega:

| PR | Título |
|----|--------|
| [#39](https://github.com/edu-almeidaf/reservas-academicas/pull/39) | fix(resource): alinha o botão Voltar na página do recurso |
| [#40](https://github.com/edu-almeidaf/reservas-academicas/pull/40) | fix(docker): ajusta automaticamente as permissões da pasta de uploads |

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

### Permissão da pasta de uploads

O servidor web grava as imagens como o usuário `www-data`. A permissão da pasta é ajustada automaticamente quando os
containers sobem, então não é preciso nenhum comando manual.

### Dados de acesso

| Perfil | E-mail | Senha |
|--------|--------|-------|
| Discente | `discente@utfpr.edu.br` | `12345678` |
| Docente | `docente@utfpr.edu.br` | `12345678` |
| Técnico (admin) | `tecnico@utfpr.edu.br` | `12345678` |

Entre como técnico e clique em **Recursos**. As galerias começam vazias. Os recursos inativos `Laboratório de
Eletrônica` e `Projetor Multimídia 2` não têm reservas e servem para testar a exclusão em cascata; qualquer recurso
ativo tem reservas e mostra o bloqueio.

### Ver os arquivos e o banco

```
ls -la public/assets/uploads/resources/<id do recurso>/
./run db:console
SELECT id, resource_id, file_path, mime_type FROM resource_images;
```

### Testes e qualidade

```
./run test           # unitários e de integração
./run test:browser   # aceitação (Codeception + Selenium)
./run phpcs
./run phpstan
```

## Conceitos e Referências

Conceitos aplicados nesta entrega, cada um com uma referência de livro: o trecho, a tradução, a página e como o
conceito aparece no projeto. As traduções são livres. Os dois livros foram liberados gratuitamente: o *Database
Design* tem licença Creative Commons (a edição on-line na Wikibooks tem o mesmo texto) e o *RESTful Web Services* foi
liberado pelos autores. As páginas do *RESTful Web Services* seguem a numeração impressa do PDF.

### Resumo

| # | Conceito | Livro | Página |
|---|----------|-------|--------|
| 1 | Chave estrangeira (FK) | Watt e Eng, *Database Design* | cap. 8, "Foreign key" |
| 2 | Integridade referencial | Watt e Eng, *Database Design* | cap. 9, "Referential integrity" |
| 3 | `CASCADE`, `SET NULL` e `RESTRICT` | Watt e Eng, *Database Design* (+ Manual do MySQL) | cap. 9, "Foreign key rules" |
| 4 | `multipart/form-data` | Richardson e Ruby, *RESTful Web Services* (+ RFC 7578 e Manual do PHP) | p. 287–288 |
| 5 | MIME type | Richardson e Ruby, *RESTful Web Services* (+ RFC 2046) | p. 7 |

### 1. Definição de chave estrangeira (FK)

**Livro:** WATT, Adrienne; ENG, Nelson. *Database Design*. 2. ed. BCcampus, 2014. Cap. 8, "The Entity Relationship
Data Model", seção "Foreign key". Livro: https://opentextbc.ca/dbdesign01/ · texto on-line:
https://en.wikibooks.org/wiki/Database_Design/The_Entity_Relationship_Data_Model

> "A foreign key (FK) is an attribute in a table that references the primary key in another table OR it can be null.
> Both foreign and primary keys must be of the same data type."

**Tradução:** "Uma chave estrangeira (FK) é um atributo de uma tabela que referencia a chave primária de outra tabela
OU pode ser nula. A chave estrangeira e a chave primária precisam ter o mesmo tipo de dado."

**No projeto:** `resource_images.resource_id` é a chave estrangeira que referencia `resources.id`. É ela que cria a
relação 1×N: várias linhas de `resource_images` podem ter o mesmo `resource_id`. Ela é `INT NOT NULL`, do mesmo tipo
da chave primária, e não pode ser nula: toda imagem pertence a um recurso. No framework, a FK aparece nas duas pontas
da relação:

```php
// app/Models/Resource.php — o recurso tem muitas imagens
public function images(): HasMany
{
    return $this->hasMany(ResourceImage::class, 'resource_id');
}

// app/Models/ResourceImage.php — a imagem pertence a um recurso
public function resource(): BelongsTo
{
    return $this->belongsTo(Resource::class, 'resource_id');
}
```

### 2. Definição de integridade referencial

**Livro:** WATT; ENG. *Database Design*. Cap. 9, "Integrity Rules and Constraints", seção "Referential integrity".
Texto on-line: https://en.wikibooks.org/wiki/Database_Design/Integrity_Rules_and_Constraints

> "Referential integrity requires that a foreign key must have a matching primary key or it must be null. [...] It
> means the reference from a row in one table to another table must be valid."
>
> "To ensure that there are no orphan records, we need to enforce referential integrity. An orphan record is one whose
> foreign key FK value is not found in the corresponding entity – the entity where the PK is located."

**Tradução:** "A integridade referencial exige que uma chave estrangeira tenha uma chave primária correspondente ou
seja nula. [...] Significa que a referência de uma linha de uma tabela para outra tabela precisa ser válida." / "Para
garantir que não existam registros órfãos, precisamos impor a integridade referencial. Um registro órfão é aquele cujo
valor de chave estrangeira não é encontrado na entidade correspondente, a entidade onde está a chave primária."

**No projeto:** uma imagem órfã seria uma linha de `resource_images` apontando para um recurso que não existe. O
projeto impede isso em três camadas:
- **banco:** a `CONSTRAINT fk_resource_images_resource` recusa o `INSERT` com `resource_id` inexistente (erro 1452);
- **model:** `Validations::existsIn('resource_id', Resource::class, $this)` aponta o erro antes de chegar ao banco;
- **rota:** o controller busca o recurso pelo id da URL e responde 404 se ele não existir.

### 3. Definição de `CASCADE`, `SET NULL` e `RESTRICT`

**Livro:** WATT; ENG. *Database Design*. Cap. 9, seção "Foreign key rules".

> "Additional foreign key rules may be added when setting referential integrity, such as what to do with the child rows
> [...] when the record with the PK, part of the parent [...], is deleted or changed (updated). [...] Cascade Update and
> Cascade Delete. If these are not selected, the system will prevent the deletion or update of PK values in the parent
> table [...] if a child record exists."
>
> "In some databases, an additional option exists when selecting the Delete option called Set to Null. [...] the PK
> row is deleted, but the FK in the child table is set to NULL."

**Tradução:** "Regras adicionais de chave estrangeira podem ser definidas junto com a integridade referencial, como o
que fazer com as linhas filhas quando o registro com a chave primária, na tabela pai, é excluído ou alterado. [...]
Atualização em cascata e exclusão em cascata. Se elas não forem escolhidas, o sistema impede a exclusão ou a
alteração da chave primária na tabela pai se houver um registro filho." / "Em alguns bancos existe ainda a opção
Definir como Nulo: a linha da chave primária é excluída, mas a chave estrangeira na tabela filha passa a ser NULL."

**Documentação oficial do MySQL** (o banco do projeto): *MySQL 8.0 Reference Manual*, 15.1.20.5 "FOREIGN KEY
Constraints", "Referential Actions": https://dev.mysql.com/doc/refman/8.0/en/create-table-foreign-keys.html

> "CASCADE: Delete or update the row from the parent table and automatically delete or update the matching rows in the
> child table."
>
> "SET NULL: Delete or update the row from the parent table and set the foreign key column or columns in the child
> table to NULL."
>
> "RESTRICT: Rejects the delete or update operation for the parent table."

**Comparação**, ao excluir um recurso (tabela pai):

| Ação | O que acontece com as linhas filhas | No projeto |
|------|-------------------------------------|------------|
| `CASCADE` | São apagadas junto | `resource_images` e `subdivisions`: as imagens e subdivisões somem com o recurso |
| `SET NULL` | Ficam, com a FK nula (a coluna precisa aceitar `NULL`) | Não usado: uma imagem sem recurso não faria sentido, e `resource_id` é `NOT NULL` |
| `RESTRICT` | A exclusão do pai é recusada enquanto houver filhos | `reservations.resource_id`: um recurso com reservas não pode ser apagado (RF09) |

O `CASCADE` só apaga as **linhas** do banco: os **arquivos** no disco são apagados pela aplicação
(`$resource->gallery()->clear()`), logo depois que o banco confirma a exclusão. E, para o `RESTRICT` não virar um erro
de banco na tela, o controller confere `$resource->hasReservations()` antes e mostra uma mensagem.

### 4. Definição de `multipart/form-data` enctype

**Livro:** RICHARDSON, Leonard; RUBY, Sam. *RESTful Web Services*. O'Reilly, 2007. Cap. 9, "The Building Blocks of
Services", **p. 287–288**. PDF do livro: https://www.crummy.com/writing/RESTful-Web-Services/

> "The HTML standard defines two content types for form representations: application/x-www-form-urlencoded, which is
> for key-value pairs [...]; and multipart/form-data, which is for a combination of key-value pairs and uploaded
> files."

**Tradução:** "O padrão HTML define dois tipos de conteúdo para os formulários: `application/x-www-form-urlencoded`,
para pares de chave e valor, e `multipart/form-data`, para uma combinação de pares de chave e valor com arquivos
enviados."

**Especificação oficial:** RFC 7578, *Returning Values from Forms: multipart/form-data*, seção 4:
https://www.rfc-editor.org/rfc/rfc7578

> "A multipart/form-data body contains a series of parts separated by a boundary."

**Tradução:** "Um corpo `multipart/form-data` contém uma série de partes separadas por um delimitador (*boundary*)."

**Documentação oficial do PHP:** Manual do PHP, "Envio por método POST":
https://www.php.net/manual/pt_BR/features.file-upload.post-method.php

> "Tenha certeza que seu formulário de envio tenha o atributo `enctype="multipart/form-data"` do contrário o envio
> não irá funcionar."

**No projeto:** o formulário da galeria (`app/views/resources/show.phtml`) usa
`enctype="multipart/form-data"`. Sem ele, o navegador mandaria só o **nome** do arquivo, codificado como texto. Com
ele, o corpo da requisição tem uma parte por campo, separadas pelo *boundary*, e a parte do arquivo leva os bytes da
imagem. O PHP lê essas partes, grava o arquivo numa pasta temporária e entrega os dados em
`$_FILES['resource_image']` (`name`, `tmp_name`, `error`, `size`). O `ResourceImagesController` confere esse formato
antes de chamar o serviço de upload.

### 5. Definição de MIME type

**Livro:** RICHARDSON; RUBY. *RESTful Web Services*. Cap. 1, "HTTP: Documents in Envelopes", **p. 7**.

> "The response header Content-Type gives the media type of the entity-body. [...] There's a standard list of media
> types [...]. The most common media types designate textual documents (text/html), structured data documents
> (application/xml), and images (image/jpeg). In other discussions of REST or HTTP, you may see the media type called
> the "MIME type," "content type," or "data type.""

**Tradução:** "O cabeçalho Content-Type informa o tipo de mídia do corpo. [...] Existe uma lista padrão de tipos de
mídia. Os mais comuns indicam documentos de texto (`text/html`), documentos de dados estruturados (`application/xml`)
e imagens (`image/jpeg`). Em outras discussões sobre REST ou HTTP, o tipo de mídia aparece com os nomes 'MIME type',
'content type' ou 'data type'."

**Especificação oficial:** RFC 2046, *MIME Part Two: Media Types*: https://www.rfc-editor.org/rfc/rfc2046. MIME
significa *Multipurpose Internet Mail Extensions*: nasceu para permitir anexos e formatos não textuais no e-mail e foi
adotado pelo HTTP. O tipo tem duas partes, `tipo/subtipo`: em `image/png`, `image` é o tipo e `png` o subtipo. A lista
oficial é mantida pela IANA: https://www.iana.org/assignments/media-types/

**No projeto:**
- o model guarda o MIME de cada imagem na coluna `mime_type`, e os tipos aceitos ficam num lugar só
  (`ResourceImage::MIME_TYPES = ['image/jpeg' => 'jpg', 'image/png' => 'png']`);
- o tipo é **descoberto pelo conteúdo** do arquivo, com `finfo`, que lê os primeiros bytes (a "assinatura" do
  formato). O tipo que o navegador envia em `$_FILES[...]['type']` não é usado; o próprio Manual do PHP avisa que
  "o tipo mime não é verificado pelo PHP portanto não considere que esse valor será concedido";
- é o MIME real que decide a extensão gravada: um arquivo `image/png` vira `.png`, mesmo que tenha sido enviado com
  outro nome.

### Referências (ABNT)

RICHARDSON, Leonard; RUBY, Sam. **RESTful Web Services**. Sebastopol: O'Reilly Media, 2007. Disponível em:
https://www.crummy.com/writing/RESTful-Web-Services/.

WATT, Adrienne; ENG, Nelson. **Database Design**. 2. ed. Victoria: BCcampus, 2014. Disponível em:
https://opentextbc.ca/dbdesign01/.

Fontes complementares (especificações e documentação oficial):

- FREED, N.; BORENSTEIN, N. **RFC 2046**: Multipurpose Internet Mail Extensions (MIME) Part Two: Media Types. IETF,
  1996. Disponível em: https://www.rfc-editor.org/rfc/rfc2046.
- MASINTER, L. **RFC 7578**: Returning Values from Forms: multipart/form-data. IETF, 2015. Disponível em:
  https://www.rfc-editor.org/rfc/rfc7578.
- MYSQL. **MySQL 8.0 Reference Manual**: FOREIGN KEY Constraints. Disponível em:
  https://dev.mysql.com/doc/refman/8.0/en/create-table-foreign-keys.html.
- PHP. **Manual do PHP**: Envio por método POST. Disponível em:
  https://www.php.net/manual/pt_BR/features.file-upload.post-method.php.

## Uso de Inteligência Artificial

### Ferramentas utilizadas

- **Claude Code** (Anthropic), usado no terminal e na extensão do VS Code, em todas as PRs da entrega (#27 a #34) e
  na documentação.

### Finalidade

| Atividade | PR | Contribuição da IA |
|-----------|----|--------------------|
| Model e relações | #27 | Apoio na criação do model `ResourceImage`, das relações `images()`/`resource()` e dos testes de FK e cascata no banco |
| Serviço de upload | #28 | Apoio na criação do `ResourceGallery` com as seis validações de arquivo e dos testes do serviço |
| Lista e galeria | #29 | Apoio na lista de recursos, na galeria e nos testes de controller e de acesso |
| Envio de imagem | #30 | Implementou o `ResourceImagesController@create`, a validação do formato de `$_FILES` e os testes com upload real por HTTP |
| Remoção de imagem | #31 | Implementou o `destroy` com a busca escopada pela relação e os testes (imagem de outro recurso com 404) |
| Exclusão do recurso | #32 | Implementou o bloqueio por reservas antes do `DELETE` e os testes de cascata no banco e no disco |
| Testes de aceitação | #33 | Escreveu os Cests dos três cenários e das regras e encontrou a falha de permissão da pasta de uploads no CI |
| Documentação | #34, #35 | Redigiu o README, as descrições das PRs e esta página, e levantou as referências dos conceitos |

### Exemplos de prompts e resultados

1. **Prompt:** "Implemente o envio de imagem para a galeria do recurso, validando a forma de `$_FILES` no controller
   antes de chamar o serviço de upload, renderizando a galeria com o erro no campo e com testes de upload real por
   HTTP"
   **Resultado:** o controller com o `uploadedFile()`, a montagem da galeria num método só (usado pela página e pelo
   upload com erro) e testes de integração que enviam um arquivo de verdade para o servidor e conferem o arquivo no
   disco e o registro no banco.
2. **Prompt:** "Implemente a remoção de imagem da galeria, buscando a imagem pela relação do recurso para que imagem de
   outro recurso responda 404, apagando o registro e o arquivo do disco"
   **Resultado:** o `destroy` com `$resource->images()->findById()`. No teste de acesso, a ferramenta percebeu que a
   remoção redireciona (302) e não podia entrar no teste que espera 200, e criou um teste próprio para ela.
3. **Prompt:** "Implemente a exclusão de recurso na área administrativa: se o recurso já foi usado em reservas,
   bloqueie com mensagem antes de tentar apagar; senão, apague o recurso, deixe o banco remover as imagens em cascata e
   apague a pasta com os arquivos"
   **Resultado:** o `destroy` com `hasReservations()` antes do `DELETE`, evitando o erro do `RESTRICT`, e a limpeza da
   pasta só depois de o banco confirmar a exclusão.
4. **Prompt:** "O teste de aceitação de upload falhou no CI com `mkdir(): Permission denied`. Por que falhou?"
   **Resultado:** a análise mostrou que o job de aceitação não dava permissão de escrita na pasta de uploads, e que o
   teste de upload real da integração estava sendo **pulado** no CI desde a PR #30, porque os testes unitários criavam
   a pasta com outro dono. A correção do workflow entrou na PR #33, e o teste voltou a rodar de verdade.

### Revisão e validação

Toda contribuição da IA foi revisada pelo autor da PR antes de pedir a revisão do time: leitura do diff, teste no
navegador com o técnico e com outro perfil, conferência da pasta de uploads e da tabela `resource_images`, e os três
jobs do CI (testes, testes de aceitação e qualidade de código). Nenhuma PR foi integrada sem a aprovação de outro
membro. A IA acelerou a escrita do código e dos testes, mas não percebeu sozinha que um teste estava sendo pulado: foi
a leitura do log do CI que mostrou o problema (exemplo 4). As decisões de segurança (detectar o tipo pelo conteúdo,
gerar o nome do arquivo) e de integridade (o que acontece ao excluir um recurso com reservas) foram do time.
