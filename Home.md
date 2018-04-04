![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-0_1-01.jpg)

(*Icebot 0.1*)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)


## Repositorio

[Github repo](https://github.com/Obijuan/icebot)

## Contenido

* [Introducción](https://github.com/Obijuan/icebot/wiki#introducci%C3%B3n)
* [Características (v0.1)](#caracter%C3%ADsticas-v01)
* [Despiece](#despiece)
* [Piezas y ficheros 3D](#piezas-impresas-y-ficheros-3d)
* [Instrucciones de montaje](#instrucciones-de-montaje)
  * [Material necesario](#material-necesario)
  * [Paso 0: Comprobar las piezas impresas en 3D](#paso-0-comprobar-las-piezas-impresas-en-3d) 
  * [Paso 1: Acople de un servo al marco trasero](#paso-1-acople-de-un-servo-al-marco-trasero)
  * [Paso 2: Marco trasero](#paso-2-marco-trasero)
  * [Paso 3: Marco delantero](#paso-3-marco-delantero)
  * [Paso 4: Colocar la Icezum Alhambra](#paso-4-colocar-la-icezum-alhambra)
  * [Paso 5: Colocar la pila](#paso-5-colocar-la-pila)
  * [Paso 6: Conectar los servos](#paso-6-conectar-los-servos)
  * [Paso 7: Colocar las ruedas](#paso-7-colocar-las-ruedas)
* [Probando el icebot v0.1](#probando-el-icebot-v01)
* [Fotos](#fotos)
* [Autor](#autor)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

**Robot imprimible** (printbot) minimalista, diseñado para controlarse con **circuitos digitales** dentro de la **FPGA** de la placa [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki). Es un **robot educativo**, para aprender los principios de la electrónica digital y la robótica

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-0_1-02.png)

## Características (v0.1)

* Dos **Servos de rotación contínua** SpringRC SM-S4303R
* Ensamblaje **SIN tornillos**
* Piezas **imprimibles en 3D**
* Estructura minimalista
* Diseñado con **FreeCAD 0.17**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-0_1-03.gif)

* Sólo tiene **tres piezas diferentes**, imprimibles en 3D: **Marco** (Azul), para unir los servos, **pasadores** (Amarillo) para amarrar el marco a los servos y las **ruedas** (Naranjas) que se acoplan a la corona de 4 brazos del servo por **presión**

* La **versión 0.1** de icebot se ha diseñado expresamente para ser muy simple. Hay un **gran margen de mejora** para que los estudiantes y la comunidad puedan **evolucionarlo**

## Despiece

En este **diagrama explosionado** se pueden ver todas las piezas que componen la **versión 0.1** del icebot

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-0_1-03.png)

| Ref  | Nombre  | Descripción |
|------|---------|-------------|
|  1   | [Icezum Alhambra](https://github.com/FPGAwars/icezum/wiki) | Placa entrenadora con **FPGA**, donde se crean los circuitos digitales para gobernar al Icebot |
|  2   |  [Marco](https://github.com/Obijuan/icebot/raw/master/stl/icebot-frame.stl) | **Pieza Imprimible**. Pieza para unir los dos servos. Se coloca una en la parte frontal y la otra para la trasera |
|  3   |  Servo SpringRC SM-S4303R | **Servos** de rotación contínua. Son los motores del robot |
|  4   |  [Pasador](https://github.com/Obijuan/icebot/raw/master/stl/icebot-pin.stl) | **Pieza imprimible**. Pasadores de fijación de los servos a los marcos. Se introducen por presión |
| 5    |  [Rueda](https://github.com/Obijuan/icebot/raw/master/stl/icebot-wheel.stl) | **Pieza imprimible**. Ruedas del robot. Se acoplan a la corona de 4 brazos del servo por presión |
| 6    | [Junta tórica 50x3](https://www.hidraflex.com/en/o-rings-o-50-o-5999/2394-o-ring-o-50-x-3)  | Junta tórica de 3mm de grosor y 50mm de diámetro |

## Piezas impresas y ficheros 3D

El Icebot 0.1 está formado por **3 piezas impresas** diferentes, resumidas en esta tabla. Se han impreso en **PLA**, usando Cura 2.7, con una **altura de capa** de **0.2mm**, en una Prusa Hephestos 2

| Pieza  | Fichero STL  |  Cantidad | Tiempo impresión | Descripción |
|--------|--------------|-----------|------------------|-------------|
|  ![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/pieza-marco.jpg)      |  [icebot-frame.stl](https://github.com/Obijuan/icebot/raw/master/stl/icebot-frame.stl)   |  2   |    23 min / pieza             | **Marco**. Pieza de unión de los dos servos. Una para la parte delantera y otra para la trasera     |
| ![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/pieza-pasador.jpg) | [icebot-pin.stl](https://github.com/Obijuan/icebot/raw/master/stl/icebot-pin.stl) | 8  | 2 min / pieza | **Pasador**. Piezas de unión entre el marco y los servos |
| ![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/pieza-rueda.jpg) | [icebot-wheel.stl](https://github.com/Obijuan/icebot/raw/master/stl/icebot-wheel.stl) | 2 | 32 min/pieza | **Rueda**. Las ruedas del robot |
 
Las piezas se han diseñado con **FreeCAD 0.17**. Los **ficheros fuentes**, y en otros formatos se resumen en esta tabla

| Fichero | Descripción |
|---------|-------------|
| [icebot.fcstd](https://github.com/Obijuan/icebot/raw/master/icebot.fcstd)    |  Piezas, ensamblaje y diagrama explosionado. **Fichero Fuente**, en FreeCAD 0.17 |
| [icebot.stpz](https://github.com/Obijuan/icebot/raw/master/step/icebot.stpz)  | Ensamblaje. **Fichero STEPz** (STEP comprimido)  |
| [icebot-exploded.stpZ](https://github.com/Obijuan/icebot/raw/master/step/icebot-exploded.stpZ) | Despiece. **Fichero STEPZ** (STEP comprimido) |
| [icebot-wheel.fcstd](https://github.com/Obijuan/icebot/raw/master/icebot-wheel.fcstd) |  Ruedas. **Fichero fuente** en FreeCAD 0.17 |
| [icebot-wheel.step](https://github.com/Obijuan/icebot/raw/master/step/icebot-wheel.step) | Ruedas. **Fichero STEP** |
| [icebot-wheel.stl](https://github.com/Obijuan/icebot/raw/master/stl/icebot-wheel.stl) | Ruedas. **Fichero STL**, para imprimir|
| [icebot-frame.step](https://github.com/Obijuan/icebot/raw/master/step/icebot-frame.step) | Marco. **Fichero STEP** |
| [icebot-frame.stl](https://github.com/Obijuan/icebot/raw/master/stl/icebot-frame.stl)  | Marco. **Fichero STL**, para imprimir | 
| [icebot-servo-pin.step](https://github.com/Obijuan/icebot/raw/master/step/icebot-servo-pin.step) | Pasador. **Fichero STEP** |
| [icebot-pin.stl](https://github.com/Obijuan/icebot/raw/master/stl/icebot-pin.stl) | Pasador. **Fichero STL**, para imprimir |


## Instrucciones de montaje

Descripción detallada del **proceso de montaje** del Icebot. Lo primero es conseguir / imprimir todo el material necesario. Las piezas impresas las **probaremos** antes, para asegurarnos que están impresas correctamente

* [Vídeos de montaje](https://www.youtube.com/watch?v=IEqwJeE6vxI&list=PLmnz0JqIMEzU9frUClvr_U9aBCRXjrf8J), en youtube
* [Momentos en Twitter](https://twitter.com/i/moments/980503555474894850)

### Material necesario

Todo el **material necesario** para montar el icebot 0.1 se muestra en esta foto:

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-materials.jpg)

* Dos servos de rotación continua [SpringRC SM-S4303R](http://tienda.bricogeek.com/motores/118-servomotor-de-rotacion-continua-sm-s4303r.html)
* Una placa con FPGA [Icezum Alhambra](https://alhambrabits.com/alhambra/)
* Dos juntas tóricas de 50mm de diámetro y 3mm de grosor
* Una pila de 9 voltios
* [Cable para pila de 9 voltios](http://tienda.bricogeek.com/cables/650-cable-para-pila-de-9v.html)
* [Adaptador DC Barrel jack](http://tienda.bricogeek.com/conectores/358-adaptador-dc-barrel-jack-9v.html)
* Dos gomas elásticas
* Dos ruedas impresas en 3D
* Dos marcos impresos en 3D
* 8 pasadores impresos en 3D


### Paso 0: Comprobar las piezas impresas en 3D

Antes de empezar el montaje **comprobaremos que las piezas impresas son correctas** y que funcionan bien

#### Comprobación de los pasadores

Comprobar que los pasadores **entran correctamente por los taladros del marco**. La primera vez puede que estén un poco duros, pero las siguientes entrarán mejor

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-0-1-1.jpg)

Simplemente hay que colocar el **pasador sobre el taladro** y ejercer un poco de **presión** sobre la base hasta que entre

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-0-1-2.jpg)

* **Vídeo** en youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/IEqwJeE6vxI/0.jpg)](https://www.youtube.com/watch?v=IEqwJeE6vxI&list=PLmnz0JqIMEzU9frUClvr_U9aBCRXjrf8J)

También comprobamos que los pasadores entran bien por los **taladros de los servos**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-0-1-3.jpg)

Lo introducimos con la orientación mostrada en la foto, y luego lo sacamos

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-0-1-4.jpg)

* **Vídeo** en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/gBxggQllahU/0.jpg)](https://www.youtube.com/watch?v=gBxggQllahU&list=PLmnz0JqIMEzU9frUClvr_U9aBCRXjrf8J&index=2)

#### Comprobación de las ruedas

Comprobamos que las **ruedas encajan bien en las coronas de 4 brazos** de los servos. La primera vez conviene acoplarlas **despacio**, para que las **pestañas** no se rompan al doblarse. Las siguientes veces el proceso es más sencillo

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-0-2.jpg)

Con hacer una **ligera presión** la rueda entrará en su alojamiento, escuchándose un **clac**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-0-2-2.jpg)

* **Vídeo** en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/jwiJc1WSG0s/0.jpg)](https://www.youtube.com/watch?v=jwiJc1WSG0s&list=PLmnz0JqIMEzU9frUClvr_U9aBCRXjrf8J&index=3)

### Paso 1: Acople de un servo al marco trasero

Una vez comprobadas las piezas, empezamos con el **montaje del robot** en sí. Tomamos un servo y le colocamos **dos pasadores** por los taladros situados en el **lado contrario** a donde está **el cable**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-1-1.jpg)

Ahora le acoplaremos uno de los marcos. Es muy importante que la **flecha** que tiene el marco en uno de sus lados esté orientada **igual** que en la foto

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-1-2.jpg)

Ejerciendo presión sobre el marco, **introducimos los pasadores** por los taladros del marco. Quedará acoplaco como se muestra en la foto

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-1-3.jpg)

Y esta este es el **acoplamiento** visto desde **otro ángulo**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-1-4.jpg)

* **Vídeo** en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/LU2I2v_PYWc/0.jpg)](https://www.youtube.com/watch?v=LU2I2v_PYWc&list=PLmnz0JqIMEzU9frUClvr_U9aBCRXjrf8J&index=4)

### Paso 2: Marco trasero

Acoplamos el **otro servo** también al **marco trasero**, de la misma forma. Primero colocamos los **dos pasadores**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-2-1.jpg)

Colocamos el servo con los pasadores sobre los **taladros del marco**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-2-2.jpg)

Ejerciendo **presión sobre la base de los pasadores**, el servo queda fijado al marco

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-2-3.jpg)

Y así es como queda visto desde **arriba**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-2-4.jpg)

* **Vídeo** en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/TGS_JJocYY8/0.jpg)](https://www.youtube.com/watch?v=TGS_JJocYY8&index=5&list=PLmnz0JqIMEzU9frUClvr_U9aBCRXjrf8J)

### Paso 3: Marco delantero

Insertamos los **4 pasadores** que quedan por los taladros de los servos del lado de los **cables**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-3-1.jpg)

**Colocamos el marco** y ejercemos **presión** sobre los pasadores para acoplarlo. **¡Importante!** Colocar la **flecha** del marco mirando hacia fuera, como se indica en la foto

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-3-2.png)

Esta es la **vista frontal**. Los cables están doblado y pasan por **debajo de los servos**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-3-3.jpg)

Y se pasan por **dentro del marco trasero**. Esta es la vista inferior (observar que no hay flechas en esta parte)

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-3-4.jpg)

Así es como queda **visto por detrás**. Los cables de los servos pasan a través del **marco trasero**:

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-3-5.jpg)

Y esta es el robot visto desde **arriba**. Las **flechas** de los marcos apuntan hacia **fuera del robot**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-3-6.jpg)

* **Vídeo** en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/xpYpZiW6w0Y/0.jpg)](https://www.youtube.com/watch?v=xpYpZiW6w0Y&list=PLmnz0JqIMEzU9frUClvr_U9aBCRXjrf8J&index=6)

### Paso 4: Colocar la Icezum Alhambra

Colocaremos la **icezum alhambra** usando **dos gomas elásticas**. Lo sé, es cutre, pero funciona. Esto lo mejoraremos en la versión 0.2 del icebot :-)

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-4-1.jpg)

Primero **ponemos** la placa encima de los servos, apoyada en los marcos, con la orientación mostrada en la foto

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-4-2.jpg)

Y luego la **amarramos** a los servos mediante las **dos gomas elásticas**. Una delante y otra detrás

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-4-3.jpg)

Esta es la **vista inferior**:

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-4-4.jpg)

y esta la **trasera**:

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-4-5.jpg)

* **Vídeo** en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/V3sBroC4hSI/0.jpg)](https://www.youtube.com/watch?v=V3sBroC4hSI&index=7&list=PLmnz0JqIMEzU9frUClvr_U9aBCRXjrf8J)

### Paso 5: Colocar la pila

Para alimentar el robot usamos una **pila de 9v**, un **cable de conexión** y un **jack con una clema**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-5-1.jpg)

Primero **conectamos** el cable a la pila y a la clema-jack

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-5-2.jpg)

**Conectamos** la pila a la icezum Alhambra. La situamos en la **parte trasera** y pasamos los dos **cables de los servos** alrededor de ella, y los llevamos a la zona delantera por **debajo de las gomas**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-5-3.jpg)

Finalmente colocamos el sobrante del **cable de la pila** bajo una de las gomas, para que quede más recogido

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-5-4.jpg)

* **Vídeo** en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/L0f8J403CUc/0.jpg)](https://www.youtube.com/watch?v=L0f8J403CUc&list=PLmnz0JqIMEzU9frUClvr_U9aBCRXjrf8J&index=8)

### Paso 6: Conectar los servos

Los servos se pueden conectar a cualquier de las salidas de la Icezum Alhambra, sin embargo, nosotros los conectaremos como se indica en esta foto: el **servo derecho** en la salida **D0** y el servo **izquierdo** en **D1**

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-paso-6-2.png)

* **Vídeo** en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/8aqY2eVpmkE/0.jpg)](https://www.youtube.com/watch?v=8aqY2eVpmkE&index=9&list=PLmnz0JqIMEzU9frUClvr_U9aBCRXjrf8J)

### Paso 7: Colocar las ruedas

El último paso es colocar las **juntas tóricas** en las **ruedas**, y éstas acoplarlas a las **coronas de los servos**. **¡Con esto ya tenemos nuestro robot listo!**

* **Vídeo** en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/KSHqHx1UNz0/0.jpg)](https://www.youtube.com/watch?v=KSHqHx1UNz0&list=PLmnz0JqIMEzU9frUClvr_U9aBCRXjrf8J&index=10)

## Probando el icebot v0.1

Probaremos el icebot con un **circuito muy sencillo**, que simplemente hace que el robot se mueva hacia adelante al apretar un **pulsador externo** conectado a la entrada **D13**. Este es el circuito en **icestudio**:

![](https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-test-1.png)

El fichero se puede descargar de aquí: [Test-1-icebot-pulsador.ice](https://github.com/Obijuan/icebot/raw/master/test/Test-1-icebot-pulsador.ice)

* **Vídeo** en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/uJcKi5wiNTg/0.jpg)](https://www.youtube.com/watch?v=uJcKi5wiNTg&list=PLmnz0JqIMEzU9frUClvr_U9aBCRXjrf8J&index=11)

## Fotos

| [Album de fotos en Google](https://photos.app.goo.gl/CInDYe7F4frfayl53)  |           |
|------------|----------|
| [[https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-foto-1.jpg]]     | [[https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-foto-2.jpg]] |
| [[https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-foto-3.jpg]]     | [[https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-foto-4.jpg]] |
| [[https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-foto-5.jpg]]     | [[https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-foto-6.jpg]] |
| [[https://github.com/Obijuan/icebot/raw/master/wiki/icebot-v0.1/icebot-foto-7.jpg]]     |  |

# Autor

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Créditos y agradecimientos

* El Icebot v0.1 es un diseño derivado del [Miniskybot 0.1](http://www.iearobotics.com/wiki/index.php?title=Mini-Skybot:_Ch%C3%A1sis)

## Enlaces
* [Icebot v0.1 en Youmagine](https://www.youmagine.com/designs/icebot-v0-1)
* [Freecad](https://www.freecadweb.org/)

## Noticias
* **2018-Abril-03**: Publicada la documentación del Icesbot v0.1



