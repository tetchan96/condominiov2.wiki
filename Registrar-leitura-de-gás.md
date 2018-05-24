## Cenário 1- Registrar a leitura de gás dos apartamento.
**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** for necessário lançar a leitura feita do gás mensal individual dos apartamentos.\
**Então:** um registro de lançamento de leitura deve ser criado no banco.\
**E:** deve ser somado no valor do histórico do registro dos apartamentos.

## Cenário 2- Registrar a leitura dos apartamentos em valor menor ao mês anterior.
**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** for necessário lançar a leitura feita do gás mensal individual dos apartamentos.\
**Então:** um registro de lançamento de leitura não pode ter valor inferior a leitura feita no mês passado no banco.\
**E:** uma mensagem de alerta deve ser emitida ao usuário.

## Cenário 3- Registrar a leitura dos apartamentos em valor negativo (Número inferior ao mês anterior).
**Dado que:** o usuário esteja autenticado no sistema.\
**Quando:** for necessário lançar a leitura feita do gás mensal individual dos apartamentos.\
**Então:** um registro de lançamento de leitura de valor negativo não pode ser feito no banco.\
**E:** uma mensagem de alerta deve ser emitida ao usuário.

