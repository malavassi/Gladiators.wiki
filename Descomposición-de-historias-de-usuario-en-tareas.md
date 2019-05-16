# Interfaz
## 1
* Desarrollar imágenes y texturas para los gladiadores del juego.
* Construir estructuras de los obstáculos y la zona de intimidación.
* Conseguir modelos para los elementos secundarios del juego, como flechas, fuego y humo para los explosivos.
## 2
* Determinar aspectos de representación gráfica en condiciones comunes de una computadora, como tamaño de pantalla y demás características.
* Desarrollar elementos gráficos en un motor compatible con Linux.
* Crear un archivo ejecutable para computadora basado en el motor seleccionado.
## 3
* Interpretar una secuencia de eventos provenientes del servidor, donde se ejecutó la simulación antes.
* Generar elementos en cada iteración según lo haya hecho la ejecución en el servidor.
* Mostrar la secuencia de eventos recibida.
## 4
* Recibir los atributos del mejor gladiador de las dos poblaciones.
* Mostrar los dos gladiadores de cada simulación.
* Crear método para desplegar los valores de cada gladiador si el jugador lo demanda; como una lista.
## 5
* Recibir el tiempo calculado de la simulación realizada en el servidor.
* Crear un contador o temporizador que se ejecute en paralelo a los eventos de la simulación.
* Desplegar en la aplicación una representación del tiempo en la ejecución.
## 6
* Mantener un registro de avance generacional sobre la información de cada población por iteración.
* Parametrizar la información del registro de avance generacional.
* Generar un gráfico de algún tipo fácil de interpretar basado en los promedios calculados.
* Representar el gráfico al final del juego, cuando ambos gladiadores de las poblaciones hayan llegado a la salida.
## 7
* Recibir un flag o condición de finalización del server cuando ambos gladiadores lleguen a la salida.
* Detener generación de estructuras y demás elementos del juego.
* Desplegar los tiempos, gráficos y demás información final para la comparación absoluta.
# Gestión de gladiadores
## 8
* Crear la clase Población y definir sus proporciones.
* Crear la clase Gladiador.
* Construir 2 instancias de Población con un número predefinido de gladiadores.
## 9
* Crear la clase gladiador.
* Añadir en forma privada atributos característicos
* Añadir en forma publica los métodos getters y setters
## 10
* Añadir atributo resistencia al Gladiador
* Sumar condición física, inteligencia emocional y fuerza en tronco superior e inferior
* Asignar resultado de suma anterior a resistencia
## 11
* Crear funcion que genere zona de intimidación segun la cantidad ingresada de filas y columnas.
* Seleccionar a los mejores Gladiadores
* Introducirlos a la zona de intimidación
## 13
* Crear obstaculos
* Asignar zona de afectación a cada obstáculo
* Reducir resistencia al gladiador al ingresar a zona de intimidación.
## 14
* Crear función que genera posiciones aleatorias
* Utiliza dicha función para asignar posiciones a las torres iniciales.
* Conforme avanza una generación, reasigna con dicha función cada torre.
## 15
* Asignar punto de inicio para el ingreso del Gladiador
* Asignar punto de salida en la zona de intimidación
* Visualizar el movimiento del Gladiador dentro de la zona de intimidación.
## 17
* Crear clase gráfica de torres y flechas.
* Modelar visualmente los obstáculos como torres.
* Relacionar flechas con torres de tal manera que cada torre cuente con interminables flechas a su disposición.
## 18
* Crear tres tipos de torres.
* Crear tres tipos de flechas (sencilla, con fuego, explosiva).
* Relacionar torre con su respectiva flecha.
## 19
* Asignar daño ocasionado por fecha sencilla.
* Relacionar flecha sencilla con torre sencilla.
* Asignar el alcance (1 cuadro alrededor de torre).
## 21
* Asignar daño ocasionado por fecha de fuego.
* Relacionar flecha de fuego con torre de fuego.
* Asignar el alcance (2 cuadros alrededor de torre).
## 23
* Asignar daño ocasionado por fecha explosiva.
* Relacionar flecha explosiva con torre explosiva.
* Asignar el alcance (3 cuadros alrededor de torre).
## 25
* Genera posiciones aleatorias para las tres torres a colocar.
* Verifica que las posiciones no estén ocupadas.
* Colocar tres torres en una posición aleatoria.
## 26
* Verificar si jugador se encuentra en la zona de alcance de alguna torre.
* Dispara flecha
* Reduce resistencia al gladiador
## 27
* Verificar cantidad de torres
* Verificar acomodo de torres
* Correr algoritmos de busqueda de ruta con el fin de que haya ruta
* De no haber ruta, reacomodar torres de manera aleatoria.
## 28
* Identificar si ya han pasado 3 iteraciones
* Calcular ruta
* Mover las torres de manera sincronizada con el movimiento del gladiador
* Recalcular ruta y repetir procedimiento de manera iterativa.
# Algoritmo genético
## 29
* Por población, ejecutar una función que recorra todos los Gladiadores
* En este recorrido, verifica el Gladiador con mayor porcentaje de supervivencia
* Retorna gladiador de población con mayor porcentaje de supervivencia.
* Aplicar procedimiento anterior para cada población.
## 30
* Crear clase generacion
* Componer clase Población de generaciones
* generar nueva generación luego de efectuar reproduccion de gladiadores
## 31
* Crear funcion de fitness
* Crear atributos para mejorar
* Crear funcion que mejore atributos
## 32
* Crear matriz
* Crear algoritmo Pathfinding A*
* Implementar algoritmo Pathfinding A*
## 33
Yo como jugador quiero que el otro gladiador use el algoritmo de Backtracking para poder comparar resultados.
* Crear algoritmo Backtracking
* Implementar algoritmo Backtracking
* Comparar resultados entre Pathfinding A* y Backtracking