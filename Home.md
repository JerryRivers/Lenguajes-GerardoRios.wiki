#"Tarea 1: Constructores"

***

## ¿Qué es un constructor?

Un constructor es un método especial de una clase que se llama automáticamente siempre que se declara un objeto de esa clase.
Su función es inicializar el objeto y sirve para asegurarnos que los objetos siempre contengan valores válidos.

Cuando se crea un objeto en Java se realizan las siguientes operaciones de forma automática:

1. Se asigna memoria para el objeto.
1. Se inicializan los atributos de ese objeto con los valores predeterminados por el sistema.
1. Se llama al constructor de la clase que puede ser uno entre varios.

El constructor de una clase tiene las siguientes características:

1. Tiene el mismo nombre que la clase a la que pertenece.
1. En una clase puede haber varios constructores con el mismo nombre y distinto número de argumentos (se puede sobrecargar).
1. No se hereda.
1. No puede devolver ningún valor (incluyendo void).
1. Debe declararse público (salvo casos excepcionales) para que pueda ser invocado desde cualquier parte donde se desee crear un objeto de su clase.

Ejemplo:

` public class Taxi { //El nombre de la clase`

`private String ciudad; //Ciudad de cada objeto taxi`

`private String matricula; //Matrícula de cada objeto taxi`

`private String distrito; //Distrito asignado a cada objeto taxi`

`private int tipoMotor; //Tipo de motor asignado a cada objeto taxi. 0 = desconocido, 1 = gasolina, 2 = diesel`


**`//Constructor: cuando se cree un objeto taxi se ejecutará el código que incluyamos en el constructor`**

**`public Taxi (String valorMatricula, String valorDistrito, int valorTipoMotor)`**

**`{`**

**`ciudad = "México D.F.";`**

**`matricula = valorMatricula;`**

**`distrito = valorDistrito;`**

**`tipoMotor = valorTipoMotor;`**

**`} //Cierre del constructor`**


`//Método para obtener la matrícula del objeto taxi`

`public String getMatricula () { return matricula; } //Cierre del método`

`//Método para obtener el distrito del objeto taxi`

`public String getDistrito () { return distrito; } //Cierre del método  `

`//Método para obtener el tipo de motor del objeto taxi`

`public int getTipoMotor () { return tipoMotor; } //Cierre del método`

`} //Cierre de la clase`

## ¿Qué es la sobrecarga de constructores y para qué nos sirve ?

En java, una clase puede contener dos métodos con el mismo nombre si:

1. Tienen diferente número de argumentos
1. Si el tipo de los argumentos es distinto, aunque tenga el mismo número de ellos.

Ejemplo:

`1  public void unMetodo(int numeroEntero) {`

`2  //Codigo del metodo`

`3  }`

`4  public void unMetodo(float numeroReal) {`

`5  //Codigo del metodo`

`6  }`

Ambos métodos tienen el mismo nombre y el mismo número de argumentos, en cambio el argumento que reciben es de distinto tipo, de modo que cuando se llame al método **"unMetodo(15)"**, se ejecutará el primero, y cuando se llame de esta manera **"unMetodo(15.5f)"**, se ejecutará el segundo.
	
Lo mismo ocurre con los constructores, estos pueden sobrecargarse siguiendo las mismas reglas que los métodos.

> Una nota importante es que el tipo de retorno NO sirve para distinguir métodos. Si dos métodos tienen el mismo número de argumentos, y sus tipos son iguales, no podremos sobrecargar dichos métodos utilizando diferentes tipos de retorno en cada uno.
    


    


