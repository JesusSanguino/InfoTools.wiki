Los diagramas se pueden consultar en el siguiente enlace: https://drive.google.com/open?id=0Bwrf0LKkaXfATXFKT0YyVWhLWnM

##Iteración 1: Apertura de Expediente

-  **Análisis**

 <img src="https://lh4.googleusercontent.com/LItWD-WzV-NK4qn4_0MFkIzxoW78Xb-qAfwbgKcy_QVhaZvgFCEfx-JlQahpjBwth9V4hJQyu1EX9-w=w1349-h611"/>



   Como podemos ver en la imagen anterior hay un actor radar que genera una foto, esa foto es pasada a la clase control crear expediente,  en la cual se genera un expediente, a partir de unos datos de la BBDD y por ultimo se inserta el expediente en la BBDD.

-  **Diseño**

 <img src="https://lh4.googleusercontent.com/LItWD-WzV-NK4qn4_0MFkIzxoW78Xb-qAfwbgKcy_QVhaZvgFCEfx-JlQahpjBwth9V4hJQyu1EX9-w=w1349-h611"/>


Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).
-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación.

-   En el paquete Dominio, tenemos las clases Vehículo, Propietario y sanción que son necesarios para poder crear un               Expediente y la clase radar en la cual se creara el Expediente.
-   En el paquete persistencia contendrá el agente, el cual por ahora conectara a la BBDD y nos devolverá un propietario.  
    
##Iteración 2: Buscar Propietario

-  **Análisis**

![](https://lh5.googleusercontent.com/MgQKz2wnAQ381SVBHadRsEkHyLk23jdmDT3GAR5FYUHdYuGfomHUzsMjIukMB8GA-fdz9Ikjwsm7vV0=w1349-h611)



Este diagrama esta formado por un actor persona que interacciona con una interfaz para realizar la búsqueda de un propietario a partir de una matrícula, esa petición se gestiona en  una clase que controla la petición, esa petición hace que se busque en la BBDD y devuelva  propietario a través del cual se forma un objeto Propietario

-  **Diseño**

![](https://lh4.googleusercontent.com/jDSQy5TwnLHlaK3ztiGuhAXLmHgtIhoe5zKVUbFMXj2p2V6Ijdz-Ncxp7VRq3F5aK1-3x87scxAAWD8=w1366-h638-rw)

Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).
-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación, con la inserción de la búsqueda del Propietario.

-   En el paquete Dominio, Solo contendrá una clase propietario donde crearemos los objetos propietario y un gestor de BBDD.
-   En el paquete persistencia contendrá el agente, contiene las consultas necesarias para esta iteración.

##Iteración 3: Generar Sanción

-  **Análisis**


![](https://lh3.googleusercontent.com/79Y80UfRTPugDEr8G1GDXQ3MvekC-zYBM1HTohmWBbzu9KZi-T3Yng4xsrfhgHRo1q34JSgBBam-gkQ=w1366-h638)


Cuando tenemos un expediente a creado anteriormente, el funcionario hace una petición a la interfaz para generar una sanción, esta petición es enviada una clases que controla dicha petición, además de  crear la sancion la inserta en la BBDD. 

-  **Diseño**


![](https://lh4.googleusercontent.com/QAEIJOKQDbHxFyqRMeFXJTQfia73cWrmjOtiJCN1MgIrv-CZjuibDoGNQl25q6D2XF5kQfbgwaCQXYU=w1366-h638-rw)

Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).
-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación con la nueva petición implementada.

-   En el paquete Dominio, tenemos la clase sanción, la cual controlara todas las acciones necesarias para crear dicha sanción.

-   En el paquete persistencia contendrá el agente, el cual tendrá las consultas insertar y devolver sanción.  

##Iteración 4: Verificar Pago de la Sanción

-  **Análisis**

![](https://lh3.googleusercontent.com/WVcvrhwELfZFcpLtYnSDKFcTgv-ZPCsEQy1S36Tbee-s3laydinhbEHX70bKqCkJHhqvQRncvAKNNno=w1366-h638)

Un funcionario de la  DGT, hace una petición a la interfaz, esta la manda a control de la sanción y a través de una consulta a la  BBDD, obtenemos si se ha pagado o no. 

-  **Diseño**

![](https://lh4.googleusercontent.com/4rGmYZP2mhNTJR1Q9kEZqOiG4Q3bLcEniLfg4mUczSQXJ_91xjJ6MPE_ZDjfLmMua5ynnLrmjcEcnqM=w1366-h638-rw)

Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).
-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación con la nueva petición implementada.

-   En el paquete Dominio, tenemos la clase sanción, la cual nos manda a un  gestor en el que comprobamos si se ha pagado la sanción.


-   En el paquete persistencia contendrá el agente, el cual tendrá la consulta que devolverá un booleano true si se ha pagado la sanción y false si no se ha pagado

##Iteración 5: Actualizar datos

-  **Análisis**

![](https://lh3.googleusercontent.com/GvZrb66xhL4CcAdnbmUZy5C6S4-0_2BSG5iAobZQ4Uo151LAuBHKt04opm-O7FilnfDT6K9gBNr5MHA=w1366-h638)


El funcionario de la DGT manda las diferentes peticiones para modificar datos (añadir,borrar, actualizar) ,las peticiones son  gestionadas por un gestor que realizara la petición  del elemento que se quiera actualizar (tanto propietario como vehículo), esta actualización se realiza en la BBDD.

-  **Diseño**

![](https://lh4.googleusercontent.com/m3OtN1knpafesG9prYfX__pWTplvrvEkjWR1nPS368IaqK1dXWZIeBDrjSq4uE4rVuQHWysYAFT02FE=w1366-h638-rw)


Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).

-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación con la nueva petición implementada.

-   En el paquete Dominio, disponemos de la clase Propietario y vehículo, con los cuales crearemos los objetos que fueran necesarios, además de un gestor el cual gestionaremos las distintas peticiones. 

-   En el paquete persistencia contendrá el agente, el cual tendrá la consultas de inserción, modificación y borrado de un  elemento de la BBDD, tanto de un vehículo como de un propietario.


##Iteración 6: Controlar Radar

-  **Análisis**

![](https://lh3.googleusercontent.com/oGsJZ2GoFffXbPVyXODZ1Y3_qfDKmcwvcpzOT-70lpWVsVcAjGESw3WsHd-gReKGm-Eh1c_NOTAv0TE=w1366-h638)

En este diagrama vemos que el Funcionario DGT, interacciona con la interfaz la cual tendrá la petición de encendido y apagado del radar, si selecciona que el radar se encuentre encendido  generará fotos,que serán gestionadas por la clase de control radar_foto que creara expedientes.  

-  **Diseño**

![](https://lh5.googleusercontent.com/6LzPy7AlPwsrKaYscGm2os8fl1TKCsbWCo2v70qPFLDHewTwPav2SmfWcFSi4AeoYf21bff--3gK7ZM=w1366-h638-rw)



Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).

-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación con la nueva petición implementada.

-   En el paquete Dominio, tenemos la clase Expediente, con la cual crearemos objetos expediente, una clase Radar_Foto que crear los expedientes, y por ultimo un gestor el cual tendremos las peticiones necesarias que necesita esta iteración .

-   En el paquete persistencia contendrá el agente, el cual tendrá las consultas las consultas necesarias que necesite el gestor.
