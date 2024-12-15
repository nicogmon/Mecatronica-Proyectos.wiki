![IMG_6205](https://github.com/user-attachments/assets/26efadf7-5761-4ffb-9114-7b1e2704f918)
#### Proyecto: Ajolote modular
#### Grupo de trabajo 8
#### Integrantes: Ana Martínez, Nicolás García y Toni Marí

***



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

## Módulos
### _**Eslabones**_  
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
3. Insertar el rodamiento en el enganche que acabamos de añadir.  
4. Acoplar la siguiente pieza modular: insertar el rodamiento en el taladro circular de la bifurcación y asegurar la pieza enganchando la hélice. Finalmente, atornillar dicha hélice al motor utilizando los tornillos incluidos con el motor.  
  

### _**Patas**_  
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
3. Fijar el tornillo de métrica 3 a la pata: introducirlo por completo y aplicar silicona caliente en los orificios de la pata para asegurar el tornillo, de manera que se transmita el movimiento del tornillo a la pata.
4. Fijar la pata introduciendo el tornillo de métrica 3 en el orificio de sujeción de las piezas del motor.
5. Repetir el procedimiento con la otra pata.
6. Fijar este conjunto de piezas al ajolote utilizando velcro o cualquier sistema de sujeción suficientemente resistente. **Se recomienda asegurar que las patas estén colocadas a una distancia simétrica con respecto a la longitud del ajolote para garantizar un buen equilibrio.**
 
 

### _**Cabeza**_
El montaje de la cabeza es sencillo: solo se debe imprimir la pieza y asegurarla con silicona caliente o un pegamento similar en la parte trasera de la primera pieza del cuerpo de nuestro ajolote.

### _**Placa**_  
Se ha diseñado un soporte bastante generalista para placas tipo Arduino, que consta de una base y tres salientes cilíndricos que sujetan la placa a través de los taladros que suelen tener. Este soporte también se sujetará a la parte superior del ajolote de manera que no pueda resultar dañado durante el movimiento del mismo. 


## _**Circuito**_  

Mostramos la configuración en la placa bq Zum Core. Como se observa, los cinco motores encargados del movimiento de oruga están conectados en la parte izquierda, utilizando los pines 6, 7, 8, 9 y 10, mientras que los cuatro motores correspondientes al movimiento de las patas están conectados a los pines 1, 2, 3 y 4. Esta configuración es orientativa y los pines descritos pueden modificarse según las necesidades del proyecto.

Por otra parte, dada la necesidad de alimentación de los motores, utilizaremos dos baterías. Una de las baterías alimentará exclusivamente la placa, siendo esta un portapilas de 8 pilas AAA. Además, se proporcionará corriente con la batería de litio mencionada en las especificaciones, conectando el terminal positivo a la entrada VIN y el terminal negativo a uno de los pines GND adyacentes.  

![11 1V (2)](https://github.com/user-attachments/assets/35a8e4d6-4fe1-4d8a-b9b4-4eeea7ef9f02)  

Para nuestro desarrollo, la placa utilizada ha sido la anteriormente descrita, pero también podemos usar placas como la Arduino Uno. En este caso, debemos tener en cuenta que la potencia de la batería de litio deberá suministrarse a través de una protoboard, de manera que conectemos cada motor a la corriente de la batería. En este escenario, solo conectamos directamente a la placa los pines correspondientes a la transmisión de datos, por los cuales realizaremos el control de los motores.

![image](https://github.com/user-attachments/assets/d0446873-70b1-40b3-bc48-f9b022d06163)


***

## Archivos

***

## Demostraciones


https://github.com/user-attachments/assets/cf4abdcc-efe9-4f98-830b-f58eb655c05e


https://github.com/user-attachments/assets/04e06432-a8fc-470f-adc7-83163c8cec54

