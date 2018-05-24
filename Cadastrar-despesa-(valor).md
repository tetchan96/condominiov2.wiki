## Cenário 1 - Cadastrar uma despesa do tipo fundo de reserva

**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** cadastrar uma despesa com valor, nome da despesa o mês e a natureza orçamentária do tipo fundo de reserva.\
**Então:** um registro de despesa deve ser criado do banco.\
**E:** deve ser debitado no fundo de reserva atual.

## Cenário 2 - Cadastrar uma despesa do tipo taxa condominial
**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** cadastrar uma despesa com valor, nome da despesa o mês e a natureza orçamentária do tipo taxa de condominio.\
**Então:** um registro de despesa deve ser criado do banco.\
**E:** deve ser somado ao valor de despesas do mês da despesa.

## Cenário 3 - Cadastrar Despesas do tipo fundo de reserva com campos vazios.
**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** cadastrar uma despesa com valor, nome da despesa o mês e a natureza orçamentária do tipo fundo de reserva e quando um dos valores estiverem vazios.\
**Então:** um registro de despesas não poderá ser criado no banco.\
**E:** uma mensagem de alerta devera ser mostrada(campos com "*" obrigatório).

## Cenário 4 - Cadastrar uma despesa do tipo taxa condominial com campos vazios.
**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** cadastrar uma despesa com valor, nome da despesa o mês e a natureza orçamentária do tipo taxa de condomínio, quando um campo estiver vazio.\
**Então:** um registro de despesa não poderá ser criado do banco.\
**E:** uma mensagem de alerta devera ser mostrada(campos com "*" obrigatório).