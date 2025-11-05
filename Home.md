# DOCUMENTACIÓN DEL JUEGO COLORETTO (C++)
## Autores: Diego Betancur y Sebastián Diez Cardona
## Fecha: Noviembre de 2025

## Descripción general del proyecto
El presente documento describe el funcionamiento y estructura del código en C++ que
implementa una versión simplificada del juego de cartas **Coloretto**. El objetivo del
programa es simular la dinámica del juego mediante clases que representan las cartas,
jugadores, filas y el mazo. Se utilizan estructuras dinámicas, punteros, vectores y manejo de
memoria controlado mediante destructores para garantizar un uso correcto de los recursos.

1. Clase Carta
Representa una carta del juego con un color asociado. Contiene un atributo "color" y un
método "mostrar()" para visualizar el color por consola. El constructor recibe el identificador
del color y el destructor no libera recursos dinámicos, ya que no posee memoria reservada
directamente.
Atributos principales:
* int color: almacena el identificador del color (1 a 7).
Métodos importantes:
* getColor(): devuelve el identificador del color.
* mostrar(): imprime el color en texto.
2. Clase Fila
Simula una fila de cartas donde los jugadores pueden colocar o tomar cartas. Utiliza un array
dinámico de punteros a `Carta` con capacidad máxima de tres elementos. Incluye manejo de
memoria dinámica en su constructor y destructor (`new[]` y `delete[]`).
Atributos:
- `Carta** cartas`: puntero doble que almacena direcciones de cartas.
- `int capacidad`: cantidad máxima de cartas (3).
- `int numeroCartas`: cantidad actual de cartas en la fila.
Métodos relevantes:
- `agregarCarta(Carta* c)`: añade una carta si hay espacio disponible.
- `tomarFila()`: devuelve las cartas y deja la fila vacía.
3. Clase Mazo
Administra todas las cartas del juego. Utiliza un `std::vector` de punteros a `Carta`. Es
responsable de crear las cartas (`inicializar`), mezclarlas (`barajar`) y repartirlas (`robar`). Su
destructor elimina todas las cartas restantes con `delete`.
4. Clase Jugador
Representa a un jugador y su conjunto de cartas tomadas. Usa un arreglo dinámico de
enteros para contabilizar las cartas por color. Implementa la lógica de puntuación y control de
turnos (si ya tomó una fila).
Manejo de memoria:
En el constructor, se reserva memoria para un array de 8 posiciones (`new int[8]`), y en el
destructor se libera con `delete[]`. Esto demuestra el uso correcto de memoria dinámica para
cada jugador.
5. Clase Juego
Controla el flujo general del programa. Gestiona el mazo, las filas y los jugadores mediante
punteros. Cada elemento (`Mazo`, `Fila`, `Jugador`) se crea dinámicamente y se libera en el
destructor del `Juego`, asegurando la liberación total de recursos al finalizar la partida.
El método `jugar()` define el ciclo principal de ejecución, permitiendo que los jugadores
alternen turnos para colocar o tomar filas de cartas.
Gestión de memoria dinámica
El código demuestra un uso adecuado de la memoria dinámica mediante las siguientes
operaciones clave:
- `new[]` y `delete[]` en las clases `Fila` y `Jugador` para la creación y destrucción de arrays. -
`new` y `delete` en la clase `Juego` para instanciar y liberar objetos (`Mazo`, `Fila`,
`Jugador`). - Uso de `std::vector` para manejar contenedores dinámicos seguros y simplificar
el manejo de listas de punteros. - Asignación y liberación centralizada en los destructores
garantiza que no existan fugas de memoria (memory leaks).
Conclusión
El programa Coloretto en C++ es una implementación estructurada y modular que integra
conceptos de programación orientada a objetos, manejo de memoria dinámica y estructuras
de datos de la STL. La organización en clases permite una comprensión clara del flujo del
juego y garantiza una correcta liberación de recursos.