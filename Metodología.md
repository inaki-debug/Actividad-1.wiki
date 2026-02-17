Para determinar los vectores de velocidad, se desarrolló un código en MATLAB utilizando diferentes funciones útiles para este propósito. 

Primero se empieza limpiando la memoria para evitar conflictos con variables del espacio de trabajo. Después se definieron variables simbólicas utilizando `syms` del toolbox Symbolic Toolbox. 

`clear all
close all
clc`

`syms th1(t) th2(t) th3(t) t l1 l2 l3`

Aqui se definen los ángulos de las articulaciones los cuales dependen del tiempo `t`. 

Después se define el vector `RP=[0 0 0]` en donde el 0 representa una junta rotacional y al ser 3 ceros estamos indicando que tiene 3 grados de libertad. 

Después se crean los vectores de posición y velocidad. Para el de posición se utilizan las variables simbólicas `Q= [th1, th2, th3];` y para obtener el de velocidad, se utiliza la función `diff` ya que se esta sacando la derivada de la posición con respecto al tiempo `Qp= diff(Q, t);`. 

Se calculan cuantos grados de libertad son al revisar la cantidad de columnas del vector RP 
`GDL= size(RP,2)`

