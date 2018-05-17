## Cenário 1 - Cadastrar uma receita do tipo fundo de reserva

**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** registrar o recebimento da taxa de fundo de reserva indicando qual apartamento realizou o pagamento juntamente com a data.\
**Então:** um registro da receita da taxa fundo de reserva deve ser criado do banco.\
**E:** deve ser somado no fundo de reserva atual.

## Cenário 2 - Cadastrar uma receita do tipo taxa condominial
**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** registrar o recebimento da taxa condominial indicando qual apartamento realizou o pagamento juntamente com a data.\
**Então:** um registro de despesa deve ser criado do banco.\
**E:** deve ser somado ao valor de despesas do mês da despesa.