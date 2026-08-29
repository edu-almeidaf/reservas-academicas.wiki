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