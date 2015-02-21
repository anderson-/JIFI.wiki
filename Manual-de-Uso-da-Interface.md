# TUTORIAL DE COMO UTILIZAR A INTERFACE

### A plataforma JIFI (Java Interactive Flowchart Interpreter) é um software de programação 
### visual desenvolvido pelo PET-ECO, ou seja, uma interface gráfica que permite organizar 
### comandos na forma de um fluxograma que então é enviado ao robô, que então executa esses 
### comandos.
### Para um melhor entendimento de como manejar a plataforma JIFI, este tutorial foi divido 
### em quatro partes:


## 1 - Botões de Organização

### Estes botões são de suma importância ao usuário, portanto, com o intuito de ensinar com 
### cautela suas funcionalidades, são apresentados detalhadamente:

### Novo Arquivo: Fecha o projeto atual, limpa a simulação, e cria um programa vazio.
### Abrir: Abre um projeto salvo.
### Salvar: Salva o projeto atual (ambiente e código).
### Limpar Simulação: Remove todas as linhas colocadas na simulação ( esta simulação não 
### pode ser desfeita.
### Diminuir Tempo: Coloca uma espera a cada comando executado permitindo visualizar a 
### execução do programa lentamente.
###  Executar: Executa o programa criado.
###  Pausar: Pausa a execução do programa.
###  Parar: Interrompe a execução do programa e retorna ao primeiro comando.
###  Converter: Transforma o fluxograma em código fonte e vice-versa.
### Visão Lado a Lado: Permite visualizar a simulação e o programa lado a lado, clique outra 
### vez para separa-los.
### Atalhos do Programa: Exibe uma lista dos principais atalhos do programa.


## 2 – Aba de Feedback

### Esta aba apresenta um feedback ao usuário, ou seja, serve para reportar certas 
### informações importantes, como por exemplo se o robô está conectado, ou se o sinal de rádio está 
### sendo enviado.
### A aba permite se comunicar com o robô real e acompanhar os pacotes enviados, perdidos 
### e recebidos. 
### Para conectar a simulação virtual ou o robô real basta escolher a opção de conexão e 
### então clicar em conectar. Vale a pena ressaltar que a simulação virtual também é realizada 
### quando o tipo de conexão escolhida é a da porta USB (robô).
 
### A aba Terminal serve para visualizar mensagens enviadas pelo robô (comando “Exibir”).

### Mensagens como as apresentadas acima são muito uteis na programação, pois servem 
### como um guia já que informam ao usuário dados referentes ao que realmente está ocorrendo no 
### programa.


## 3 – Área de Desenvolvimento

### A aba de simulação é uma área que permite visualizar o robô se movendo e interagindo 
### com obstáculos conforme programado.
### Seguindo um exemplo básico em que o robô anda em linha reta por um determinado 
### tempo à uma certa velocidade, a execução é apresentada assim:

### A aba fluxograma é o editor de código, que permite definir o comportamento do robô em 
### sua interação com o meio ambiente. Antes de adicionar algum bloco de comando ou escrever por 
### código fonte o fluxograma se encontra nesse estado:
### No caso, BEGIN significa o começo do programa e END significa o final. Os blocos de 
### comando então são adicionados nesse espaço vazio. A seguir o mesmo exemplo apresentado 
### para a simulação em que o robô segue uma linha reta, porém agora sua forma em fluxograma:


## 4 – Botões de Desenvolvimento

RO### Para adicionar linhas e paredes na simulação ou então blocos de comando e comentários 
### ao fluxograma são utilizados os botões de desenvolvimento.
### Na aba de simulação os botões encontrados são:
### : Linha preta colocada no chão que pode ser detectada pelo sensor de 
### refletância.
### : Cria linhas no chão em forma de um polígono.
### : Parede ou obstáculo, detectado pelo sensor de distância.
### : Cria paredes em forma de um polígono.
### : Remove elementos na intersecção com esta linha.
### Exemplo aplicando os botões de desenvolvimento da aba simulação:

### Além disso, na aba fluxograma os botões de desenvolvimento são especificamente blocos 
### de comando, listados a seguir:
### : Usado para declarar e atualizar o valor de variáveis, criando fórmulas e 
### expressões algébricas.
### : Divide o fluxo em dois caminhos, um deles é escolhido pelo valor da condição 
### fornecida.
### : Repete os comandos internos enquanto a condição fornecida for verdadeira.
### : Interrompe o laço de execução quando é executado.
### : Obtém o valor de um sensor e o armazena em uma variável.
### : Envia uma mensagem para o robô mover as rodas, esquerda e direita, com 
### velocidade v1 e v2 respectivamente. Valores diferentes fazem o robô girar ou andar para trás.
###: Permite rotacionar o robô em ângulos bem definidos.
### : Mantém o robô se movendo ou faz o robô esperar por alguns milissegundos.
### : Quando executado exibe uma mensagem no Terminal, útil para saber o valor 
### de variáveis em alguns pontos do programa.
### : Usado para deixar notas e dicas sobre o funcionamento do seu programa, 
### não interfere na execução do mesmo.
### Para adicionar blocos de comando ao programa principal, basta dois cliques. Primeiro para 
### escolher o bloco e depois para soltar o bloco no local desejado. Depois do comando adicionado
### pode-se editaclicando duas vezes em cima do bloco.
 
 