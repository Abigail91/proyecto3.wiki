### Descripción de las estructuras de datos desarrolladas


**Grafo**

Es un conjunto de objetos llamados vértices o nodos relacionados por aristas, las cuales se pueden referir relaciones binarias. Por lo general, un grafo se representa mediante puntos (nodos) unidos con líneas (aristas). *Por ejemplo, una red de computadoras puede representarse y estudiarse mediante un grafo, en el cual los vértices representan terminales y las aristas representan conexiones.
Prácticamente cualquier problema puede representarse mediante un grafo, y su estudio trasciende a las diversas áreas de las ciencias exactas y las ciencias sociales.

Algunas definiciones importantes:

Un grafo G es un par ordenado G=(V,E), donde:
V es un conjunto de  nodos, y E es un conjunto de aristas, que relacionan estos nodos.
Normalmente V suele ser finito. Muchos resultados importantes sobre grafos no son aplicables para grafos infinitos.
Se llama orden del grafo G a su número de vértices, |V|.
El grado de un vértice o nodo v en V es igual al número de arcos que lo tienen como extremo.
Un bucle es una arista que relaciona al mismo nodo; es decir, una arista donde el nodo inicial y el nodo final coinciden.
Dos o más aristas son paralelas si relacionan el mismo par de vértices.


**Grafo no dirigido**

Un grafo no dirigido es un grafo en el cual sus aristas son no dirigidas, es decir, no están orientadas en ningún sentido.
Un grafo no dirigido G es un conexo si todos los vértices se alcanzan mutuamente. Un grafo no dirigido G consta de un conjunto V de nodos y un conjunto E de lados, llamados ramas o aristas, tales que cada lado e ∈ E está asociado a un par no ordenado de vértices.
Si un lado e está asociado a un único par de vértices v y w se escribe e=(v, w) o también se escribe e=(w, v). Aquí, la notación (w,v) haría referencia a un lado del grafo.

**Grafo dirigido**

Un grafo dirigido o digrafo es un tipo de grafo en el cual las aristas tienen un sentido definido.
A veces un digrafo es denominado dígrafo simple para distinguirlo del caso general del multigrafo dirigido, donde los arcos constituyen un multiconjunto, en lugar de un conjunto. En este caso, puede haber más de un arco que una dos vértices en la misma dirección, distinguiéndose entre sí por su identidad, por su tipo (por ejemplo un tipo de arco representa relaciones de amistad mientras que el otro tipo representa mensajes enviados recientemente entre los nodos), o por un atributo como por ejemplo su importancia o peso.
Un grafo dirigido tal que para cualesquiera dos vértices u y v existe un camino dirigido de ida y de regreso se dice grafo fuertemente conexo.
*


