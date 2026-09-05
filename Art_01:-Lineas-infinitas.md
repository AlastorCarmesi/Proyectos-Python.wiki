# Preview:
<img width="902" height="531" alt="Art_01" src="https://github.com/user-attachments/assets/c16bce38-3032-4253-8dd4-a012fb396a94" />

***

# Explicacion:
En el codigo que se encuentra en mi repositorio debemos iniciar claramente con las librerias necesarias. 
los cuales son:
* `import random` Libreria que permite generar numeros pseudo-aleatorios
* `import turtle` Libreria ya instalada en Python, genera graficos basicos

Despues procedemos a generar el codigo, para ello debemos configurar nuestra pantalla...
* `screen = turtle.Screen()` Le pedimos a Turtle la generacion de una ventana
* `screen.setup(900, 500)` Ajustamos nuestra pantalla a un tamaño determinado
* `screen.bgcolor("black")` Color de fondo de la ventana
* `screen.colormode(255)` Aqui le inidicamos que usaremos valores RGB para los colores

Ahora configuramos a Turtle
* `t = turtle.Turtle()` Configuramos nuestro lapiz
* `t.speed(0)` Configuramos la velocidad 0: para generarlo al instante mientras valores 1: lento a 10: siendo la velocidad mas rapida

Iniciamos el trazo, para ello debemos iniciarlo usando un ciclo for
* `for x in range(300):` este ciclo generara 299 lineas, recordar se cuenta desde 0
*  `r = random.randint(0, 255)
    g = random.randint(0, 255)
    b = random.randint(0, 255)` Aqui generaremos los colores de nuestros trazos, en vez de usar valores predeterminados usaremos la libreria random para generar los colores  

* `t.color(r, g, b)` aqui aplicaremos el color a las lineas
* `t.forward(x * 10)` Aqui turtle ira caminando progresivamente
* `t.right(91)` Aqui indicamos los grados de inclinacion de la figura, en caso de ponerlo en `90` seria un cuadrado

Finalmente dejamos una instruccion para mantener la ventana abierta...
* `turtle.done()` esta linea mantiene abierta la ventana, esto ayuda a impedir que el ciclo `for`lo cierre al cumplir su ciclo, asi puedes ver lo que hiciste, existe otra version `turtle.mainloop()`hace exactamente lo mismo

# Fin de la explicacion del codigo  