| Descrição do defeito                                               | Tipo      | Impacto  | Local                   |
|-------------------------------------------------------------------|-----------|----------|-------------------------|
| Construtor da classe TicketMachine está recebendo o parametro "valor" ao invés de "precoDoBilhete" | Comissão  | Baixo    | Classe TicketMachine    |
| Método getTroco da classe TicketMachine não está usando o TrocoIterator, ao invés disso está usando um Iterator de Integer comum. | Comissão  | Alto     | Classe TicketMachine    |
| O método getTroco() está retornando null, o que significa que a máquina não está fornecendo o troco. | Comissão  | Crítico  | Classe TicketMachine    |
| Existe um método a mais na classe "TrocoIterator": remove()        | Excesso   | Baixo    | Classe TrocoIterator    |
| Não utilização do index proveniente do laço for dentro da função inserir da classe TicketMachine para acessar a posição correta do array papelMoeda no trecho (está sempre acessando a posição 1, ao invés da posição i): if (papelMoeda[1] == quantia) { | Dados     | Crítico  | Classe TicketMachine    |
| Na construtor da classe Troco, está sendo feito o acesso a posição do 1 do array de papeisMoeda 2 vezes: para notas de 5 e de 2. O correto seria que para as notas de 2 o acesso fosse feito na posição 0 do array. | Dados     | Crítico  | Classe Troco            |
| Os loops while do construtor da classe Troco estão em um loop infinito, pois não está sendo atualizado o parametro valor dentro desses loops. A cada iteração, esse valor deveria ser atualizado. | Controle  | Crítico  | Classe Troco            |
| Os loops while do construtor da classe Troco não são necessários, uma vez que é possível calcular a quantidade de notas através da divisão inteira e resto da divisão. | Desempenho | Crítico  | Classe Troco            |
| Na classe TrocoIterator, os métodos hasNext() e next() estão em loop infinito, pois o incremento em i deve ser i-- em vez de i++, caso contrário, ele irá aumentar infinitamente. | Controle  | Crítico  | Classe TrocoIterator    |
