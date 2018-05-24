## Cenário 1 - Cadastrar uma receita do tipo fundo de reserva

**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** registrar o recebimento da taxa de fundo de reserva indicando qual apartamento realizou o pagamento juntamente com a data.\
**Então:** um registro da receita da taxa fundo de reserva deve ser criado do banco.\
**E:** deve ser somado no fundo de reserva atual.

## Cenário 2 - Cadastrar uma receita do tipo taxa condominial
**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** registrar o recebimento da taxa condominial indicando qual apartamento realizou o pagamento juntamente com a data.\
**Então:** um registro da receita deve ser criado do banco.\
**E:** deve ser somado ao valor da receita do mês da despesa.

## Cenário 3 - Cadastrar uma receita do tipo fundo de reserva com campos vazios.
**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** registrar o recebimento da taxa de fundo de reserva com campos vazios.\
**Então:** um registro da receita da taxa fundo de reserva não poderá ser criado no banco.\
**E:** uma mensagem de alerta devera ser mostrada(campos com "*" obrigatório).

## Cenário 4 - Cadastrar uma receita do tipo taxa condominial com campos vazios.
**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** registrar o recebimento da taxa condominial com campos vazios.\
**Então:** um registro da receita não poderá criado do banco.\
**E:** uma mensagem de alerta devera ser mostrada(campos com "*" obrigatório).