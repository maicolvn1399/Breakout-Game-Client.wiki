### 1) 
Tuvimos varios problemas con github a la hora de hacer commits, ya que habían archivos del cmake que se incluían en el commit a pesar de tener un gitignore de eso. Además que teníamos que excluir los archivos del cmake manualmente debido a ese error. 
### 2) 
Muchas veces, a la hora de hacer commits, se cambiaban datos, que no se debían cambiar, en los archivos del cmake, por ejemplo: se intercambian los directorios de mi compañero por los míos y viceversa. Esto pasaba cuando uno de los dos hacía pull de los cambios, que hizo el otro y la única forma de darnos cuenta era cuando corríamos el proyecto y no compilaba debido a que los directorios se habían cambiado. 
### 3)
Hubo problemas a la hora de crear el bloque profundo debido a que este debía eliminar dos bloques arriba del que tocaba en caso de tener su nivel de profundidad en dos, pero al final solo se pudo eliminar un bloque dos filas arriba de este que toca.