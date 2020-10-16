# Archivos de pruebas

Bueno ya que se supone funciona la mayoría del proyecto y soy una persona bastante despistada, como se puede notar con los intervalos en que publico este blog, es momento de generar los archivos de pruebas de el proyecto 2. 

Sabemos que fibonacci funciona de la siguiente manera:
     Fn = Fn-1 + Fn-2

Empezaria por instanciar los numeros iniciales de fibonacci
    int a;
    int b;
    a = 0;
    b = 1;

Atacaria el problema colocandolo en una funcion que revise si el valor -2 es mayor a cero y generando el resultado recursivo de x-1 + x-2

    int c;
    while (x-2 > 0) {
        c = a + b;
        a = b;
        b = c;
        x = x - 1;
        return c;
    }

ahora solo faltaría llamar a la función dentro del main con algún valor x mayor a 0

    int x;
    x = 10;
    fibonacci(x);

Referencias:
https://www.geeksforgeeks.org/c-program-for-fibonacci-numbers/