## Vídeo Explicativo: [https://www.youtube.com/watch?v=V3s7UQ8O7CU](https://www.youtube.com/watch?v=V3s7UQ8O7CU)

## Visão Geral do Projeto

O **Reservas Acadêmicas** é um sistema para gerenciamento e reserva de ambientes e recursos acadêmicos, como salas, laboratórios, auditórios, bancadas, computadores e equipamentos.

A plataforma permite consultar a disponibilidade dos recursos, solicitar e cancelar reservas, acompanhar aprovações e gerenciar ambientes de acordo com o perfil do usuário. Também oferece controle de acesso, prevenção de conflitos de agenda e suporte à reserva de ambientes completos ou de suas subdivisões.

## Perfis de Usuário

- **Discentes:** alunos que podem consultar, solicitar e cancelar reservas.
- **Docentes:** professores que podem solicitar, cancelar, analisar e aprovar reservas.
- **Técnicos:** servidores com acesso administrativo para aprovação de solicitações e gerenciamento dos ambientes e recursos.

---

## Requisitos Funcionais

| Identificador | RF01 |
| :--- | :--- |
| **Nome** | Fazer Login |
| **Descrição** | Permite que o usuário acesse o sistema utilizando seu e-mail acadêmico e senha, disponibilizando as funcionalidades correspondentes ao seu perfil. |
| **Atores** | Discentes, Docentes e Técnicos. |

| Identificador | RF02 |
| :--- | :--- |
| **Nome** | Solicitar Nova Reserva |
| **Descrição** | Permite solicitar a utilização de um ambiente, subdivisão ou equipamento para uma determinada data, horário e atividade.<br><br>A reserva poderá contemplar o ambiente completo ou apenas uma de suas subdivisões, conforme a configuração do recurso. |
| **Atores** | Discentes, Docentes e Técnicos. |

| Identificador | RF03 |
| :--- | :--- |
| **Nome** | Assinar Termo de Uso |
| **Descrição** | Permite que o usuário registre sua concordância com as regras institucionais e assuma responsabilidade pelo uso do recurso solicitado. |
| **Atores** | Discentes, Docentes e Técnicos. |

| Identificador | RF04 |
| :--- | :--- |
| **Nome** | Analisar Solicitações |
| **Descrição** | Permite visualizar os detalhes de uma solicitação pendente e registrar sua aprovação ou rejeição. |
| **Atores** | Docentes e Técnicos. |

| Identificador | RF05 |
| :--- | :--- |
| **Nome** | Cancelar Reserva |
| **Descrição** | Permite cancelar uma reserva pendente ou confirmada, liberando o período reservado para novas solicitações. |
| **Atores** | Discentes, Docentes e Técnicos. |

| Identificador | RF06 |
| :--- | :--- |
| **Nome** | Cadastrar Item |
| **Descrição** | Permite cadastrar novos ambientes, equipamentos ou subdivisões para utilização no sistema. |
| **Atores** | Técnicos. |

| Identificador | RF07 |
| :--- | :--- |
| **Nome** | Editar Item |
| **Descrição** | Permite atualizar informações, regras, disponibilidade e demais características de um ambiente ou recurso existente. |
| **Atores** | Técnicos. |

| Identificador | RF08 |
| :--- | :--- |
| **Nome** | Inativar Item |
| **Descrição** | Permite suspender temporariamente a disponibilidade de um ambiente ou recurso para novas reservas, mantendo seu histórico de utilização. |
| **Atores** | Técnicos. |

| Identificador | RF09 |
| :--- | :--- |
| **Nome** | Desativar Item |
| **Descrição** | Permite retirar permanentemente um ambiente ou recurso da disponibilidade para novas reservas, preservando seu histórico no sistema. |
| **Atores** | Técnicos. |

| Identificador | RF10 |
| :--- | :--- |
| **Nome** | Excluir Item |
| **Descrição** | Permite remover definitivamente um ambiente ou recurso que nunca tenha sido utilizado em uma reserva. |
| **Atores** | Técnicos. |

---

## Requisitos Não Funcionais

### Requisitos de Processo

| Identificador | RNF01 |
| :--- | :--- |
| **Nome** | Desenvolvimento |
| **Descrição** | O sistema será desenvolvido utilizando uma abordagem ágil e iterativa, permitindo a evolução gradual das funcionalidades e ajustes baseados no feedback dos usuários. |

### Requisitos de Produto

#### Desempenho e Disponibilidade

| Identificador | RNF02 |
| :--- | :--- |
| **Nome** | Tempo de Resposta |
| **Descrição** | As consultas de disponibilidade e as operações de confirmação de reserva devem apresentar tempo de resposta inferior a 3 segundos em condições normais de conexão. |

| Identificador | RNF03 |
| :--- | :--- |
| **Nome** | Concorrência |
| **Descrição** | O sistema deve suportar múltiplos usuários realizando consultas e solicitações simultaneamente, principalmente durante períodos de maior demanda, como o início do semestre letivo. |

| Identificador | RNF04 |
| :--- | :--- |
| **Nome** | Disponibilidade |
| **Descrição** | O sistema deve apresentar disponibilidade mínima de 99%, exceto durante períodos de manutenção programada. |

#### Segurança

| Identificador | RNF05 |
| :--- | :--- |
| **Nome** | Autenticação Institucional |
| **Descrição** | O sistema deve, preferencialmente, permitir integração com serviços institucionais de autenticação, como LDAP ou Active Directory, utilizando as credenciais acadêmicas já existentes. |

| Identificador | RNF06 |
| :--- | :--- |
| **Nome** | Controle de Acesso |
| **Descrição** | O sistema deve implementar controle de acesso baseado em perfis de usuário, garantindo que funcionalidades administrativas sejam acessíveis apenas por usuários autorizados. |

| Identificador | RNF07 |
| :--- | :--- |
| **Nome** | Auditoria |
| **Descrição** | Ações críticas, como aprovação, rejeição, cancelamento e exclusão de recursos, devem gerar registros de auditoria contendo o usuário responsável, data, horário e ação realizada. |

### Usabilidade

| Identificador | RNF08 |
| :--- | :--- |
| **Nome** | Responsividade |
| **Descrição** | A interface deve se adaptar a diferentes tamanhos de tela, permitindo o uso do sistema em computadores, tablets e smartphones sem perda significativa de funcionalidade. |

| Identificador | RNF09 |
| :--- | :--- |
| **Nome** | Identidade Visual |
| **Descrição** | A interface deve seguir o manual de identidade visual da instituição, incluindo padrões de cores, tipografia, logotipos e demais elementos definidos pela UTFPR. |

| Identificador | RNF10 |
| :--- | :--- |
| **Nome** | Feedback do Sistema |
| **Descrição** | O sistema deve apresentar mensagens claras e imediatas para informar o resultado das ações realizadas pelo usuário.<br><br>**Exemplos:**<br><ul><li>Reserva solicitada com sucesso.</li><li>Reserva cancelada com sucesso.</li><li>Horário indisponível para reserva.</li><li>Antecedência mínima não respeitada.</li></ul> |

| Identificador | RNF11 |
| :--- | :--- |
| **Nome** | Acessibilidade |
| **Descrição** | O sistema deve seguir, sempre que possível, as diretrizes de acessibilidade da WCAG e oferecer compatibilidade com tecnologias assistivas. Também poderá integrar ferramentas de acessibilidade, como o VLibras. |

### Requisitos Externos

| Identificador | RNF12 |
| :--- | :--- |
| **Nome** | Conformidade com a LGPD |
| **Descrição** | O tratamento de dados pessoais deve estar em conformidade com a Lei Geral de Proteção de Dados (LGPD), garantindo segurança, privacidade e utilização adequada das informações dos usuários. |

| Identificador | RNF13 |
| :--- | :--- |
| **Nome** | Regimento Institucional |
| **Descrição** | As regras de negócio relacionadas a prazos, prioridades, permissões e utilização dos ambientes devem estar de acordo com os regulamentos internos da instituição. |

| Identificador | RNF14 |
| :--- | :--- |
| **Nome** | Compatibilidade |
| **Descrição** | O sistema deve ser compatível com versões atuais dos principais navegadores:<br><ul><li>Google Chrome</li><li>Mozilla Firefox</li><li>Microsoft Edge</li><li>Safari</li></ul> |

## Requisitos Técnicos

| Categoria | Detalhes |
| :--- | :--- |
| **Tecnologias Utilizadas** | <ul><li>**PHP:** utilizado no desenvolvimento da aplicação e das regras de negócio.</li><li>**MySQL:** utilizado para armazenar e organizar os dados do sistema.</li></ul> |
| **Justificativa** | Essas tecnologias foram escolhidas por serem amplamente utilizadas no desenvolvimento web, possuírem boa integração entre si e oferecerem estabilidade e facilidade de manutenção. |