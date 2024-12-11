![IMG_6205](https://github.com/user-attachments/assets/26efadf7-5761-4ffb-9114-7b1e2704f918)
#### Proyecto: Ajolote modular
#### Grupo de trabajo 8
#### Integrantes: Ana Martínez, Nicolás García y Toni Marí

***

## Introducción

***

## Diseño

Nuestro diseño está basado en una serpiente róbotica que vimos en YouTube del canal Will Donaldson, sin embargo nuestro diseño trata de ser un ajolote. Con el objetivo de utilizar tanto el movimiento serpenteante como el movimiento de los cuadrúpedos, hemos elegido este animal, ya que dependiendo de sus necesidades puede usar tanto uno como el otro. 

![ajolote](https://github.com/user-attachments/assets/e32d0b2c-dd8e-4bd1-8a53-f8ae3bba5927)

Movimiento serpenteante:

![WhatsApp Video 2024-12-09 at 12 00 18](https://github.com/user-attachments/assets/3d9e7a8b-7405-4e2f-9b08-44e2c1f17e75)

Movimiento cuadrupedo:

![WhatsApp Video 2024-12-09 at 12 14 10](https://github.com/user-attachments/assets/d3dedce1-309e-46d7-8cae-603e5da69bcc)

### **>>>>>> CABEZA**
En cuanto al diseño de la cabeza del ajolote, hemos tratado de replicar de forma artística sus características por lo que no hemos seguidos unas medidas ya que no nos interesaba que fuese exacto o con matices precisos. En conclusión, el fin era meramente conseguir recrearlo lo mejor posible y después escalarlo a nuestras necesidades a la hora de imprimirlo.

Para realizar la parte principal de la cara realizamos una serie de operaciones de corte entre una esfera y cubos para obtener la siguiente forma:

![Screenshot from 2024-12-10 20-17-44](https://github.com/user-attachments/assets/f8c0d465-2e9e-4ae3-84cb-0e07c0ed21ca)

Una vez obtenida se realiza una operación de redondeado de bordes para obtener el resultado final que supone la pieza principal de la cabeza:

![Screenshot from 2024-12-10 20-14-54](https://github.com/user-attachments/assets/55465bb2-cd82-40f5-8207-ee5da433201d)

Para la boca del ajolote consideramos que la mejor opción sería utilizar un toro de revolución quedando de la siguiente forma:

![Screenshot from 2024-12-10 20-21-39](https://github.com/user-attachments/assets/7bd7d775-a6d1-4427-8b22-6fd0e0795141)

Después añadimos dos esferas para simular los ojos de la manera más sencilla:

![Screenshot from 2024-12-10 20-23-14](https://github.com/user-attachments/assets/3fbe8833-3c10-4345-b11a-059cc1acbebd)

Para el cuello realizamos el siguiente sketch a partir de la forma que resulta de los cortes realizados al inicio en la cara:

![Screenshot from 2024-12-10 19-54-09](https://github.com/user-attachments/assets/01c73bb6-f33f-4cd8-ba02-13b5e489205d)

Para obtener la forma realizamos una operación de extrusión y de redondeado de bordes obteniendo lo siguiente:

![Screenshot from 2024-12-10 20-33-15](https://github.com/user-attachments/assets/434004cf-f962-4ff5-abcb-711b6e3c045d)

Finalmente, realizamos los detalles finales generando un skeych para la cresta del ajolote:

![Screenshot from 2024-12-10 19-55-15](https://github.com/user-attachments/assets/769dfe2b-1070-4f28-8bcc-3e8d72fe188d)

A partir de este hacemos extrusión y redondemos, generamos copias y las colocalos de con diferentes posiciones y rotaciones simulando las de un ajolote:

![Screenshot from 2024-12-10 20-37-38](https://github.com/user-attachments/assets/51d3292c-2b63-4c9a-9895-d22e2e72d83b)

![Screencast from 2024-12-10 21-20-38](https://github.com/user-attachments/assets/9159d8b4-a74f-4346-9b3c-6da8b5202a94)



### **PATAS**

Para poder realizar el movimiento de caminar, hemos diseñado patas a partir de los siguientes sketch. El primero tiene un apoyo plano de 15mm y el segundo de 20mm, finalmente nos decantaríamos por el grande para asegurar el apoyo en el movimiento. Además, para tratar de hacer que su superficie de apoyo sea lo más continua durante el movimiento, hemos realizado un diseño curvo en la parte trasera de las patas:

![Screenshot from 2024-12-10 20-48-59](https://github.com/user-attachments/assets/f5bd5a1c-91bb-4bb2-8b78-0730916653d8)

![Screenshot from 2024-12-10 20-59-55](https://github.com/user-attachments/assets/c2cb26c4-010e-4562-99b2-2eafd593a52f)

Con extrusión y redondeo:

![Screenshot from 2024-12-10 20-57-02](https://github.com/user-attachments/assets/b08e59ca-22f8-41e2-a8c0-0adfe44749ae)

![Screenshot from 2024-12-10 21-00-23](https://github.com/user-attachments/assets/6a81f16e-e6a7-44c2-aa30-12bd64f735ce)

![Screencast from 2024-12-10 21-19-42](https://github.com/user-attachments/assets/dd13112f-ba84-4cf1-9b02-8473587c679d)


Las patas debido a un fallo de cálculo se deben escalar a un mayor tamaño ya que no hemos podido colocarlas en el lugar pensado inicialmente sino más arriba, esto hace que necesitemos un mayor tamaño.


Página de donde hemos sacado parte del diseño:
https://www.instructables.com/Bioinspired-Robotic-Snake/



***

## Desarrollo  

## Dificultades 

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

