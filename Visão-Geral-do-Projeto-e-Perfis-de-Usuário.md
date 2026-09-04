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