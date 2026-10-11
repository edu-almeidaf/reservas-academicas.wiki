## Vídeo Explicativo: _a publicar_

## Descrição Geral

A Entrega 4.1 implementa a **autenticação** do Reservas Acadêmicas e a separação entre a **área administrativa** e a
**área do usuário** (RF01 — Fazer Login; RNF05 — controle de acesso por perfil). O usuário entra com o e-mail
acadêmico e a senha e é levado para a área do seu perfil. Cada área só pode ser acessada pelo perfil a que pertence.

| Perfil | Área | Rota | Quem é |
|--------|------|------|--------|
| Discente | Área do Discente | `/student` | Aluno (área do usuário) |
| Docente | Área do Docente | `/teacher` | Professor (área do usuário) |
| Técnico | Área Administrativa | `/admin` | Servidor com acesso administrativo |

### O que foi entregue

- **Login** com e-mail e senha. A senha fica salva só como hash (`password_hash`/`password_verify`). E-mail inexistente
  e senha errada mostram a mesma mensagem, para não revelar quais e-mails estão cadastrados.
- **Logout** por `POST` (botão "Sair" na barra superior). O ID da sessão é regenerado no login e no logout, para
  evitar *session fixation*.
- **Cadastro público** de discentes e docentes em `/signup`. O perfil técnico não pode ser escolhido no cadastro,
  nem forjando a requisição: ele só é criado pelo populate.
- **Controle de acesso**: o middleware `auth` protege as rotas autenticadas, e os middlewares `student`, `teacher` e
  `admin` exigem login **e** o perfil da área. Sem login, o usuário vai para o login com
  "Você deve estar logado para acessar essa página". Com outro perfil, volta para a própria área com
  "Você não tem permissão para acessar essa página".
- A raiz `/` leva cada usuário à sua área, ou ao login se não houver sessão.
- **Testes automatizados**: unitários (models e classes de apoio), de integração (controllers), de acesso às rotas
  públicas e autenticadas e de aceitação no navegador, cobrindo para os três perfis o acesso sem login, o login com
  dados incorretos, o login bem-sucedido, o logout, o bloqueio entre perfis e o cadastro.
- **CI no GitHub Actions** em toda PR: testes, testes de aceitação, PHPCS e PHPStan.

## Pull Request Principal

[#14 — feat(auth): entrega 4.1 — autenticação com áreas por perfil](https://github.com/edu-almeidaf/reservas-academicas/pull/14) (`epic/autenticacao` → `main`)

PRs internas da entrega (todas para a branch `epic/autenticacao`):

| PR | Título |
|----|--------|
| [#7](https://github.com/edu-almeidaf/reservas-academicas/pull/7) | ci: configura GitHub Actions e alinha User ao schema |
| [#8](https://github.com/edu-almeidaf/reservas-academicas/pull/8) | feat(user): adiciona perfis e validações ao model User |
| [#9](https://github.com/edu-almeidaf/reservas-academicas/pull/9) | feat(auth): adiciona login e logout de usuários |
| [#10](https://github.com/edu-almeidaf/reservas-academicas/pull/10) | feat(auth): adiciona áreas por perfil com controle de acesso |
| [#11](https://github.com/edu-almeidaf/reservas-academicas/pull/11) | feat(user): adiciona cadastro de usuários |
| [#12](https://github.com/edu-almeidaf/reservas-academicas/pull/12) | test(auth): adiciona testes de aceitação do fluxo de autenticação |
| [#13](https://github.com/edu-almeidaf/reservas-academicas/pull/13) | docs: adiciona instruções de execução e dados de acesso ao README |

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

### Testes e qualidade

```
./run test           # unitários e de integração
./run test:browser   # aceitação (Codeception + Selenium)
./run phpcs
./run phpstan
```

## Uso de Inteligência Artificial

### Ferramentas utilizadas

- **Claude Code** (Anthropic), usado no terminal e na extensão do VS Code, em todas as PRs da entrega.

### Finalidade

| Atividade | PR | Contribuição da IA |
|-----------|----|--------------------|
| CI e base de testes | #7 | Criou o workflow do GitHub Actions a partir do projeto de referência e alinhou o model `User` ao schema do banco, corrigindo os 19 testes que falhavam |
| Perfis do usuário | #8 | Implementou as constantes e os métodos de perfil do `User`, as validações `email` e `inclusion`, o populate via model e os testes unitários |
| Login e logout | #9 | Implementou o `AuthenticationsController`, os layouts, o logout por POST, a regeneração do ID da sessão e os testes de integração e de acesso |
| Áreas por perfil | #10 | Criou os middlewares de autorização por perfil, as três áreas, o redirecionamento da raiz e os testes de acesso com login real |
| Cadastro | #11 | Implementou o cadastro com proteção contra *mass assignment* e contra a escolha do perfil técnico, e os testes |
| Testes de aceitação | #12 | Escreveu os testes de aceitação dos três perfis com exemplos do Codeception |
| Documentação | #13 | Redigiu o README e a primeira versão desta página, e validou as instruções num clone limpo |

### Exemplos de prompts e resultados

1. **Prompt:** "Implemente os perfis discente, docente e técnico no model User, com as validações de perfil, e-mail e
   senha, e troque o seed em SQL por um seed via model"
   **Resultado:** constantes `PROFILE_*`, métodos `isStudent()`, `isTeacher()`, `isAdmin()`, `hasProfile()`,
   `homeRouteName()` e `profileLabel()`, as validações `Validations::email()` e `Validations::inclusion()`, o
   `UsersPopulate` e 9 testes unitários novos.
2. **Prompt:** "Implemente o login e o logout, com logout por POST e regeneração do ID da sessão"
   **Resultado:** controller, layouts e `Auth` com `session_regenerate_id(true)`. A ferramenta também validou o fluxo
   com `curl`: o ID da sessão muda após o login, e `GET /logout` responde 404.
3. **Prompt:** "Crie uma área para cada perfil acessível só pelo próprio perfil, sem alterar o framework, e faça a raiz
   redirecionar para a área de quem está logado"
   **Resultado:** classe abstrata `AuthorizeProfile` (padrão *Template Method*) e um middleware por perfil. Como o
   framework executa o middleware do grupo interno antes do externo, os grupos de perfil ficaram fora do grupo `auth`,
   e cada middleware verifica o login sozinho.
4. **Prompt:** "Implemente o cadastro de usuário (signup) com perfis discente/docente, protegido contra mass assignment"
   **Resultado:** `UsersController`, a view de cadastro, `User::isValidForSignup()` e os testes, incluindo um POST
   forjado com o perfil técnico e com `user[id]`.
5. **Prompt:** "Escreva os testes de aceitação do fluxo de autenticação para discente, docente e técnico"
   **Resultado:** Cests com `#[Examples]` por perfil para acesso sem login, login inválido e válido, logout, bloqueio
   entre perfis e cadastro.

### Análise crítica do time

- **Nenhum código entrou sem revisão:** cada PR teve o diff revisado pelo autor e aprovado por outro membro, e só
  entrou com os testes, o PHPCS e o PHPStan passando no CI.
- **Validação além dos testes:** os fluxos foram conferidos no navegador com os três usuários do populate (login,
  senha errada, "Sair", acesso às áreas dos outros perfis, cadastro com POST forjado).
- **Ajustes sobre o que a IA gerou:**
  - a ordem das validações do `User` foi conferida, porque o `addError` sobrescreve a mensagem do mesmo atributo;
  - os testes de controller precisaram limpar as mensagens flash entre os casos, e os testes de aceitação precisaram
    de ajustes na seleção do perfil no formulário e nos tipos exigidos pelo PHPStan;
  - a regra de proteção das branches no GitHub foi revisada: o padrão `epic/` não protegia a `epic/autenticacao` e foi
    corrigido para `epic/**`.
- **Decisões do time, não da ferramenta:** usar Bootstrap 5 no lugar do Tailwind, restringir o cadastro público a
  discentes e docentes, fazer o logout por POST e não alterar o framework nesta entrega.
- **Responsabilidade:** todos os integrantes conhecem o código entregue e podem explicar as decisões na apresentação.
