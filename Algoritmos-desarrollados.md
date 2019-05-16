# Algoritmo genético

Mediante la clase Población:

-Crea la nueva generacion
CROSSOVER
    En atributo LinkedList<Gladiator*> to_reproduce = reproducibles;  // Esta es la lista donde va a guardar a los menes que hay que reproducir
Elijo dos padres (esta asegurado que sera random porque la lista se aleatoriza cada vez que corre la funcion)
Revisa que ambos existan, si no existe uno o ambos, no reproduce, esto porque algunas veces puede que no hayan parejas
Genero dos numeros random que van a ser los atributos que el primer padre va a pasar al hijo 1
int attr_pasar1[] = {-1, -1, -1, -1}; // Inicializo en -1 para indicar que no se han asignado
int attr_pasar2[] = {-1, -1, -1, -1}; // Inicializo en -1 para indicar que no se han asignado
Setteo los atributos al bebe
nuevo1->setAtributesI(attr_pasar1); // Setteo los atributos iniciales
nuevo2->setAtributesI(attr_pasar2);

/ FIN CROSSOVER
POSTERIORMENTE MUTACION E INVERSIÓN

# A* Algorithm
Este algoritmo de búsqueda determina el mejor camino posible entre un punto y otro. La implementación básica se hace por medio de una "lista abierta" y una "lista cerrada". En la lista abierta mantiene las casillas contiguas por donde eventualmente podría seguir el camino, mientras que en la lista cerrada guarda el camino que genera. 
Mientras hayan elementos en la lista abierta, los evalua de la siguiente manera:
1. Determina cuál casilla tiene el menor peso según una función que determina el "f" de cada una, depende de si es un movimiento diagonal (más pesado) o no; así como un H que le añade peso según se aleja del goal. Al elemento que escoge, lo elimina de la lista abierta.
2. Genera los posibles sucesores (máximo 8) según la casilla en la que se encuentra (Norte, Sur, Este, Oeste y los intermedios entre sí).
3. Para cada sucesor:
  * Si es el goal: añada la casilla y termine la iteración.
  * Si hay otra casilla con la misma posición en la lista abierta y menor peso, omita esta casilla.
  * Si hay otra casilla con la misma posición en la lista cerrada y menor peso, omita la casilla; si no, añada este nodo a la lista abierta.
* Para la función F se utilizó 10 como el valor de peso para los movimientos horizontales y verticales, 14 para los diagonales.
* Para el cálculo de el heurístico H, se utilizó la fórmula de la distancia euclideana, que es la fórmula para calcular la distancia entre dos puntos en un plano.
* El peso de cada casilla es la suma de la función F y el heurístico H.
* La función principal que calcula el camino, retorna si hay algún camino posible al goal.

# Backtracking
* Se utiliza una lista para almacenar casillas visitadas y otra para armar la ruta, en cada paso se verifica cuales casillas vecinas estan disponibles y el algoritmo elige alguna de ellas para moverse, si en algun momento este se queda sin casillas disponibles entonces retrocede recursivamente hasta una casilla de la cual pueda partir.