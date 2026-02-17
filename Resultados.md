Al ejecutar el código, se muestras los siguientes resultados en la terminal de MATLAB:

Matrices de Transformación Homogénea
- La matriz local y global A1 y T1 son iguales debido a que se mueve con respecto a la base fija. 
- La matriz global T2 se observa el acoplamiento ya que como se muestra, la orientación del segundo eslabón depende de la suma de los dos primeros ángulos. 
- La matriz global T3 es la representación del estado final que es la suma de las proyecciones de los tres eslabones. 

<img width="416" height="308" alt="imagen" src="https://github.com/user-attachments/assets/11de5fba-7641-4209-bae8-b6d3ea2a68e6" />
<img width="331" height="259" alt="imagen" src="https://github.com/user-attachments/assets/b48fa66a-dfce-4f17-b7f4-52a53bd6762c" />
<img width="535" height="261" alt="imagen" src="https://github.com/user-attachments/assets/12580875-f8dd-4aea-a637-1fd5563bbf0f" />

Los resultados de los Jacobianos mediante los métodos diferenciales y analíticos son iguales, permitiendo ver las variaciones en X y Y, en Z es 0 debido a que es un robot planar y no hay velocidad o camnbio de posición en el eje Z. 

<img width="614" height="262" alt="imagen" src="https://github.com/user-attachments/assets/ff8a4c3a-8fbd-4008-9d75-82b86dad3716" />

El Jacobiano Angular se puede observar que las tres articulaciones rotan alrededor del mismo eje Z. 

<img width="391" height="140" alt="imagen" src="https://github.com/user-attachments/assets/89ee9bf8-e42b-4663-90b4-47a5c0b99bfa" />

Por último se obtuvieron los vectores de velocidad lineal y angular
<img width="803" height="490" alt="imagen" src="https://github.com/user-attachments/assets/726a74fe-4675-4ba1-8b59-b50934089894" />
<img width="468" height="194" alt="imagen" src="https://github.com/user-attachments/assets/ceaa9157-cf3b-4962-b4e7-e762201a26f7" />

Estos resultados muestran como la velocidad a la que rota es la suma algebraica de las velocidades de los tres motores, ya que todos giran en el mismo plano. 


