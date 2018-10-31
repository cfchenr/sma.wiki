# SMA_Trabalho1

#### Cláudio Henrique

## Introdução
> O projeto foi desenvolvido recorrendo à linguagem de programação *java* respeitando o paradigma *orientado a objetos*.
Foi ainda utilizada como ferramenta adicional a linguagem *R*, dando suporto à criação dos grafos.


## Estruturas de Dados

1. ### Grafo (Graph.java)
> No ficheiro **Graph.java** podemos encontrar uma implementação abstrata para uma estrutura de grafos. 
Esta classe recebe um ficheiro do tipo *.txt* com uma matriz de adjacência e define os vértices bem como os seus vizinhos (antecessores ou predecessores) recorrendo à implementação de uma outra estrutura de dados abstrata implementada no ficheiro **Vertex.java**.

> Quando inicializada, esta implementação lê linha por linha da matrix de adjacência.
Em cada uma destas linhas cria um vértice representado por um inteiro correspondente ao índice linha em questão.
De seguida vê quais são os valores *1* ou *-1* presentes na linha observada e define como vizinhos do vértice criado os vértices correspondentes ao índice coluna onde estão presentes os valores de *1* ou *-1*.

> Os seus métodos acessíveis são:
* getVertexList(): retorna a lista dos vértices do grafo
* getVertexNumber(): retorna o número de vértices do grafo (grau)

2. ### Vértice (Vertex.java)
> A classe *Vertex.java*
