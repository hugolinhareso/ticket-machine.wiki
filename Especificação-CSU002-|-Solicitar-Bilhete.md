|                   |                             CSU002 - Solicitar Bilhete                                                |
|:-----------------:|:-----------------------------------------------------------------------------------------------------------------------:|
| Campo             | Descrição                                                                 |
| **Identificador** | CSU02                                                                     |
| **Nome**          | Solicitar bilhete                                                         |
| **Atores**        | Cliente                                                                   |
| **Sumário**       | Um único bilhete de transporte é impresso.                                |
| **Complexidade**  | Fácil                                                                     |
| **Regras de Negócio** | N/D                                                                     |
| **Pré-condições** | N/D                                                                       |
| **Pós-condição**  | Um bilhete é impresso e seu valor é debitado do saldo disponível do cliente                    |
| **Pontos de Inclusão** | N/D                                                                   |
| **Pontos de Extensão** | N/D                                                                   |

### Fluxo Principal

| Ações do Ator                             | Ações do Sistema                                                                                     |
|------------------------------------------|------------------------------------------------------------------------------------------------------|
| 1. O Cliente solicita impressão do bilhete de transporte. |
|                                           | 2. O Sistema verifica o saldo, debita o valor e emite o bilhete.                                                    |
|                                           | 3. O sistema informa o saldo atual da máquina. Caso de Uso é encerrado.                                         |

### Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.

| Ações do Ator                             | Ações do Sistema                                                                                     |
|------------------------------------------|------------------------------------------------------------------------------------------------------|
|                                           | 1. O Sistema informa que o saldo é insuficiente.                                                     |
|                                           | 2. Volta ao passo 3 do Fluxo Principal.                                                              |