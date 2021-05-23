# Práctica 4

## Introducción
Para esta práctica, se busca una manera de implementar la física Newtoniana (en este caso, el plano inclinado) como una simulación en el motor de juegos Godot. La física Newtoniana, también llamada mecánica Newtoniana es la descripción de eventos mecánicos, es decir, aquellos que involucran fuerzas que actúen sobre la materia, usando las leyes de la gravitación y el movimiento, formuladas en el siglo XVII por el físico inglés Sir Isaac Newton

## Desarrollo
Se partió del diseño de la práctica, el objetivo era implementar una manera cíclica de probar el comportamiento de un plano inclinado con fricción, por lo que se pensó por un menú principal con sliders para ofrecerle al usuario una selección de valores que él quisiera poner, y una vez definidos los valores, pasar a la simulación ejecutada.

![](https://i.imgur.com/47iRvYK.png)

A estos sliders era necesarios ponerles un máximo, así que para esto se modificaron los parámetros de configuración de ellos para que tuvieran valores máximos realistas.

![](https://i.imgur.com/Bvb7dpl.png)

En cuanto a la simulación, se partió de 2 KinematicBody2D, uno para la plataforma y otro para la caja en cuestión. A estos objetos se les "descartó" la mayoría de propiedades automáticas en cuanto a velocidad, gravedad y otras características, debido a que interferirían con el objetivo principal de la práctica, pero se mantuvo su propiedad de colisión entre ellas.

El menú principal pasa los valores definidos en los sliders a un script global, y estos son capturados por los scripts asociados a la plataforma (ángulo) y a la caja (ángulo, masa, coeficiente de fricción). En el script de la caja se calcula la fuerza, seguido de la aceleración para poder alterar la velocidad de la caja en el plano inclinado.

![](https://i.imgur.com/JcS2d6b.png)

Para reiniciar la simulación, se incluyó un botón en la esquina superior derecha, el cual regresa al menú y permite cambiar los parámetros

![](https://i.imgur.com/mwOIXpR.png)

## Conclusiones

La mecánica de newton casi siempre está presente en los juegos de alguna forma u otra, desde juegos clásicos como Super Mario Bros 2 o Sonic, hasta títulos recientes, por lo que es bueno aprender su funcionamiento y practicar su implementación para las ideas que vayan surgiendo en cuanto a juegos, permite al usuario asimilar una interpretación física que puede ser realista, facilitando el pensamiento y haciendo divertido el estudio de la física.

[LINK PARA ACCEDER AL VÍDEO CON LA DEMOSTRACIÓN DEL PROGRAMA](https://www.youtube.com/watch?v=vKNvGIhZ9D8)