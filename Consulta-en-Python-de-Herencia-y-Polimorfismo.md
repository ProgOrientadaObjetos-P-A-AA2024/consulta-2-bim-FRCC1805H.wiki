# Herencia en el lenguaje Phyton 
Es un principio de programación orientada a objetos que permite a un clase derivada (o clase hija) heredar atributos y métodos de una clase base(clase Padre). Esto facilita la reutilización de código y la creación de una jerarquía de clases que representa relaciones. L a herencia permite extender y personalizar el comportamiento de las clases base en las clases derivada , promoviendo la modularidad y la eficacia en el desarrollo de software. 
 
![image](https://github.com/user-attachments/assets/60bbe590-abb8-49c2-b981-7e3302af7cb3)

## ¿Y para que queremos la herencia?
Dado que las subclases heredan propiedades y métodos de la clase principal , es muy útil tener clases que sean similares pero que tengan ciertas propiedades . En este caso , en lugar de definir un conjunto de clases para cada animal , podemos tomar un elemento común y crear una clase de animal de la que heredan los demás elementos , siguiendo así la filosofía DRY.
Construir estas abstracciones y encontrar puntos en común para definir clases de las que heredan otras clases es la tarea mas difícil en el mundo de la programación.
El principio de DRY(No repetirse) se usa ampliamente en programación y no implica repetir el código mas de lo necesario.
Cuanto mas código se duplica , mas difícil es cambiarlo y mas fácil es crear inconstancias . Las clases y la herencia no duplica el código. 
## Extendiendo y modificado metodos
Definiremos una clase padre Animal que tendrá todas las propiedades y métodos comunes que puede tener un animal. En programación, la tarea de encontrar un lenguaje común es muy importante. Echemos un vistazo a las características:

Tenemos especies porque todos los animales pertenecen a una. Y envejece, porque todos los seres vivos nacen, crecen, se multiplican y mueren. Y método o función:

Tendremos métodos de habla, cada animal lo implementará de una manera. Los perros ladran, las abejas zumban, los caballos relinchan. Una forma de moverse. Algunos animales pueden caminar y otros pueden volar. Finalmente, se describe un enfoque general. Como señalamos, definimos una superclase que contiene un conjunto de propiedades comunes a todos los animales.

![image](https://github.com/user-attachments/assets/d427a23e-e461-4a14-b5d6-8d5b365ddb2f)

Así que ahora tenemos una clase animal genérica que resume las propiedades y funcionalidades que puede tener cada animal. Ahora creamos una clase Perro que hereda de Animal. Como primer ejemplo, crearemos una clase vacía y veremos cómo los valores predeterminados heredan métodos y propiedades.

![image](https://github.com/user-attachments/assets/5132dec8-4577-48fe-8115-ee70c251a4b8)

Con solo unas pocas líneas de código, hemos creado una nueva clase que contiene todo lo que tiene la clase principal, excepto la parte realmente divertida. Crearemos varios animales específicos y cubriremos algunos de los métodos definidos en la categoría Animales, como hablar o moverse, ya que cada animal se comporta de manera diferente. Incluso podemos crear nuevos métodos que complementen los métodos ya heredados, como es el caso de Abeja con picar().

![image](https://github.com/user-attachments/assets/02aa13c9-213d-4eca-80dd-dd11fe4fc3d5)

Entonces, las formas en que ahora podemos crear y usar estos objetos animales se pueden dividir en tres formas:

Heredado directamente de la clase principal: describeme()
Heredado de la clase principal, pero modificado: hablar() y mover()
Creado en la subcategoría pero no existe en la categoría principal: picar()

![image](https://github.com/user-attachments/assets/b3e438b4-2841-47cd-b66f-1f2920815f7b)

## Uso de Super()
En resumen, la función super() nos permite acceder a los métodos de una clase padre desde una de sus subclases. Volvamos al ejemplo de los animales y los perros.

![image](https://github.com/user-attachments/assets/ed6afc31-0e0c-471e-b9a9-8f697f185085)

Quizás queramos que nuestro perro tenga un parámetro extra en el constructor, al igual que el dueño. Para ello tenemos dos opciones:

Podemos crear un nuevo __init__ para guardar todas las variables una por una. O podríamos usar super() para llamar a __init__ en una clase principal que ya acepta especies y edades, y luego asignar manualmente las nuevas variables.

![image](https://github.com/user-attachments/assets/bf470bc6-cb94-43ac-a306-7b3e7844aa3b)

# Polimorfismo en el lenguaje Phyton 
Desde la perspectiva de Python, el concepto de polimorfismo es difícil de explicar sin hablar de tipificación pato, por lo que te recomendamos leerlo.
Debido a que el lenguaje se escribe dinámicamente y se escribe pato, los objetos de Python no necesitan compartir una interfaz, es suficiente que tengan los métodos que desea llamar. 

![image](https://github.com/user-attachments/assets/d4517504-c9aa-4d2d-86d5-d3d1cab277c1)

Por otro lado tenemos otras dos clases, perro y gato, que heredan de la clase anterior. Además, implementan el método hablar() de forma diferente.

![image](https://github.com/user-attachments/assets/52ffa0b5-9245-4ac2-8bdc-fcee06d6dc64)

A continuación, creamos objetos de cada categoría y llamamos al método hablar(). Vemos que cada animal se comporta de manera diferente usando hablar().

![image](https://github.com/user-attachments/assets/896765eb-e5a2-4607-b6c5-c20796b0497b)

En los ejemplos anteriores, las variables animales "han tomado la forma de perros y gatos". Sin embargo, tenga en cuenta que la tipificación dinámica de este ejemplo funcionaría igual de bien sin herencia entre perro y gato.

### Bibliografías 
 https://ellibrodepython.com/herencia-en-python

 https://ellibrodepython.com/polimorfismo-en-programacion#polimorfismo-en-python