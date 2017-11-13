
## Declaración de variables

Existen solo 2 tipos de variables:

* `val`: Para declarar variables constantes. Es decir, una vez inicializada la variable, su valor no podrá ser alterado. 

Ejm:

`val curso = 'Android'`

`curso = 'IOS' // Error: La variable de tipo val no puede cambiar su valor. :)`

* `var`: Para declarar variables que pueden cambiar en el transcurso del programa ejecutado.

Ejm:

`val curso = 'Android'`

`curso = 'IOS' // La variable de tipo val cambió su valor. :(`

## Clases

Otro cosa revolucionaria y alucinante de Kotlin sobre cualquier lenguajes como Java o C++ es la declaración de las Clases.

Kotlin utiliza las famosas properties donde ya no es necesario declarar getter & Setter para los atributos.

Ejm:

`class Estudiante(nombre: String, curso : String, edad : Int)`