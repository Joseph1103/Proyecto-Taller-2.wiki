Documentación de el segundo Proyecto de Taller de Programación 
Introducción

Como parte del desarrollo de un nuevo producto en una organización para la cual usted trabaja, se le encomendó a usted la creación de una aplicación prueba de concepto que permita comprobar las capacidades del producto. Mientras usted desarrolla dicha aplicación, la organización decide que sería conveniente realizar otra aplicación similar. Las pruebas a realizar tienen el propósito de evaluar el desempeño en escenarios en que la cantidad de elementos en pantalla es mayor, y no saben si esto puede tener un efecto significativo sobre el desempeño en comparación a otros computadores similares.
Para el momento en que los requisitos para esta nueva aplicación de prueba son definidos, usted ya ha terminado la primera aplicación. Se considera que su experiencia le permitiría completar la nueva aplicación más rápidamente que otro de los trabajadores disponibles, por lo cual se le asigna a usted esta tarea. Se le provee la siguiente especificación de requisitos a cumplir.

Secciones de Código Importantes 

Se realizará un pequeño resumen de las secciones de código importantes del trabajo 
Movimiento del Jugador
Comenzando con el movimiento del jugador fue creado con eventos en la interfaz grafica Tkinter, haciendo llamada de estos mas adelante con .bind así logran el movimiento del jugador principal.
```
       def left(event):
            x = -12
            y = 0
            self.canvas.move(self.nave, x, y)

        def right(event):
            x = 12
            y = 0
            self.canvas.move(self.nave, x, y)

        def up(event):
            x = 0
            y = -12
            self.canvas.move(self.nave, x, y)

        def down(event):
            x = 0
            y = 12
            self.canvas.move(self.nave, x, y)

        # LLamadas a los movimientos
        self.ventana.bind("<Left>", left)
        self.ventana.bind("<Right>", right)
        self.ventana.bind("<Up>", up)
        self.ventana.bind("<Down>", down)        
``` 

Movimiento de proyectiles:
Se produjo el movimiento de los proyectiles haciendo un bucle en el que siempre estuvieran en constante movimiento y que al chocha con los extremos estos rebotaran en posiciones aleatorias

QuickSort:

Resultados
A continuación se mostraran resultados con screenshots del proyecto. Estos se visualizaran desde google Drive 

Imagen de Pantalla de Inicio 
https://drive.google.com/file/d/1um56KdlWA2hGBNd_FhdLAWjNPulnaHxt/view?usp=sharing
En esta imagen se visualizan los 3 niveles junto al nombre del videojuego con el botón de créditos y el de salir del mismo.

Imagen de Creditos
https://drive.google.com/file/d/1y_rTEBsooFCxJxjTVLoFZJXDxkxGBwKm/view?usp=sharing
En esta imagen se visualiza los creditos con toda la informacion requerida 

Imagen ejemplo de Nivel
https://drive.google.com/file/d/1S2pAezsE1Z3naMWzvhkNFFeITffaWp_m/view?usp=sharing
En esta imagen se visualizan el ejemplo del primer nivel funcionando.


