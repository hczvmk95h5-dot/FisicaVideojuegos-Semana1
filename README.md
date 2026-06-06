Actividad Semana 1 – Configuración de la Escena y Cinemática Básica


Objetivo:
Instanciar un motor gráfico web utilizando Three.js y programar movimientos matemáticos básicos dentro de un espacio virtual, aplicando conceptos de posición, velocidad y aceleración.

Tecnologías utilizadas
HTML
JavaScript
Three.js
WebGL
GitHub Pages


Descripción de la escena:

Se creó una escena 3D compuesta por:

Un cubo rojo como objeto principal.
Un plano gris que representa el suelo.
Una cámara en perspectiva para visualizar el espacio virtual.
Implementación de cinemática

El movimiento del cubo se controla mediante las teclas WASD.

Se implementaron los siguientes conceptos:

Posición - La posición del cubo se actualiza continuamente dentro de la escena utilizando las coordenadas X y Z.

Velocidad - La velocidad determina cuánto se desplaza el objeto en cada actualización de la animación.

Aceleración - Al presionar una tecla se aplica una aceleración que modifica la velocidad del objeto, generando un movimiento progresivo.

Tipo de movimiento - Se implementó un modelo de Movimiento Rectilíneo Uniformemente Variado (MRUV), ya que la aceleración modifica la velocidad y esta modifica la posición del objeto.

Controles
W: Avanzar
S: Retroceder
A: Mover a la izquierda
D: Mover a la derecha


Resultados

La escena permite controlar un objeto 3D mediante el teclado, demostrando la aplicación práctica de conceptos básicos de física para videojuegos como posición, velocidad y aceleración.


Demo en GitHub Pages
https://hczvmk95h5-dot.github.io/FisicaVideojuegos-Semana1/
