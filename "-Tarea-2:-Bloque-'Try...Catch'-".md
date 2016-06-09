#" Tarea 2: Bloque 'Try...Catch' "

*****

La estructura de control 'Try...Catch' se usa para capturar el flujo de datos cuando, por la intervención del usuario o de algún dispositivo externo, sucede un error. Por ejemplo, supongamos una aplicación de fórmulas matemáticas en la que el usuario debe ingresar valores numéricos, lo que normalmente sucede es que el sistema recibirá cadenas que deberán ser convertidas a un tipo útil para las operaciones; pero si el usuario ingresa algo distinto a un dígito o a un operador, el programa fallará. 

Ejemplo:

NOTA: Durante el siguiente ejemplo se uso un SO Linux.

    package TryCatch;
    import java.io.File;
    import java.io.FileWriter;
    /**
    *
    * @author jerry
    */
    public class DemoTC1
    {
    public static void main(String[] args)
    {
        File fl=new File("/var/log/tmp.log");
        try
        {
            FileWriter fr = new FileWriter(fl);
            fr.write("Nueva linea");
            fr.close();
        } catch (Exception e)
        {
            System.out.println(e.toString());
        }
    }
    }

En el código anterior, podemos observar como creamos un objeto de tipo 'FILE' que carga con la ruta de algún archivo del usuario root, para luego implementar un 'Try-Catch' y crear un nuevo objeto de tipo 'FileWriter' el cual nos permitirá escribir y actualizar algún archivo ya existente. Sin embargo, el archivo que usamos, al ser de root no podrá ser utilizado para escritura, razón por la cual el 'Catch' nos devolverá una excepción.

Dicha excepción, es la siguiente:

    init:
    Deleting: /media/jerry/JERRY2/Escuela/Java2/Lenguajes-GerardoRios-master/Lenguajes-GerardoRios-master/build/built-jar.properties
    deps-jar:
    Updating property file: /media/jerry/JERRY2/Escuela/Java2/Lenguajes-GerardoRios-master/Lenguajes-GerardoRios-master/build/built-jar.properties
    Compiling 1 source file to /media/jerry/JERRY2/Escuela/Java2/Lenguajes-GerardoRios-master/Lenguajes-GerardoRios-master/build/classes
    compile-single:
    run-single:
    java.io.FileNotFoundException: /var/log/tmp.log (Permiso denegado)
    BUILD SUCCESSFUL (total time: 1 second) 