## Presupuesto 


| Pieza                              | Unidades | Precio/unidad | Total  |
|------------------------------------|----------|---------------|--------|
| Servo Mg996r                       | 10       | 3,35€         | 33,52€ |
| Rodamientos de Bolas 608zz         | 20       | 0,40€         | 8€     |
| Filamento PLA+ 1.75 1KG Blanco     | 1        | 16€           | 16€    |
| Tornillos philips con tuerca M3    | 28       | 0,06€         | 1,58€  |
| Placa bq zum core                  | 1        | 60€           | 60€    |
| Batería floureon 3s 11.1 v 2800mAh | 1        | 20€           | 20€    |
| **TOTAL**                          |          |               | 139,10€|


## Montaje



### Módulos

#### _**Eslabones**_  
Los eslabones que conforman el cuerpo de nuestro ajolote están impresos en 3D utilizando el PLA mencionado anteriormente. En nuestro caso, tuvimos que limar el enganche con forma de hélice/pala de la pieza, ya que las hélices del motor no encajaban correctamente.

Para poder añadir el motor, es necesario intercambiar la tapa inferior del motor por la que hemos adjuntado en nuestro repositorio, la cual también deberá imprimirse en 3D. Esta nueva pieza incorpora un enganche tubular que permite insertar el rodamiento necesario para que la pieza gire de manera correcta y controlada.  

**_Material_**:  
| Componente       | Cantidad |
|------------------|----------|
| Módulos          | 6        |
| Motores          | 5        |
| Tornillos M3     | 20       |
| Tuercas M3       | 20       |
| Rodamientos      | 5        |
| Tapas motor      | 5        |

Pasos:   
1. Cambiar la tapa inferior del motor.  
2. Introducir y asegurar el motor en la parte trasera de las piezas modulares utilizando tornillos de métrica 3.  
3. Acoplar la siguiente pieza modular: insertar el enganche del rodamiento en el taladro circular de la bifurcación y el engranaje del motor en la ranura superior. Insertar el rodamiento en el enganche que acabamos de añadir.  
4. Insertar el rodamiento en el enganche que atraviesa el taladro mencionado anteriormente.   Finalmente, atornillar dicha hélice al motor utilizando los tornillos incluidos con el motor.
5.  Finalmente, atornillar la hélice al motor utilizando los tornillos incluidos con el mismo.
  
![1 (1)](https://github.com/user-attachments/assets/3203325c-e4f4-475f-9183-1262ed35e895)



#### _**Patas**_  
El montaje de las patas involucrará un soporte que también deberá imprimirse en 3D, dos motores y dos patas por cada soporte.

**_Material_**:  
| Componente       | Cantidad |
|------------------|----------|
| Soportes patas   | 2        |
| Motores          | 4        |
| Tornillos M3     | 20       |
| Tuercas M3       | 18       |
| Patas            | 4        |

**_Pasos:_**  
1. Introducir los dos motores en el soporte y asegurarlos con tornillos de métrica 3.
2. Taladrar un agujero de métrica 3 en las patas a la altura deseada (también está disponible una pieza con el taladro ya realizado).
3. Fijar el tornillo de métrica 3 a la pata: introducirlo por completo y aplicar pegamento instantáneo de cianocrilto en los orificios de la pata y el motor para asegurar el tornillo, de manera que se transmita el movimiento del tornillo a la pata y al motor evitando que se afloje.
4. Fijar la pata introduciendo el tornillo de métrica 3 en el orificio de sujeción de las piezas del motor.
5. Repetir el procedimiento con la otra pata.
6. Fijar este conjunto de piezas al ajolote utilizando velcro o cualquier sistema de sujeción suficientemente resistente. **Se recomienda asegurar que las patas estén colocadas a una distancia simétrica con respecto a la longitud del ajolote para garantizar un buen equilibrio.**
7. Sujetar el soporte de la placa y el soporte de las patas al cuerpo del ajolote. En nuestro caso hemos empleado velcros.

![WhatsApp Image 2024-12-15 at 19 39 26](https://github.com/user-attachments/assets/4c3c061e-b6c7-453f-87fe-32c2dc14f3e7)

![WhatsApp Image 2024-12-16 at 19 35 07](https://github.com/user-attachments/assets/dfd1f712-68ec-45bf-9d40-9655a755700c)

![WhatsApp Image 2024-12-16 at 19 36 13](https://github.com/user-attachments/assets/efba0f68-e359-4b24-9342-220c685a173e)


#### _**Cabeza**_
El montaje de la cabeza es sencillo: solo se debe imprimir la pieza y asegurarla con silicona caliente o un pegamento similar en la parte trasera de la primera pieza del cuerpo de nuestro ajolote.

#### _**Placa**_  
Se ha diseñado un soporte bastante generalista para placas tipo Arduino, que consta de una base y tres salientes cilíndricos que sujetan la placa a través de los taladros que suelen tener. Este soporte también se sujetará a la parte superior del ajolote de manera que no pueda resultar dañado durante el movimiento del mismo. 


### _**Circuito**_  

Mostramos la configuración en la placa bq Zum Core. Como se observa, los cinco motores encargados del movimiento de oruga están conectados en la parte izquierda, utilizando los pines 6, 7, 8, 9 y 10, mientras que los cuatro motores correspondientes al movimiento de las patas están conectados a los pines 1, 2, 3 y 4. Esta configuración es orientativa y los pines descritos pueden modificarse según las necesidades del proyecto.

Por otra parte, dada la necesidad de alimentación de los motores, utilizaremos dos baterías. Una de las baterías alimentará exclusivamente la placa, siendo esta un portapilas de 8 pilas AAA. Además, se proporcionará corriente con la batería de litio mencionada en las especificaciones, conectando el terminal positivo a la entrada VIN y el terminal negativo a uno de los pines GND adyacentes.  

![11 1V (2)](https://github.com/user-attachments/assets/35a8e4d6-4fe1-4d8a-b9b4-4eeea7ef9f02)  

Para nuestro desarrollo, la placa utilizada ha sido la anteriormente descrita, pero también podemos usar placas como la Arduino Uno. En este caso, debemos tener en cuenta que la potencia de la batería de litio deberá suministrarse a través de una protoboard, de manera que conectemos cada motor a la corriente de la batería. En este escenario, solo conectamos directamente a la placa los pines correspondientes a la transmisión de datos, por los cuales realizaremos el control de los motores.
**(CONFIGURACIÓN NO PROBADA, ASEGURARSE DE ESTUDIAR ESTA IMPLEMENTACIÓN ANTES DE PONERLA A PRUEBA)**   
**¡¡¡¡¡¡¡(SI SE UTILIZA UNA FUENTE DE ALIMENTACION DE MAS DE 5 VOLTIOS SE DEBE UTILIZAR UN REGULADOR STEP-DOWN PARA REDUCIR EL VOLTAJE ANTES DE CONECTARLO A LOS MOTORES)!!!!!!!!**

![image](https://github.com/user-attachments/assets/d0446873-70b1-40b3-bc48-f9b022d06163)

Cabe recalcar que sin un controlador de voltaje no se puede llevar a cabo este circuito.




## Dificultades 

### _Servos no controlados en posición_
Para el desarrollo de este proyecto, se había previsto el uso de servomotores capaces de ser controlados en posición, lo que permitiría establecer posiciones específicas y, con ello, facilitar el diseño del movimiento tipo serpiente. Sin embargo, debido a un error al revisar las especificaciones de los motores, asumimos que, a pesar de tratarse del modelo que permite girar 360 grados, estos también podían controlarse en posición, tal como habíamos observado en ejemplos de este modelo. No obstante, resultó que los motores adquiridos eran de 180 grados de rotación y, efectivamente, podían controlarse en posición.  
  
Esta discrepancia nos sorprendió, ya que, aunque el modelo de referencia del motor era el mismo, las especificaciones variaban. La diferencia radica en que el modelo de 360 grados no incluye el potenciómetro necesario para controlar la posición, a diferencia del modelo de 180 grados.  

Este contratiempo ha complicado la programación del movimiento, ya que ahora debemos ajustar el control basándonos en tiempos y la potencia comandada a los diferentes motores, en lugar de trabajar directamente con posiciones específicas.  

### _Voltaje y Amperaje insuficiente_

En la idea inicial, la energía eléctrica sería suministrada por un portapilas incluido en el kit BQ Zum, del cual hemos aprovechado la placa base. Sin embargo, al comenzar a probar los servomotores, nos dimos cuenta de que la potencia proporcionada por esta fuente no era suficiente para que los servos funcionaran correctamente.

Al realizar mediciones, observamos que el voltaje entregado por el portapilas no era demasiado bajo, situándose entre 6 y 7 voltios. No obstante, tras investigar un poco, descubrimos que tanto la calidad de las pilas como el diseño del portapilas podían limitar el amperaje que este podía suministrar.

Durante las pruebas, notamos que los servos realizaban movimientos incoherentes. Este comportamiento se debía a que la placa base se reiniciaba debido a la caída de tensión en el circuito, provocada por la demanda de corriente de los servos. Este problema era especialmente evidente durante el arranque de los servos, ya que, al comenzar a moverse, requieren una alta cantidad de potencia que el portapilas y la placa no eran capaces de suministrar.  

Para solucionar este problema, decidimos utilizar una batería diseñada para drones, asegurándonos de que pudiera proporcionar la potencia necesaria para nuestros motores. Estas baterías están fabricadas para alimentar motores con una potencia significativamente mayor que la requerida por nuestros servomotores.

En este caso, la batería utilizada tiene un voltaje de 11.1 V y una capacidad de 2.8 Ah, lo que resulta suficiente para alimentar correctamente los servomotores y garantizar su funcionamiento adecuado.

### _Agarre_
Una vez logrado un movimiento que consideramos correcto, necesitábamos que dicho movimiento del robot generara un desplazamiento. Sin embargo, debido a la baja fricción del material PLA con el que se imprimieron las piezas, el movimiento del robot solo lograba que este se contrajera y expandiera, sin conseguir desplazarse.

Para lograr el desplazamiento, era necesario que la fricción ejercida durante la contracción fuera lo suficientemente baja como para evitar que el robot retrocediera, mientras que, al expandirse, debía generarse una fricción suficiente para impulsarlo hacia adelante.

En primer lugar, analizamos el robot para determinar qué parte o partes debían tener fricción o adherencia con el suelo y cuáles debían enfocarse en proporcionar estabilidad.

Realizamos varias pruebas con materiales que podían aumentar el rozamiento con el suelo. Primero, recubrimos las piezas traseras con látex, como el utilizado en guantes quirúrgicos, pero el resultado no fue satisfactorio. Aunque se incrementó ligeramente el rozamiento, no fue suficiente para generar un desplazamiento aceptable. Posteriormente, repetimos la prueba aplicando el látex en la parte delantera y, finalmente, en ambas partes; sin embargo, seguimos sin obtener un resultado satisfactorio, ya que la fricción generada era similar tanto en los movimientos de contracción como en los de extensión, impidiendo el desplazamiento.

Descartamos la opción del látex y decidimos añadir pequeños fragmentos de silicona caliente en forma de gotas. De esta manera, buscamos crear una especie de pendiente que permitiera al robot deslizarse durante la contracción y, al extenderse, ejercer una fricción más fuerte en la dirección opuesta.

Al aplicar silicona en la parte trasera del robot, logramos que este finalmente se desplazara, aunque la idea de la pendiente no se materializó como teóricamente habíamos planteado. A pesar de ello, la solución resultó efectiva, permitiendo un cierto grado de movimiento.

### _Movimiento con ruedas_
Una de las primeras ideas que tuvimos para lograr el movimiento fue utilizar ruedas colocadas en la parte inferior de nuestro ajolote, con el objetivo de facilitar el desplazamiento de una manera más sencilla.

Debido al elevado costo de ruedas especialmente diseñadas para esta tarea, decidimos experimentar con rodamientos sobrantes de la estructura del robot. Para mejorar su agarre, les aplicamos una capa de silicona. Dado que solo disponíamos de cuatro rodamientos, los colocamos en pares: dos en la parte delantera y dos en la parte trasera.

Sin embargo, debido a la forma en que habíamos diseñado las ruedas y a su sistema de fijación, estas solo permitían movimiento en una única dirección. Esto, sumado al tipo de movimiento diseñado dados los problemas previamente mencionados, hizo que las ruedas fueran altamente ineficientes. Además, generaban una gran inestabilidad que provocaba que el robot cayera hacia un costado, dejándolo inutilizable.


## Futuras mejoras

Si este proyecto tuviera más presupuesto y más tiempo de desarrollo se podrían implementar mejoras como:
- Crear un cuerpo o carcasa para ocultar los motores, cables y placa para que quede estéticamente bonito, darle forma de ajolote y proteger los componentes 
- Hacer el ajolote impermeable y hacer pruebas para que funcione bajo el agua
- Añadirle una cámara para labores de investigación, exploración o educativas
- Hacerlo caminar ya que por desgracia no hemos podido probarlo debido a perdidas de hardware a última hora