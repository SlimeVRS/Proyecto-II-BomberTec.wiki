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
El algoritmo de pathfinding utilizado es el A* el cual es un algoritmo greedier, es decir, toma el mejor caso presente.

El A* consite en conseguir el camino entre dos puntos, analizando los vecinos de cada nodo y obteniendo aquel de menor coste. Esto lo hace con 3 valores. El gCost es el coste de movimiento entre un nodo a otro, como los movimientos de los bots son horizontales y verticales, este coste será de 10. El hCost es el valor del nodo hasta el objetivo. Por último, el fCost es el coste total para moverse a ese nodo, siendo este la suma de gCost y hCost.

Además, existe una lista abierta y una cerrada. La lista abierta contiene a todos lo nodos vecinos del camino a calcular y la lista cerrada son los nodos de menor coste seleccionado, es decir, el camino final.

---

## Algorítmo genético

---

## Backtracking