1 - Substituir a tabela profiles para enum
2 - unique no email e password_hash no lugar de password na tabela users
3 - Deixar só active na tabela resources e subdivisions
4 - reservation_statuses vira um enum e exclui a tabela
5 - reservations tirar o campo created_at que é automatico e termo de uso, inclusive dos requisitos
6 - Ter nos requisitos que as datas disponíveis vão ser fixas no backend e o horário dependerá da sala estar reservada ou não
