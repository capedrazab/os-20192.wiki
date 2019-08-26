# Sistemas Operativos 
2019-2

[César Pedraza Bonilla](http://dis.unal.edu.co/~capedrazab/)


## Contenido

### Introducción
*  Revisión de Arquitectura de Computadores
*  Sistemas operativos. Introducción
*  Sistemas operativos. Objetivos, funciones, evolución
*  Estructura de los sistemas operativos
*  Servicios de los sistemas operativos
*  Llamadas de sistema.

 
### Procesos
*  Procesos. Descripción y control
*  Hilos
*  Comunicación de procesos
*  Sincronización entre procesos. Transacciones atómicas
*  Scheduling


### Memoria
*  Asignación dinámica de memoria
*  Memoria principal
*  Memoria virtual. Memoria de usuario. Memoria de kernel


### Almacenamiento masivo
*  Servidor de sistema de archivos
*  Servicios del sistema operativo para almacenamiento
*  Sistema de archivos UNIX y WINDOWS

### Controladores
* Estructura del Kernel
* Módulos
* Controladores _block_ y _char_


## Bibliografía
 * Operating system concepts, Abraham Silberchatz. Editorial John Wiley. 2012.
 * Sistemas operativos diseño e implementación, Tanenbaum, Andrew S. Editorial Prentice Hall. 1995.
 * Operating Systems: Internals and design principle. William Stallings. Prentice Hall. 2012.
 * Linux Device Drivers [LDD](https://lwn.net/Kernel/LDD3/)
 
## Evaluación
* Examen teórico: 35% 
* Segundo examen teórico 35
* Prácticas 30%

## Prácticas
* Práctica 1 [pdf](https://github.com/capedrazab/os-20192/blob/master/practica1.pdf)  Fecha de entrega: 6 de mayo 2019
* Práctica 2 [pdf](https://github.com/capedrazab/os-20192/blob/master/practica2.pdf)  Fecha de entrega: 27 de mayo 2019

## Material adcicional

* Notebook de Juan Pulido, et al. [gitHub](https://github.com/jjpulidos/Operating-Systems-UNAL-20191)

***
## Introducción

[Curso de comandos en Linux](https://www.codecademy.com/learn/learn-the-command-line)


***

## Procesos
* [fork-test](https://github.com/capedrazab/os-20191/blob/master/fork_test.c)


### Comunicación entre procesos

* Tuberías - procesos emparentados [src](https://github.com/capedrazab/os-20191/blob/master/pipes_parented.c)

* Memoria Compartida Emparentados [src](https://github.com/capedrazab/os-20191/blob/master/sharedMem.c)

* Memoria Compartida no Emparentados RD [src](https://github.com/capedrazab/os-20191/blob/master/sharedMem_nonParented_reader.c)

* Memoria Compartida no emparentados WR [src](https://github.com/capedrazab/os-20191/blob/master/sharedMem_nonParented_writer.c)

### Planificación de procesos

* Scheduling [pdf](https://github.com/capedrazab/os-20191/blob/master/scheduling.pdf)

### Sincronización de procesos
* Taller de concurrencia - semáforos [pdf](https://github.com/capedrazab/os-20191/blob/master/taller-concurrencia.pdf)
* Taller de mutex [pdf](https://github.com/capedrazab/os-20191/blob/master/guia_mutex.pdf)
* Taller de mutex condicional - semáforos [pdf](https://github.com/capedrazab/os-20191/blob/master/guia_mutex_cond.pdf)


## Memoria
* Memoria [pdf](https://github.com/capedrazab/os-20191/blob/master/tema3_memoria.pdf)


