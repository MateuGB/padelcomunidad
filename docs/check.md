Calculos rem a px 
1 rem = 16 px
x vw = 1920 / x

16, 370,5328, 18

## A1
El tamaño minimo es de 16 px y el maximo de 18. Esto debido a que la conversion entre rem y px es de 1:16. El termino rem dentro de clamp() es imprescindible ya que con esto se calcula el tamaño maximo y minimo y solo se puede medir en rem que es el numero de pixeles de las letras que hayas determinado en tu hoja de estilos.

Esa linea de codigo lo que hace es darle estilo a la etiqueda body. Concretamente le cambia el color, el color se coge de la variable --color-acento (creada en el scss token(carpeta abstract) y puesta mediante el npm run en el root de css).
```
Aclaraciones docente: Podrías haberme indicado que la función var permite acceder al valor de una variable css, en este caso --color-acento. y que --color-acento es una varibale que sirve entre otras cosas para que si mañana cambia el color corporativo, solo se toca esta variable y esta línea sigue igual
```

## A2
Usaria tambien JavaScript para permitir hacer la web mas dinamica, tiene la ventaja e hacer la web mucho mas interactiva. Como desventaja la curva de aprendizaje es mucho mas alta que html + scss, y si tienes un problema tendrias que revisarlo en la terminal y tener que parchear posiblemente mucho codigo.

```
Aclaraciones docente: 
esto no lo entiendo: y si tienes un problema tendrias que revisarlo en la terminal y tener que parchear posiblemente mucho codigo ???
Podrías haber indicado algún framework front-end, algún lenguaje de progración back-end, alguna tecnología tipo figma...

```

## A3
Aparece el --color-acento en:
estilos.css
guia.html
_elementos.scss
_avisos.scss
_boton.scss
_contador.scss
_guia.scss
_turno.scss

```
Aclaraciones docente: @import está obsoleto y no se recomienda su uso
```

Es falso, el navegador interpresa css y el saas se compila y le pasa sus elementos al css.

## A4
Lo pondre en el header para que sea visible y que se pueda acceder desde que entras en la web de manera sencilla, por lo que estara en todas las paginas

El usuario volvera al menu principal clicando en en enlace de la parte del header que ponde "Padel Las Adelfas"

Flechas: index.html ---------------------> incidencias.html
           |         (mediante el header)           |
           |<---------------------------------------| 
                        (mediante el header tambien)

Si, debe ir en el menu principal, en la parte del header, porque es un apartado muy importante, ya que determina si ha habido algun problema con la pista que reservaste.
