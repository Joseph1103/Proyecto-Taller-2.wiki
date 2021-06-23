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
Se produjo el movimiento de los proyectiles haciendo un bucle en el cual tomando en cuenta los limites de la pantalla y la posición en el eje "x" y "y", estos al chocar con los extremos estos rebotaran en posiciones aleatorias, dándoles "libertad de movimiento".
```
    def MovimientoProyectil(self, meteorito, nave):

        x = 5
        y = 5
        colisionando = False

        while (self.alive):

            coordsMeteorito = self.canvas.bbox(meteorito)

            if coordsMeteorito[0] <= 5:
                x = random.randint(1, 5)
                y = random.randint(-5, 5)

            if coordsMeteorito[2] >= 800:
                x = random.randint(-5, -1)
                y = random.randint(-5, 5)

            if coordsMeteorito[1] <= 5:
                y = random.randint(1, 5)
                x = random.randint(-5, 5)

            if coordsMeteorito[3] >= 600:
                y = random.randint(-5, -1)
                x = random.randint(-5, 5)

            self.canvas.move(meteorito, x, y)

            colisionando = self.Colision(meteorito, nave, colisionando)

            self.canvas.update()

            time.sleep(0.01)
```

QuickSort: el metodo de ordenamiento "quicksort" funciona de la siguiente manera, toma la lista y, esta se divide tomando un punto intermedio de tal forma que queden dos listas, una con los elementos menores y otra con los elementos mayores, posterior a eso, según lo desee el usuario acomodara esta, ya sea, en orden ascendente o descendente.
```
def quicksort(lista):

    if len(lista) == 1 or len(lista) == 0:
        return lista
    else:
        pivot = lista[0][1]
        i = 0
        for j in range(len(lista) - 1):
            if lista[j + 1][1] < pivot:
                lista[j + 1], lista[i + 1] = lista[i + 1], lista[j + 1]
                i += 1
        lista[0], lista[i] = lista[i], lista[0]
        first_part = quicksort(lista[:i])
        second_part = quicksort(lista[i + 1:])
        first_part.append(lista[i])
        return first_part + second_part
```

Resultados
A continuación se mostraran resultados con screenshots del proyecto. Estos se visualizaran desde Google Drive 

Imagen de Pantalla de Inicio 
https://drive.google.com/file/d/1um56KdlWA2hGBNd_FhdLAWjNPulnaHxt/view?usp=sharing
En esta imagen se visualizan los 3 niveles junto al nombre del videojuego con el botón de créditos y el de salir del mismo.

Imagen de Creditos
https://drive.google.com/file/d/1y_rTEBsooFCxJxjTVLoFZJXDxkxGBwKm/view?usp=sharing
En esta imagen se visualiza los creditos con toda la informacion requerida 

Imagen ejemplo de Nivel
https://drive.google.com/file/d/1S2pAezsE1Z3naMWzvhkNFFeITffaWp_m/view?usp=sharing
En esta imagen se visualizan el ejemplo del primer nivel funcionando.


