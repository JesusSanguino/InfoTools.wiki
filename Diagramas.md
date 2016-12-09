Los diagramas se pueden consultar en el siguiente enlace: https://drive.google.com/open?id=0Bwrf0LKkaXfATXFKT0YyVWhLWnM

##Iteración 1: Apertura de Expediente

-  **Análisis**

![](https://fotos.subefotos.com/262d32b3e89ab6b2a689fea466606b4bo.jpg)




   Como podemos ver en la imagen anterior hay un actor radar que genera una foto, esa foto es pasada a la clase control crear expediente,  en la cual se genera un expediente, a partir de unos datos de la BBDD y por ultimo se inserta el expediente en la BBDD.

-  **Diseño**

![](https://fotos.subefotos.com/1167ffac865ed7ebb256ff321e8e86aeo.jpg)



Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).
-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación.

-   En el paquete Dominio, tenemos las clases Vehículo, Propietario y sanción que son necesarios para poder crear un               Expediente y la clase radar en la cual se creara el Expediente.
-   En el paquete persistencia contendrá el agente, el cual por ahora conectara a la BBDD y nos devolverá un propietario.  
    
##Iteración 2: Buscar Propietario

-  **Análisis**

![](https://fotos.subefotos.com/d8f0b1dbfc19517e0c06cc801c5c6952o.jpg)



Este diagrama esta formado por un actor persona que interacciona con una interfaz para realizar la búsqueda de un propietario a partir de una matrícula, esa petición se gestiona en  una clase que controla la petición, esa petición hace que se busque en la BBDD y devuelva  propietario a través del cual se forma un objeto Propietario

-  **Diseño**

![](https://fotos.subefotos.com/b2449dd383dcb95c20f7711d3b727257o.jpg)

Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).
-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación, con la inserción de la búsqueda del Propietario.

-   En el paquete Dominio, Solo contendrá una clase propietario donde crearemos los objetos propietario y un gestor de BBDD.
-   En el paquete persistencia contendrá el agente, contiene las consultas necesarias para esta iteración.

##Iteración 3: Generar Sanción

-  **Análisis**


![](https://fotos.subefotos.com/69813a4b6ebc3d546e9aa617858c9d7eo.jpg)


Cuando tenemos un expediente a creado anteriormente, el funcionario hace una petición a la interfaz para generar una sanción, esta petición es enviada una clases que controla dicha petición, además de  crear la sancion la inserta en la BBDD. 

-  **Diseño**


![](https://fotos.subefotos.com/3fa0b96e3ef25733bb61d58bb900bd00o.jpg)

Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).
-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación con la nueva petición implementada.

-   En el paquete Dominio, tenemos la clase sanción, la cual controlara todas las acciones necesarias para crear dicha sanción.

-   En el paquete persistencia contendrá el agente, el cual tendrá las consultas insertar y devolver sanción.  

##Iteración 4: Verificar Pago de la Sanción

-  **Análisis**

![](https://fotos.subefotos.com/c789aab562d73b37579fcfeec9e31435o.jpg)

Un funcionario de la  DGT, hace una petición a la interfaz, esta la manda a control de la sanción y a través de una consulta a la  BBDD, obtenemos si se ha pagado o no. 

-  **Diseño**

![](https://fotos.subefotos.com/4431d5609d628aa5bac2a376e35e1c26o.jpg)

Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).
-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación con la nueva petición implementada.

-   En el paquete Dominio, tenemos la clase sanción, la cual nos manda a un  gestor en el que comprobamos si se ha pagado la sanción.


-   En el paquete persistencia contendrá el agente, el cual tendrá la consulta que devolverá un booleano true si se ha pagado la sanción y false si no se ha pagado

##Iteración 5: Actualizar datos

-  **Análisis**

![](https://fotos.subefotos.com/a46aa953d39df52a2a08df9908fd33efo.jpg)


El funcionario de la DGT manda las diferentes peticiones para modificar datos (añadir,borrar, actualizar) ,las peticiones son  gestionadas por un gestor que realizara la petición  del elemento que se quiera actualizar (tanto propietario como vehículo), esta actualización se realiza en la BBDD.

-  **Diseño**

![](https://fotos.subefotos.com/30aa7c9435a5f61e02ae02fcc663f918o.jpg)


Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).

-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación con la nueva petición implementada.

-   En el paquete Dominio, disponemos de la clase Propietario y vehículo, con los cuales crearemos los objetos que fueran necesarios, además de un gestor el cual gestionaremos las distintas peticiones. 

-   En el paquete persistencia contendrá el agente, el cual tendrá la consultas de inserción, modificación y borrado de un  elemento de la BBDD, tanto de un vehículo como de un propietario.


##Iteración 6: Controlar Radar

-  **Análisis**

![](https://fotos.subefotos.com/a77a90940b464f0d876161388156e880o.jpg)

En este diagrama vemos que el Funcionario DGT, interacciona con la interfaz la cual tendrá la petición de encendido y apagado del radar, si selecciona que el radar se encuentre encendido  generará fotos,que serán gestionadas por la clase de control radar_foto que creara expedientes.  

-  **Diseño**

![](https://fotos.subefotos.com/b2f7aa032f8779ba4661cf0af3b35167o.jpg)



Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).

-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación con la nueva petición implementada.

-   En el paquete Dominio, tenemos la clase Expediente, con la cual crearemos objetos expediente, una clase Radar_Foto que crear los expedientes, y por ultimo un gestor el cual tendremos las peticiones necesarias que necesita esta iteración .

-   En el paquete persistencia contendrá el agente, el cual tendrá las consultas las consultas necesarias que necesite el gestor.
