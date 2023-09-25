|                   |                                                CSU003 - Solicitar Troco                                                |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Campo             | Descrição                                                                 |
| **Identificador** | CSU03                                                                     |
| **Nome**          | Solicitar troco                                                           |
| **Atores**        | Cliente                                                                   |
| **Sumário**       | O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda. |
| **Complexidade**  | Fácil                                                                     |
| **Regras de Negócio** | N/D                                                                     |
| **Pré-condições** | N/D                                                                       |
| **Pós-condição**  | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado. |
| **Pontos de Inclusão** | N/D                                                                   |
| **Pontos de Extensão** | N/D                                                                   |

### Fluxo Principal

| Ações do Ator                             | Ações do Sistema                                                                                     |
|------------------------------------------|------------------------------------------------------------------------------------------------------|
| 1. O Cliente solicita devolução do saldo restante como troco. |
|                                           | 2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda.              |
|                                           | 3. O Sistema zera o valor do saldo.                                                                  |
|                                           | 4. O sistema informa o saldo atual. Caso de Uso é encerrado.                                         |