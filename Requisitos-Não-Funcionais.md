## Requisitos Não Funcionais

### Requisitos de Processo

#### RNF01 - Desenvolvimento

O sistema será desenvolvido utilizando uma abordagem ágil e iterativa, permitindo a evolução gradual das funcionalidades e ajustes baseados no feedback dos usuários.

### Requisitos de Produto

#### Desempenho e Disponibilidade

##### RNF02 - Tempo de Resposta

As consultas de disponibilidade e as operações de confirmação de reserva devem apresentar tempo de resposta inferior a 3 segundos em condições normais de conexão.

##### RNF03 - Concorrência

O sistema deve suportar múltiplos usuários realizando consultas e solicitações simultaneamente, principalmente durante períodos de maior demanda, como o início do semestre letivo.

##### RNF04 - Disponibilidade

O sistema deve apresentar disponibilidade mínima de 99%, exceto durante períodos de manutenção programada.

#### Segurança

##### RNF05 - Autenticação Institucional

O sistema deve, preferencialmente, permitir integração com serviços institucionais de autenticação, como LDAP ou Active Directory, utilizando as credenciais acadêmicas já existentes.

##### RNF06 - Controle de Acesso

O sistema deve implementar controle de acesso baseado em perfis de usuário, garantindo que funcionalidades administrativas sejam acessíveis apenas por usuários autorizados.

##### RNF07 - Auditoria

Ações críticas, como aprovação, rejeição, cancelamento e exclusão de recursos, devem gerar registros de auditoria contendo o usuário responsável, data, horário e ação realizada.

### Usabilidade

#### RNF08 - Responsividade

A interface deve se adaptar a diferentes tamanhos de tela, permitindo o uso do sistema em computadores, tablets e smartphones sem perda significativa de funcionalidade.

#### RNF09 - Identidade Visual

A interface deve seguir o manual de identidade visual da instituição, incluindo padrões de cores, tipografia, logotipos e demais elementos definidos pela UTFPR.

#### RNF10 - Feedback do Sistema

O sistema deve apresentar mensagens claras e imediatas para informar o resultado das ações realizadas pelo usuário.

Exemplos:

- Reserva solicitada com sucesso.
- Reserva cancelada com sucesso.
- Horário indisponível para reserva.
- Antecedência mínima não respeitada.

#### RNF11 - Acessibilidade

O sistema deve seguir, sempre que possível, as diretrizes de acessibilidade da WCAG e oferecer compatibilidade com tecnologias assistivas.

Também poderá integrar ferramentas de acessibilidade, como o VLibras.

### Requisitos Externos

#### RNF12 - Conformidade com a LGPD

O tratamento de dados pessoais deve estar em conformidade com a Lei Geral de Proteção de Dados (LGPD), garantindo segurança, privacidade e utilização adequada das informações dos usuários.

#### RNF13 - Regimento Institucional

As regras de negócio relacionadas a prazos, prioridades, permissões e utilização dos ambientes devem estar de acordo com os regulamentos internos da instituição.

#### RNF14 - Compatibilidade

O sistema deve ser compatível com versões atuais dos principais navegadores:

- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari

## Requisitos Técnicos

O sistema será desenvolvido utilizando as seguintes tecnologias: