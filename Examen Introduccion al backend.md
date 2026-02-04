# Examen Introduccion al backend

## 1. Normalizacion 

A continuación, se te proporciona una tabla inicial que contiene información de libros, autores, clientes, pedidos y transacciones. Debes aplicar el proceso de normalización hasta la Tercera Forma Normal (3FN). Presenta cada paso de normalización con su justificación.

![image-20260204064627898](/home/camper/.config/Typora/typora-user-images/image-20260204064627898.png)

Solucion:

## 1FN (primera forma normal)

La tabla esta en la primera forma normal y cumple con las reglas de que no tiene atributos multivaluados y que cada campo tiene valores atomicos y no hay listas ni repeticiones internas.

​	![image-20260204073034998](/home/camper/.config/Typora/typora-user-images/https://ibb.co/dJpdX0Sr)



## 2FN(segunda forma normal)

En la segunda forma normal se debe cumplir la 1FN, eliminar las dependencias parciales y la clave primaria es compuesta por el ISBN + cliente y se detecto que los datso del libro dependen solo del ISBN y que los datos del cliente dependen solo del cliente y los datos de pago depénden de la transaccion

![image-20260204080157407](/home/camper/.config/Typora/typora-user-images/image-20260204080157407.png) 

## 3FN (tercera forma normal)

para la tercera foprma normal necesitamos que se cumpla la segunda y tenermos qaure eliminar las dependencias transitivas, debemos solucionar el editorial y la categoria ya que son repetitivas y el metodo de pago puede normalizarce

![image-20260204082507098](/home/camper/.config/Typora/typora-user-images/https://ibb.co/Vc5rWQhX)





## Parte 2 diagrama entidad-relacion

![image-20260204082658042](/home/camper/.config/Typora/typora-user-images/https://ibb.co/5Xr4wDBm)







