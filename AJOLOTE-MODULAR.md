![IMG_6205](https://github.com/user-attachments/assets/26efadf7-5761-4ffb-9114-7b1e2704f918)
#### Proyecto: Ajolote modular
#### Grupo de trabajo 8
#### Integrantes: Ana Martínez, Nicolás García y Toni Marí

***

## Desarrollo  

### Dificultades 

### Servos no controlados en posición
Para el desarrollo de este proyecto, se había previsto el uso de servomotores capaces de ser controlados en posición, lo que permitiría establecer posiciones específicas y, con ello, facilitar el diseño del movimiento tipo serpiente. Sin embargo, debido a un error al revisar las especificaciones de los motores, asumimos que, a pesar de tratarse del modelo que permite girar 360 grados, estos también podían controlarse en posición, tal como habíamos observado en ejemplos de este modelo. No obstante, resultó que los motores adquiridos eran de 180 grados de rotación y, efectivamente, podían controlarse en posición.  
  
Esta discrepancia nos sorprendió, ya que, aunque el modelo de referencia del motor era el mismo, las especificaciones variaban. La diferencia radica en que el modelo de 360 grados no incluye el potenciómetro necesario para controlar la posición, a diferencia del modelo de 180 grados.  

Este contratiempo ha complicado la programación del movimiento, ya que ahora debemos ajustar el control basándonos en tiempos y la potencia comandada a los diferentes motores, en lugar de trabajar directamente con posiciones específicas.  

### Voltaje y Amperaje insuficiente(añadir amperaje que suministran ambas cosas )

En la idea inicial, la energía eléctrica sería suministrada por un portapilas incluido en el kit BQ Zum, del cual hemos aprovechado la placa base. Sin embargo, al comenzar a probar los servomotores, nos dimos cuenta de que la potencia proporcionada por esta fuente no era suficiente para que los servos funcionaran correctamente.

Al realizar mediciones, observamos que el voltaje entregado por el portapilas no era demasiado bajo, situándose entre 6 y 7 voltios. No obstante, tras investigar un poco, descubrimos que tanto la calidad de las pilas como el diseño del portapilas podían limitar el amperaje que este podía suministrar.

Durante las pruebas, notamos que los servos realizaban movimientos incoherentes. Este comportamiento se debía a que la placa base se reiniciaba debido a la caída de tensión en el circuito, provocada por la demanda de corriente de los servos. Este problema era especialmente evidente durante el arranque de los servos, ya que, al comenzar a moverse, requieren una alta cantidad de potencia que el portapilas y la placa no eran capaces de suministrar.  

Para solucionar este problema, decidimos utilizar una batería diseñada para drones, asegurándonos de que pudiera proporcionar la potencia necesaria para nuestros motores. Estas baterías están fabricadas para alimentar motores con una potencia significativamente mayor que la requerida por nuestros servomotores.

En este caso, la batería utilizada tiene un voltaje de 11.1 V y una capacidad de 2.8 Ah, lo que resulta suficiente para alimentar correctamente los servomotores y garantizar su funcionamiento adecuado.

### Agarre  
Una vez logrado un movimiento que consideramos correcto, necesitábamos que dicho movimiento del robot generara un desplazamiento. Sin embargo, debido a la baja fricción del material PLA con el que se imprimieron las piezas, el movimiento del robot solo lograba que este se contrajera y expandiera, sin conseguir desplazarse.

Para lograr el desplazamiento, era necesario que la fricción ejercida durante la contracción fuera lo suficientemente baja como para evitar que el robot retrocediera, mientras que, al expandirse, debía generarse una fricción suficiente para impulsarlo hacia adelante.

En primer lugar, analizamos el robot para determinar qué parte o partes debían tener fricción o adherencia con el suelo y cuáles debían enfocarse en proporcionar estabilidad.

Realizamos varias pruebas con materiales que podían aumentar el rozamiento con el suelo. Primero, recubrimos las piezas traseras con látex, como el utilizado en guantes quirúrgicos, pero el resultado no fue satisfactorio. Aunque se incrementó ligeramente el rozamiento, no fue suficiente para generar un desplazamiento aceptable. Posteriormente, repetimos la prueba aplicando el látex en la parte delantera y, finalmente, en ambas partes; sin embargo, seguimos sin obtener un resultado satisfactorio, ya que la fricción generada era similar tanto en los movimientos de contracción como en los de extensión, impidiendo el desplazamiento.

Descartamos la opción del látex y decidimos añadir pequeños fragmentos de silicona caliente en forma de gotas. De esta manera, buscamos crear una especie de pendiente que permitiera al robot deslizarse durante la contracción y, al extenderse, ejercer una fricción más fuerte en la dirección opuesta.

Al aplicar silicona en la parte trasera del robot, logramos que este finalmente se desplazara, aunque la idea de la pendiente no se materializó como teóricamente habíamos planteado. A pesar de ello, la solución resultó efectiva, permitiendo un cierto grado de movimiento.

### Movimiento con ruedas
Una de las primeras ideas que tuvimos para lograr el movimiento fue utilizar ruedas colocadas en la parte inferior de nuestro ajolote, con el objetivo de facilitar el desplazamiento de una manera más sencilla.

Debido al elevado costo de ruedas especialmente diseñadas para esta tarea, decidimos experimentar con rodamientos sobrantes de la estructura del robot. Para mejorar su agarre, les aplicamos una capa de silicona. Dado que solo disponíamos de cuatro rodamientos, los colocamos en pares: dos en la parte delantera y dos en la parte trasera.

Sin embargo, debido a la forma en que habíamos diseñado las ruedas y a su sistema de fijación, estas solo permitían movimiento en una única dirección. Esto, sumado al tipo de movimiento diseñado dados los problemas previamente mencionados, hizo que las ruedas fueran altamente ineficientes. Además, generaban una gran inestabilidad que provocaba que el robot cayera hacia un costado, dejándolo inutilizable.

***

## Montaje
![11 1V (2)](https://github.com/user-attachments/assets/35a8e4d6-4fe1-4d8a-b9b4-4eeea7ef9f02)

![image](https://github.com/user-attachments/assets/e5b70cfd-eff7-4760-92ce-9a0770b17546)

***

## Archivos

***

## Demostraciones


https://github.com/user-attachments/assets/cf4abdcc-efe9-4f98-830b-f58eb655c05e


https://github.com/user-attachments/assets/04e06432-a8fc-470f-adc7-83163c8cec54

