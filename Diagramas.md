Los diagramas se pueden consultar en el siguiente enlace: https://drive.google.com/open?id=0Bwrf0LKkaXfATXFKT0YyVWhLWnM

##Iteración 1: Apertura de Expediente

-  **Análisis**


![](https://lh6.googleusercontent.com/e0UWQZQ-eXnTm7sIu3E2OdQAMqxRn-T4WH1R5ORKn6Mvv-BKXlJAb9gK1aZYG6z6hFZkvrfK-VoHCGo=w1366-h638)



   Como podemos ver en la imagen anterior hay un actor radar que genera una foto, esa foto es pasada a la clase control crear expediente,  en la cual se genera un expediente, a partir de unos datos de la BBDD y por ultimo se inserta el expediente en la BBDD.

-  **Diseño**



![](https://lh6.googleusercontent.com/eNtepvwwQs5yYphDrMiGnUnJ3sTsItGq-djMwyhjbSH6Q-rVxAVwz8yCBiJizOM-LXOhKxKJDdxpqYw=w1366-h638-rw)

Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).
-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación.

-   En el paquete Dominio, tenemos las clases Vehículo, Propietario y sanción que son necesarios para poder crear un               Expediente y la clase radar en la cual se creara el Expediente.
-   En el paquete persistencia contendrá el agente, el cual por ahora conectara a la BBDD y nos devolverá un propietario.  
    
##Iteración 2: Buscar Propietario

-  **Análisis**

![](https://lh4.googleusercontent.com/6mkr8Z-WEqNCpQ2620q23g-S3W9yBqvKgx9FyVniVZO-uIAGdmJDHkAFLLC2UVJxXp0OraaY1e6AlMw=w1366-h638-rw)



Este diagrama esta formado por un actor persona que interacciona con una interfaz para realizar la búsqueda de un propietario a partir de una matrícula, esa petición se gestiona en  una clase que controla la petición, esa petición hace que se busque en la BBDD y devuelva  propietario a través del cual se forma un objeto Propietario

-  **Diseño**

![](https://lh4.googleusercontent.com/jDSQy5TwnLHlaK3ztiGuhAXLmHgtIhoe5zKVUbFMXj2p2V6Ijdz-Ncxp7VRq3F5aK1-3x87scxAAWD8=w1366-h638-rw)

Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).
-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación, con la inserción de la búsqueda del Propietario.

-   En el paquete Dominio, Solo contendrá una clase propietario donde crearemos los objetos propietario y un gestor de BBDD.
-   En el paquete persistencia contendrá el agente, contiene las consultas necesarias para esta iteración.

##Iteración 3: Generar Sanción

-  **Análisis**


![](https://lh4.googleusercontent.com/_Mcfl3cUg2aRsrZeWC_omzfEubzS8LpOMLvOvsl0DBsFddPFOEJJZ3NlcUCM2b-MHM8-Pdw8GkizOdc=w1280-h894)


Cuando tenemos un expediente a creado anteriormente, el funcionario hace una petición a la interfaz para generar una sanción, esta petición es enviada una clases que controla dicha petición, además de  crear la sancion la inserta en la BBDD. 

-  **Diseño**


![](https://lh3.googleusercontent.com/8KJcka_kNndXHzxmEc2LdkcFsJX5XcUXnHc9Bj14Q3XO-dkUQIHjld6ul7Jo-YOqmhoOiCJVvA4_6t0=w1280-h894-rw)

Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).
-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación con la nueva petición implementada.

-   En el paquete Dominio, tenemos la clase sanción, la cual controlara todas las acciones necesarias para crear dicha sanción.

-   En el paquete persistencia contendrá el agente, el cual tendrá las consultas insertar y devolver sanción.  

##Iteración 4: Verificar Pago de la Sanción

![](https://lh6.googleusercontent.com/24oPEAFZ3JPImZxNYyPBKBF1aUWeYiLhq3wZU4CO1AwesSzsRFfJpSdYD46DA3wuliq4we_Kdz-Md9s=w1280-h894)

Un funcionario de la  DGT, hace una petición a la interfaz, esta la manda a control de la sanción y a través de una consulta a la  BBDD, obtenemos si se ha pagado o no. 

-  **Diseño**

![](https://lh6.googleusercontent.com/cfOLqonoRGGDzFvFFcdj8MbfMSp4cYR37_RUID8qt01D5cdUiC1J-KcOFAgQ48ALjyK8FeY5YlAnc7Q=w1280-h894-rw)

Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).
-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación con la nueva petición implementada.

-   En el paquete Dominio, tenemos la clase sanción, la cual nos manda a un  gestor en el que comprobamos si se ha pagado la sanción.


-   En el paquete persistencia contendrá el agente, el cual tendrá la consulta que devolverá un booleano true si se ha pagado la sanción y false si no se ha pagado

##Iteración 5: Actualizar datos

-  **Análisis**

![](https://lh3.googleusercontent.com/HSGSg9fsYtCMCnLRCidAPmFM2_MTPlLUQjysANiph3wqyOa3O_DIFZccKmV-alNOWhLTIwjGyXI3vBI=w1280-h894)


El funcionario de la DGT manda las diferentes peticiones para modificar datos (añadir,borrar, actualizar) ,las peticiones son  gestionadas por un gestor que realizara la petición  del elemento que se quiera actualizar (tanto propietario como vehículo), esta actualización se realiza en la BBDD.

-  **Diseño**

![](https://lh5.googleusercontent.com/b-m3EVti5pxywkETm21NaQ2WwrWWCe-h6Oi6Wt-jUUmef585PF81MfhK2EIQnxPQ8XC1zXLCkcg0RCA=w1280-h894-rw)


Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).

-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación con la nueva petición implementada.

-   En el paquete Dominio, disponemos de la clase Propietario y vehículo, con los cuales crearemos los objetos que fueran necesarios, además de un gestor el cual gestionaremos las distintas peticiones. 

-   En el paquete persistencia contendrá el agente, el cual tendrá la consultas de inserción, modificación y borrado de un  elemento de la BBDD, tanto de un vehículo como de un propietario.


##Iteración 6: Controlar Radar

-  **Análisis**

![](https://lh4.googleusercontent.com/lSUiYP1LMkHLpcXVS-Ap9J7SgFI5J6OzTIvD2KzROQ-N5-GtcPLt4Ln5hS4MFRuG9dHGs1G9OIcHruI=w1280-h894)

En este diagrama vemos que el Funcionario DGT, interacciona con la interfaz la cual tendrá la petición de encendido y apagado del radar, si selecciona que el radar se encuentre encendido  generará fotos,que serán gestionadas por la clase de control radar_foto que creara expedientes.  

-  **Diseño**

![](https://lh3.googleusercontent.com/CRr8H-MBOk0EeISAob171xXKNmE8LjyYQu7SqzYB54m1UWo6lUWXfZUnZev_nqESEiSO9mMeNtOjk44=w1280-h894-rw)


Está compuesto por 3 paquetes(Presentación, Dominio y Persistencia).

-   En el paquete presentación contiene  la interfaz la cual veremos en nuestra Aplicación con la nueva petición implementada.

-   En el paquete Dominio, tenemos la clase Expediente, con la cual crearemos objetos expediente, una clase Radar_Foto que crear los expedientes, y por ultimo un gestor el cual tendremos las peticiones necesarias que necesita esta iteración .

-   En el paquete persistencia contendrá el agente, el cual tendrá las consultas las consultas necesarias que necesite el gestor.
