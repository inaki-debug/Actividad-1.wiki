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

Utilizando las matrices de transformación locales, globales, las posiciones, las matrices de rotación y las sus inversas vistas desde el marco de referencia inercial, se inicializa un bucle `for` el cual va desde 1 hasta el valor de GDL en el que se define la matriz de rotación y el vector de posición de cada eslabón con respecto al anterior. Después se construye la matriz homogénea de 4x4 que tiene la rotación y traslación del eslabón actual. Se calcula la matriz de transformación global multiplicando la matriz global acomulada anterior por la local actual. Por último de la matriz T final se extrae la matriz de rotación global y el vector de posición global. 

Para el cálculo de velocidades, se utiliza el Jacobiano que es una matriz que relaciona las velocidades de las articulaciones con la velocidad del extremo del robot.
En el código se calcula de manera diferencial con derivadas parciales respecto a cada ángulo (th1, th2 y th3):

`Jv11= functionalDerivative(PO(1,1,GDL), th1);
Jv12= functionalDerivative(PO(1,1,GDL), th2);
Jv13= functionalDerivative(PO(1,1,GDL), th3);`

`Jv21= functionalDerivative(PO(2,1,GDL), th1);
Jv22= functionalDerivative(PO(2,1,GDL), th2);
Jv23= functionalDerivative(PO(2,1,GDL), th3);`

`Jv31= functionalDerivative(PO(3,1,GDL), th1);
Jv32= functionalDerivative(PO(3,1,GDL), th2);
Jv33= functionalDerivative(PO(3,1,GDL), th3);`

Y también de forma analítica:

`Jv_a(:,GDL)=PO(:,:,GDL);
Jw_a(:,GDL)=PO(:,:,GDL);

for k= 1:GDL
    if RP(k)==0 %Casos: articulación rotacional
       %Para las juntas de revolución
        try
            Jv_a(:,k)= cross(RO(:,3,k-1), PO(:,:,GDL)-PO(:,:,k-1));
            Jw_a(:,k)= RO(:,3,k-1);
        catch
            Jv_a(:,k)= cross([0,0,1], PO(:,:,GDL));
            Jw_a(:,k)=[0,0,1];
        end
        
        %Para las juntas prismáticas
     elseif RP(k)==1 %Casos: articulación prismática
%         
        try
            Jv_a(:,k)= RO(:,3,k-1);
        catch
            Jv_a(:,k)=[0,0,1];
        end
            Jw_a(:,k)=[0,0,0];
     end
 end    `
