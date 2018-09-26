###  Projeto: Reprodução do Artigo Jellyfish: Networking Data Center Randomly 

Fonte: http://pbg.cs.illinois.edu/papers/jellyfish-nsdi12.pdf

Código: 

### O artigo 

O problema de expansão de data center de forma incremental para atender os requisitos de um data center apresenta diversos desafios que ao longo do tempo diversos trabalhos vem tentando resolver, já que a expansão desses data centers precisam atender requisitos como, largura de banda, aumento do numero de servidores que crescem frequentemente. O aumento de servidores se dá pela grande demanda de diversos novos serviços. Assim,  diversas soluções abordam o problema para redes de alta capacidade, entretanto poucas consideram a questão do  problema da expansão incremental de data centers de forma a preservar as propriedade estruturais ou seja sem a substituição de elementos da rede. A principal topologia empregada era a de Fat tree, que são altamente estrutura dificultando a expansão incremental de data center. Proposta como a Scafida e SWCD são similares a ideia do Jellyfish já que empregam a aleatoriedade, mas necessitam de correlação entre as aresta de ligação.   

### Jellyfish 

Apresenta uma abordagem que visa criar uma topologia não estruturada, aleatória, de alta capacidade, permitindo ainda uma fácil expansão incremental. Jellyfish adiciona links aleatoriamente entre os switches para formar um gráfico aleatório regular. Esse método permite que switches e hosts sejam adicionados individualmente para formar redes de tamanho arbitrário. Assim diferente dos trabalhos da literatura a maior contribuição do Jellyfish está na utilização de grafos aleatórios para permitir uma maior expansão e na quantificação dos ganhos de eficiência que os grafos trazem sobre as topologias utilizadas em data center. 

Assim os diversos experimentos foram rodados, sendo possível constatar que, além de permitir a expansão incremental, a Jellyfish é mais eficiente em termos de custos do que o Fat tree, permitindo a utilização de 25% mais servidores usando os mesmo equipamentos de comutação. Foi constatado também que topologias Jellufish tem o mesmo ou maior rendimento por servidor do que as topologias  Fat tree comparáveis a comprimento de caminho médio menor. O resultados depende do uso de roteamento K-shortest em vez do ECMP, já que foi constatado que o ECMP não oferece diversidade de caminhos suficiente para o Jellyfish. 

***

### Reprodução do resultados
O capítulo 5 do artigo apresenta a avaliação de roteamento e controle de congestionamento. Assim como parte do trabalho foi solicitado a reprodução de parte do experimento, figura 9 e tabela 1. Para realização dos testes os autores utilizaram um simulador desenvolvido pelos autores do MPTCP. 

### Figura 9 

Apresenta os resultados dos testes realizados com Equal-cost multi-path routing (ECMP) com 8 e 64 vias e K-shortest paths (kSP). Os autores argumentam que o ECMP de 64 vias não tem o desempenho muito melhor que o ECMP de 8 vias quando comparados. Já o KPS utilizado para realiza os teste tem maior beneficio para o Jellyfish, já que pode utilizar caminhos mais longos, para isso é utilizados um algorítimo sem loops, e é definido K = 8 caminhos. Os resultados podem ser observados na figura abaixo.  

![](https://github.com/carlosapepe/TP1/blob/master/Figura%209.png)

### Tabela 1 

Apresenta um comparativos entre as topologias Fat tree e Jellyfish. Os resultados da utilização do controle de congestionamento utilizando TPC padrão com 1 e 8 fluxo por servidores e também com o MPTCP usando o valor recomentando de 8 sub fluxos. Assim é possível verificar a média de taxa de transferência dos servidores.  






