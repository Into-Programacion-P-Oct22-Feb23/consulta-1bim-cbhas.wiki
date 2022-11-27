Las sentencias condicionales son estructuras que permiten elegir entre la ejecución de una acción u otra. 
* Nos ayudan a controlar el flujo de nuestro programa, decidiendo si unas líneas de código se tienen que ejecutar en función de si se cumplen unas condiciones preestablecidas.


**Sentencia if**

En Python, la sentencia if se utiliza para ejecutar un bloque de código si, y solo si, se cumple una determinada condición. Por tanto, if es usado para la toma de decisiones.

La estructura básica de esta sentencia if es la siguiente:

     1. if condición:
     2.    bloque de código


**Sentencia if ... else**

Hay ocasiones en que la sentencia if básica no es suficiente y es necesario ejecutar un conjunto de instrucciones o sentencias cuando la condición se evalúa a False.

Para ello se emplea la estructura if ... else... Esta es estructura es como sigue:
     1. if condición:
     2.    bloque de código (cuando condición se evalúa a True)
     3. else:
     4.    bloque de código 2 (cuando condición se evalúa a False)


**Sentencia if ... elif ... else**

También es posible que te encuentres situaciones en que una decisión dependa de más de una condición.

En estos casos se usa una sentencia if compuesta, cuya estructura es como se indica a continuación:

     1. if cond1:
     2.    bloque cond1 (sentencias si se evalúa la cond1 a True)
     3. elif cond2:
     4.    bloque cond2 (sentencias si cond1 es False pero cond2 es True)
     5. ...
     6. else:
     7.    bloque else (sentencias si todas las condiciones se evalúan a False)


**Sentencias if anidadas**

Para terminar este tutorial, simplemente me gustaría añadir que en cualquiera de los bloques de sentencias anteriores se puede volver a incluir una sentencia if, o if ... else ... o if ... elif ... else ...

Por ejemplo, podemos simular el caso de la última sección de la siguiente manera:

     1. x = 28
     2. if x < 0:
     3.    print(f'{x} es menor que 0')
     4. else:
     5.    if x > 0:
     6.       print(f'{x} es mayor que 0')
     7. else:
     8.       print('x es 0')

    