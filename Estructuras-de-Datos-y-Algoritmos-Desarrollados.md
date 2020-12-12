## Stack()

El stack es una estructura de datos que funciona como una pila. Es decir, los datos se agregan al inicio de la estructura. Consta de tres métodos principales:

### `push()`

Este método agrega un nodo al stack, siempre al inicio.

### `peek()`

El peek permite obtener el primer dato del stack.

### `pop()`

Este metodo obtiene el primer nodo y lo elimina del stack, disminuyendo su tamaño.

---

## Pathfinding
El algoritmo de pathfinding utilizado es el A* el cual es un algoritmo greedy con heuristica admisible, es decir, toma el mejor caso presente.

El A* consite en conseguir el camino entre dos puntos, analizando los vecinos de cada nodo y obteniendo aquel de menor coste. Esto lo hace con 3 valores. El gCost es el coste de movimiento entre un nodo a otro, como los movimientos de los bots son horizontales y verticales, este coste será de 10. El hCost es el valor del nodo hasta el objetivo. Por último, el fCost es el coste total para moverse a ese nodo, siendo este la suma de gCost y hCost.

Además, existe una lista abierta y una cerrada. La lista abierta contiene a todos lo nodos vecinos del camino a calcular y la lista cerrada son los nodos de menor coste seleccionado, es decir, el camino final.

---

## Algorítmo genético
Los algoritmos genéticos son métodos de optimización heurística que pueden utilizarse para encontrar el valor o los valores que consiguen maximizar o minimizar una función. Su funcionamiento está inspirado en la teoría evolutiva de selección natural propuesta por Darwin y Alfred Russel la cual dice que: los individuos de una población se reproducen generando nuevos descendientes, cuyas características, son combinación de las características de los progenitores (más ciertas mutaciones). De todos ellos, únicamente los mejores individuos sobreviven y pueden reproducirse de nuevo, transmitiendo así sus características a las siguientes generaciones.

El algoritmo de genético utilizado es una modificiacion la cual al ser ejecutada recorre la lista de enemigos y segun los stats logra establecer una calificación(fitness) y de esta manera realiza la seleccion de los mejores tres enemigos para luego poder cruzar las probabilidades de las acciones y de esta manera poder obtener enemigos que logren tomar mejores desiciones.

---

## Backtracking
Backtracking es una técnica de programación que consiste en hacer desiciones subsecuentes con restricciones específicas que tienen como fin un objetivo. Al enfrentarse a un escenario en la que cualquier desición no cumple con las restricciones dadas, se vuelve a un estado seguro anterior y se toma una desición distinta dentro de los parametros dados, esto se repite hasta lograr el objetivo.

El algoritmo Backtracking utilizado es una modificación del algoritmo de construcción de laberintos Depth First Backtracker. Nuestra version toma una matriz cuadrada impar sobre la cual se trabaja para representar cuartos rodiados de paredes en cada posición impar de los indices de la matriz, haciendo uso de objetos MapTile con un identificador numerico específico. Seguidamente, se sigue el flujo de depth first backtracker, con la diferencia de que se revisan como vecinos las posiciones que están a dos indices del indice actual. Este algoritmo hace uso de un Stack para poder hacer backtrack.