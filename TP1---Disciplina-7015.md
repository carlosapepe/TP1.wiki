### Projeto: Reprodução do Artigo Jellyfish: Networking Data Center Randomly 

Fonte: http://pbg.cs.illinois.edu/papers/jellyfish-nsdi12.pdf

Código: https://github.com/carlosapepe/TP1

### O artigo 

O problema de expansão de data center de forma incremental para atender os requisitos de um data center apresenta diversos desafios que ao longo do tempo uma grande diversidade trabalhos vêm tentando resolver, já que a expansão desses data centers precisa atender requisitos como, largura de banda, aumento do número de servidores que crescem frequentemente. O aumento de servidores se dá pela grande demanda de diversos novos serviços. Assim, diversas soluções abordam o problema para redes de alta capacidade, entretanto poucas consideram a questão do problema da expansão incremental de data centers de forma a preservar as propriedades estruturais, ou seja, sem a substituição de elementos da rede. A principal topologia empregada era a de Fat tree, que são altamente estrutura dificultando a expansão incremental de data center. Proposta como a Scafida e SWCD são similares a ideia do Jellyfish já que empregam a aleatoriedade, mas necessitam de correlação entre as arestas de ligação.   

### Jellyfish 

Apresenta uma abordagem que visa criar uma topologia não estruturada, aleatória, de alta capacidade, permitindo ainda uma fácil expansão incremental. Jellyfish adiciona links aleatoriamente entre os switches para formar um gráfico aleatório regular. Esse método permite que switches e hosts sejam adicionados individualmente para formar redes de tamanho arbitrário. Assim diferente dos trabalhos da literatura a maior contribuição do Jellyfish está na utilização de grafos aleatórios para permitir uma maior expansão e na quantificação dos ganhos de eficiência que os grafos trazem sobre as topologias utilizadas em data center. 

Assim os diversos experimentos foram rodados, sendo possível constatar que, além de permitir a expansão incremental, a Jellyfish é mais eficiente em termos de custos do que o Fat tree, permitindo a utilização de 25% mais servidores usando os mesmos equipamentos de comutação. Foi constatado também que topologias Jellyfish tem o mesmo ou maior rendimento por servidor do que as topologias Fat tree comparáveis a comprimento de caminho médio menor. Os resultados dependem do uso de roteamento K-shortest em vez do ECMP, já que foi constatado que o ECMP não oferece diversidade de caminhos suficiente para o Jellyfish. 

***

### Reprodução dos resultados

O capítulo 5 do artigo apresenta a avaliação de roteamento e controle de congestionamento. Assim como parte do trabalho foi solicitado a reprodução de parte do experimento, figura 9 e tabela 1. Para realização dos testes os autores utilizaram um simulador desenvolvido pelos autores do MPTCP. 

### Figura 9 

Apresenta os resultados dos testes realizados com Equal-cost multi-path routing (ECMP) com 8 e 64 vias e K-shortest paths (kSP). Os autores argumentam que o ECMP de 64 vias não tem o desempenho muito melhor que o ECMP de 8 vias quando comparados. Já o KPS utilizado para realizar os testes tem maior benefício para o Jellyfish, já que pode utilizar caminhos mais longos, para isso é utilizado um algoritmo sem loops, e é definido K = 8 caminhos. Os resultados podem ser observados na figura abaixo.  

![](https://github.com/carlosapepe/TP1/blob/master/Figura%209.png)

### Tabela 1 

Com os objetivos de demonstrar a eficiência da Jellyfish os autores realizaram um comparativo entre as topologias Fat tree e Jellyfish. Os resultados da utilização do controle de congestionamento utilizando TPC padrão com 1 e 8 fluxos por servidores e com o MPTCP usando o valor recomendado de 8 sub fluxos. Assim os resultados mostram a taxa de transferência média normalizada por servidor como uma porcentagem taxa de NIC dos servidores. 

![](https://github.com/carlosapepe/TP1/blob/master/Tabela1.png)

***
### Instalação e testes

Para a implementação foi realizada uma pesquisa buscando encontrar repositórios que pudessem conter o código, assim foram encontrados alguns no github:

* https://github.com/lechengfan/cs244-assignment2
* https://github.com/lechengfan/CC244-assignment2
* https://github.com/aghalayini/CS244_jellyfish
* https://github.com/pranav93y/mininet-topology-simulation/tree/master/lib

A partir de repositórios foi possível a realização dos testes que buscam reproduzir os experimentos realizados que reproduz a figura 9 e da tabela 1, vale ressaltar que o principal git aplicado foi https://github.com/aghalayini/CS244_jellyfish que foi o que melhor se aproximou dos resultados.
 
Para executar o experimento, seguir seguintes passos:
* Assegure-se de que o python2 e o pip2 estão instalados.
* Executar “pip2 install matplotlib”
* Executar “pip2 install networkx”
* Executar “git clone git://github.com/mininet/mininet”
* Executar “mininet/util/install.sh -a”
* Usando o comando “ls”, você constatará diversas pastas e arquivos.
* Executar “git clone https://github.com/carlosapepe/TP1.git”
* Executar “cd TP1/pox/ext/
* A partir desse momento, os trabalhos serão realizados a partir desta pasta.

A partir desse conjunto de ferramentas instaladas foi possível dar início aos testes, para gerar a figura 9 e Tabela 1. Para reprodução da Figura foi utilizado uma biblioteca Networkx.  Para criação de rotas são utilizados os protocolos ECMP e KPS que utilizam as funções all_shortest_paths e shortest_simple_paths. Depois de contar os links a ferramenta matplotlib.pyplot plota o gráfico. 

Para executar a figura 9 utilize os seguintes comandos: 


Abra o terminal e digite: 
```
cd TP1/pox/ext
```
```
sudo python ./grafico.py
```

O resultado obtido a partir do teste demonstra uma igualdade encontrada na realização, já que foi obtido um resultado muito próximo ao original. Isso comprova o êxito no experimento da figura 9 como pode ser observado na imagem abaixo.  

![](https://github.com/carlosapepe/TP1/blob/master/fig9.svg)

Para executar a tabela 1 utilize os seguintes comandos:

* Abra o terminal e digite:
```
cd TP1/pox/ext
```
```
sudo ./run.sh
```

Inicialmente para reprodução da tabela 1 foram utilizados os mesmos parâmetros escolhidos pelos autores, entretanto com a limitação de recursos computacionais encontrada foi necessário fazer uma adaptação para chegar em um resultado.  Assim, para possibilitar a realização dos testes foram definidos alguns padrões.

* Para obtenção dos resultados da tabela 1, foram realizadas 5 simulações para cada cenário e feita a média aritmética simples dos valores obtidos.

* Os testes foram realizados com 10 servidores, a escolha desse número se deu pela capacidade de  processamento da máquina que não suportou um numero maior de servidores.

Os resultados obtidos podem ser observados na tabela abaixo. Quando comparados aos resultados originais o TPC 1 fluxo com ECMP e 8-shortes apresentou resultados acima dos obtidos pelos autores, já o TCP 8 fluxos apresentou uma pequena variação dos resultados originais. Por fim, o MPTCP 8 subfluxos foi o que apresentou maior variação nos resultados obtidos. 


| Controle de Congestionamento  | Jellyfish (10 svrs) ECMP 8 | Jellyfish (10 svrs) 8-shortest paths |
|:------------------------------:|:--------------------------:|:------------------------------------:|
|          TCP 1 fluxos          |           91,23%           |                89,03%                |
|          TCP 8 fluxos          |           92,41%           |                84,03%                |
|        MPTCP 8 subflows        |           53,98%           |                47,74%                |

A diferença dos resultados já era esperando, já que os cenários de avaliação não foram diretamente os mesmos do artigo original em particular o numero de servidores, que foram reduzidos a 10 para cada teste. 
***

### Dificuldades e Análises 

Diversas informações do experimento não são bem especificadas pelos autores do artigo, a principal deles é a questão do simulador que é utilizado para fazer os testes. É afirmado por eles que utilizam um simulador desenvolvido pelos criadores do MPTCP, entretanto não é informado o nome entre outras características que facilitaria a reprodução. A utilização de ferramentas como iperf, mininet e controladora fez com que diversas configurações precisassem ser alteradas, o que casa divergência nos resultados obtidos. 

Para construir os cenários de avaliação é necessário ter um conhecimento prévio em sistemas Linux, já que fundamental para o experimento a compilação do kernel MPTCP. Bem como no emulador de redes mininet para construção de cenários que pode ser realizado juntamente com o Python. O Python hoje é umas das linguagens mais utilizadas para criação de scripts, com ele foi possível tratar os dados e construir os algoritmos de roteamento. 

A grande dificuldade encontrar foi a reprodução da topologia fat tree, já que não foi possível fazer a implementação para melhor avaliar os resultados.  Além disso, a limitação dos recursos computacionais foi um grande entrave para ter um melhor aproveitamento nos resultados. 
***
### Configurações do ambiente de se simulação 

**Configurações de hardware**:

* Desktop Dell Inspiron
* Processador Intel(R) Core(TM) i5-4460S CPU @ 2.90GHz
* 64 bits
* 8GB memória RAM

**Softwares utilizados**:

* 1 Virtual box: https://www.virtualbox.org/wiki/Downloads
* 2 Ubuntu server 16.04.5 LTS: https://www.ubuntu.com/download/alternative-downloads#alternate-ubuntu-server-installer
* 3 Simulador Mininet: http://mininet.org/download/
* 4 Pox: https://github.com/noxrepo/pox
* 5 Linguagem python : https://www.python.org/download/releases/2.7.2/
* 6 Iperf https://iperf.fr/iperf-download.php
* 7 MPTCP versão 4.14.70

Bibliotecas necessárias: 
* graphviz: software para visualização de grafos (Não obrigatório) 
* networkx: Pacote para criação, manipulação e estudo de estruturas dinâmicas. Utilizado para criação de grafos.
* netaddress: Possibilita criar, manipular e operar endereços de rede IP
