# JIFI
JIFI é um interpretador de fluxogramas interativo de código aberto feito em Java, seu objetivo é auxiliar o ensino de lógica de programação. A [linguagem visual](http://en.wikipedia.org/wiki/Visual_programming_language) foi criada com tipagem dinâmica, como JavaScript, e sendo estruturalmente igual a outras como C e Java, porém sem elementos sintáticos, permitindo que códigos escritos nessas linguagens possam ser facilmente portados para o JIFI e vice-versa.
Durante a edição do fluxograma é exibido um painel lateral, o qual lista os comandos disponíveis para uso. O usuário clica para selecionar um comando pode inclui-lo no código clicando uma segunda vez, na posição desejada.

# Estrutura de um fluxograma
O principal componente de armazenamento de dados do JIFI é o fluxograma. Cada programa criado no JIFI possui apenas a função principal, que é definida por uma classe própria. A ordem hierárquica dos elementos constituíntes do fluxograma é mostrada na figura a baixo.

![](https://github.com/anderson-/JIFI/blob/master/wiki/img/doc/diagrama.png)

Todos os elementos herdam as propriedades da classe procedimento, blocos são definidos como um conjunto de elementos, tanto o elemento responsável pelo laço de repetição quanto o que representa a função principal são fundamentalmente similares aos blocos de comando. O elemento divisor do fluxo, o condicional, é composto por dois blocos distintos, um para cada valor booleano gerado ao avaliar a expressão.

A estrutura em que os comandos são orgranizados dentro do fluxograma define a forma que o interpretador irá executar o programa e quais suas possíveis limitações de desempenho e memória. O fluxograma é construído como um conjunto de comandos e blocos de comandos,  definidos como listas duplamente encadeadas. Cada comando possui a referencia do elemento anterior, posterior e o pai, que indica qual bloco contém o dado elemento.

![](https://github.com/anderson-/JIFI/blob/master/wiki/img/doc/lista.png)

No diagrama acima é apresentado o relacionamento entre os comandos A, B e C, respectivamente, na forma de uma lista duplamente encadeada, assim como encontrados dentro de um bloco de comandos, porém sem mostrar a referencia para o elemento pai, que neste caso seria o bloco formando por esses elementos. Foi escolhido uma lista duplamente encadeada como estrutura de dados padrão dos blocos pois permite que cada elemento acesse o elemento é anterior e posterior ao mesmo, útil ao desenhar o bloco. Utilizando essa estrutura os elementos podem ser acessados sequencialmente em um elemento de bloco ou uma função pode ser percorrida como uma árvore dependendo do contexto (desenho, verificação de variáveis declaradas, otimizações, etc.). 

![](https://github.com/anderson-/JIFI/blob/master/wiki/img/doc/função.png)

# Comandos
O funcionamento interno dos comandos utiliza um sistema de execução que necessita de duas funções para funcionar. `public void begin()` é responsável por inicializar o comando, em seguida `public boolean perform()` indica se o comando foi executado com sucesso, retornando `false` enquanto o comando estiver em execução, uma pausa de aproximadamente 5ms é inserida entre as chamadas desta função até que a mesma retorne `true`, ou uma exceção seja lançada.

## Bloco de comandos
O JIFI, durante a execução do código, utiliza escopo dinâmico, onde o final do bloco de comandos ou função, indica o fim da vida util dos identificadores (variáveis) declarados dentro do mesmo. Essa técnica foi implementada adicionado-se um comando que marca o final da lista duplamente encadeada, este elemento tem o papel de reiniciar o escopo de nomes de variaveis.
![](https://github.com/anderson-/JIFI/blob/master/wiki/img/doc/bloco.png)

Este método permite a verificação de escopo de forma automática durante a execução, onde uma exceção é lançada caso um estado inválido seja identificado. Laços de repetição também se beneficiam dessa estrutura, que torna simples a construção dos mesmos, durante a chamada da função `public void begin()` o fluxo de execução é direcionado à sub-lista de acordo com o resultado da expreção booleana, e redirecionado ao comando de repetição pelo comando delimitador final.

## Condicional
![](https://github.com/anderson-/JIFI/blob/master/wiki/img/doc/condicional.png)
# Parser
![](https://github.com/anderson-/JIFI/blob/master/wiki/img/doc/parser.png)
# Interpretador
# Sistema de controle
O sistema de controle utilizado nos robôs simulados no JIFI ou utilzado em projetos baseados em Arduino (RobôF), foi projetado para permitir que múltiplas tarefas sejam realizadas de forma aparantemente simultânea, sem interromper a comunicação do sistema com outros perifericos durante o processamento dos comandos, ações ou ao atualizar os sensores. Isso foi realizado utilizando um escalonador, onde pequenas partes de difententes processos sejam realizadas sequencialmente, passando a impressão de paralelismo.
# Componentes
## Dispositivos
## Ações
## Conexões
# Protocolo
# Suporte a Arduino e a outros sistemas microcontrolados
# Simulação
## ambiente e percepção

# Próximos passos

A segunda versão do JIFI, ainda em desenvolvimento, é baseada em um novo Framework, o S3F, 
uma das principais características desse Framework é criação plugins em pacotes JAR facilmente acessíveis pelo programa principal e de módulos em JavaScript, escritos e interpretados em tempo de execução, tornado o JIFI uma ferramenta para desenvolvimento e simulação de sistemas genéricos, podendo ser utilizada em varias áreas e disciplinas acadêmicas.
