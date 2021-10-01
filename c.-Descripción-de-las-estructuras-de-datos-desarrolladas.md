Se utiliza la lista enlazada simple con el propósito de 

## a. Lista enlazada simple
Esta estructura de datos permite agregar un set de objetos importantes en el programa. Se implementan los métodos: `insertar(DATO)` para insertar objetos nuevos en la lista; `estaVacia()` para revisar si la lista está vacía; `eliminar(DATO)` para eliminar objetos de la lista; `obtenerPos(int)` para obtener un dato de la lista en la posición que se le indica.

## b. Nodo
Esta clase está contenida dentro de la clase de la lista enlazada simple. Los métodos del Nodo son usadas en la clase de la lista enlazada simple: `delete(void *p)` para liberar la memoria del puntero; `modify(DATO _data)` para modificar el dato ingresado; `consult()` para obtener un dato específico de la lista.

## c. Uso de la lista enlazada en el proyecto
En el proyecto se hace uso de una lista enlazada para mapear la clasificación de los bloques, en los requerimientos del proyecto se menciona que los bloques se deben clasificar en bloques comunes, dobles, terceros, profundos, sorpresa e internos, para realizar esta clasificación se almacenan estos valores en datos de tipo `string` y se seleccionan de forma aleatoria en otra lista para que sean mapeados, esta clasificación y este mapeo de bloques permite que los bloques se puedan distinguir en colores y clasificación, así cada vez que la bola golpeé un bloque este se va a comportar de cierta manera según los requerimientos del proyecto. 

Se muestra el uso de la lista enlazada

![](https://github.com/maicolvn1399/Breakout-Game-Client/blob/main/list.png)


De esta forma se ingresan las clasificaciones de los bloques, despúes estos valores se seleccionan aleatoriamente en una lista distinta y de esta forma se mapean a los valores que representan los bloques que se ven en pantalla 


![](https://github.com/maicolvn1399/Breakout-Game-Client/blob/main/list1.png)

