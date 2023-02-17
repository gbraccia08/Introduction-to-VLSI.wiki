## Documentación del proceso de instalación de las herramientas
Para el desarrollo practico del curso se utilizarán diferentes herramientas, todas de código libre, que permitirán hacer el diseño y simulación de sistemas VLSI.
A continuación se describe cada herramienta, sus utilidades y funciones y se explica el proceso de instalacion de cada una. 

### Skywater130 
Skywater130 es una herramienta open source que proporciona un kit de diseño  que permite la creación de sistemas VLSI. Ya que se trata de un PDK de código abierto solo permite hacer chips de prueba y verificación del diseño inicial, más no se garantiza que los diesños puedan ser usados para manufacturación.[1]

Para su instalación en el sistema operativo linux se hace uso de los siguiente comandos. Para garantizar una mejor organizacion a la hora de instalar los archivos se debe crear una carpeta, en mi caso la nombre VLSI, donde se descargaran todos los archivos.

`git clone https://github.com/google/skywater-pdk`

`cd skywater-pdk`

`git submodule init libraries/*/latest`
`git submodule update`

`make -j$(nproc)`

`make timing -j$(nproc)`

Posteriormente se instalan las dependencias con el siguiente comando

`sudo apt-get install m4 tcsh csh libxpm-dev libx11-dev tcl-dev tk-dev libcairo2-dev mesa-common-dev libglu1-mesa-dev libncurses-dev gcc -y`

### Magic
Magic es una herramienta de código abierto, interactiva y de integración a muy gran escala (VLSI), escrita en los años 80 en Berkeley por John Ousterhout, creador del popular lenguaje de interpretación de scripts Tcl [2]. Este programa contiene reglas de diseño geométrico, transistores, conectividad y enrutamiento y se destaca por su facilidad de uso para el diseño y simulación de sistemas VLSI.

Magic utiliza dos ventanas: una para el texto y otra para mostrar los diseños.
Entre sus funcionalidades se encuentran:

* Utiliza reglas de diseño y estructuras de circuito simplificadas.
* Geometría "corner-stitched", en la que todos los diseños se representan como una pila de planos, y cada plano consiste enteramente en "tiles (rectángulos). Esto proporciona una implementación eficiente de estas operaciones.
* Comprobación de las reglas de diseño en tiempo real para mantener una imagen actualizada de las infracciones.
* Arado: permite el estiramiento y la compactación interactivos.
* Herramientas de enrutamiento.
* Gestor de celdas.[2]


Para su instalación se deben seguir los siguientes pasos.
Dentro de la carpeta creada previamente (VLSI) se ejecutan los siguientes comandos:
Primero se descarga el repositorio

`git clone https://github.com/RTimothyEdwards/magic.git`

Dentro del directorio de magic se ejecutan la siguientes líneas. Primero se revisan las dependencias y se configura el proceso de construcción e instalación del programa

`cd magic`

`./configure`

Después se construyen los archivos del software en el makefile y se copia el programa, las librerías y los documentos en nuestro sistema

`sudo make`


`sudo make install`

En este momento es posible escribir "magic" en consola y se abrirá inmediatamente el programa.
![magic](https://user-images.githubusercontent.com/53229114/219759132-4c9a2ba7-e13e-494e-afec-1bafb45ac44f.png)

 Sin embargo hace falta añadirle las librerías de skywater130 instaladas en el paso anterior. Para ello, en la consola se sitúa nuevamente dentro de la carpeta VLSI y se crea un nuevo directorio con el nombre "cad". 
Se recomienda ejecutar el comando `pwd` y guardar la dirección de esta carpeta ya que será útil para los siguientes pasos. (en mi caso la ubicacion es /home/oem/Desktop/VLSI/cad)

Nuevamente situados en la carpeta VLSI se ejecutan los siguiente comandos

`git clone https://github.com/RTimothyEdwards/open_pdks`

`cd open_pdks`

`sudo ./configure --enable-sky130-pdk=/home/user/X/skywater-pdk/libraries`

--donde sky130-pdk=/home/user/X/skywater-pdk/libraries corresponde a la ubicación de la carpeta cad (home/oem/Desktop/VLSI/cad). 

`sudo make -j$(nproc)`

`sudo make install`

Posteriormente se deben configurar los parámetros para poder crear dispositivos de diseños en magic de la tecnología skywater130.
De esta manera se pueden generar rápidamente layouts de nmos, pmos, ndiff resistor, via1, via2, mcon, p diff resistor, poly resistor y algún metal, entre otros, con las opciones "Dispositivos 1" y "Dispositivos 2" que se van a agregar a magic
Para ello primero se debe ubicar el archivo sky130A.magicrc que está en la siguiente ubicación
`magic -rcfile /usr/local/share/pdk/sky130A/libs.tech/magic/sky130A.magicrc`
Ahora se debe crear una nueva carpeta llamada "mag" en la misma ubicación de VSLI y copiar el archivo sky130A.magicrc allí. 

`cd Desktop`

`mkdir mag`
 
`cp /usr/local/share/pdk/sky130A/libs.tech/magic/sky130A.magicrc /home/oem/Desktop/mag/sky130A.magicrc`

Después se debe renombrar el archivo como “magicrc”.

`mv magicrc.magicrc magicrc`

Una vez completado esto se ejecutan los siguientes comandos

`cd ~/`

`gedit .bashrc`

Esto abrirá un archivo bash. Se debe ir hasta la ultima linea de código y debajo de esta escribir 

`alias magic_design="magic -rcfile /home/oem/Desktop/mag/magicrc"`

La ubicacion de este comando es la ubicacion donde se haya creado el directorio mag.
Ahora con el comando `source .bashrc` se guarda el archivo recién editado.

Y listo! Ahora es posible mediante el comando `magic_design` abrir magic con las librerías incluidas (device 1 y 2)

![Captura de pantalla de 2023-02-17 13-56-59](https://user-images.githubusercontent.com/53229114/219760925-7e2aac96-3f61-4f85-9014-e665f9051fac.png)


### Xschem
Dentro de la carpeta VLSI se ejecutan las siguientes líneas

`wget http://repo.hu/projects/xschem/releases/xschem-3.0.0.tar.gz`

`sudo apt install libx11-xcb-dev flex bison -y`

`tar -xvzf xschem-3.0.0.tar.gz`

`cd xschem-3.0.0`

`./configure`

`make`

`sudo make install`

Sin mebargo una vez mas hace falta añadirle las librerias de skywater. Para ello primero se debe ubicar el archivo "xschemre" que por defecto esta en el siguiente path
/usr/local/share/pdk/sky130A/libs.tech/xschem

Después copiamos este archivo en el archivo oculto .xschem

En este punto al ejecutar `xschem` ya se puede abrir como se muestra a continuación 

![Captura de pantalla de 2023-02-17 14-19-36](https://user-images.githubusercontent.com/53229114/219767011-a9a33b33-097f-44be-b8ed-7fbf4ee150d2.png)

### Ngspice
Ngspice es un simulador de código abierto para circuitos eléctricos y electrónicos. Los circuitos que permite simular pueden estar compuestos de JFET, transistores bipolares y MOS, elementos pasivos como R, L o C, diodos, líneas de transmisión y otros dispositivos, todos ellos interconectados en una lista de red. Además permite simular circuitos digitales, con compuertas simples a circuitos complejos.
Ngspice cuenta con una amplia librería de modelos de elementos activos, pasivos, analógicos y digitales. Permite al usuario añadir sus circuitos como un netlist, y después de la simulación se obtienen gráficos de corrientes, tensiones y otras magnitudes eléctricas, que se pueden guardar en un archivo de datos. [3]

Para su instalación nuevamente en la consola nos ubicamos en la carpeta VLSI y se ejecutan los siguientes comandos:

Primero se crea una carpeta llamada ngspice

`mkdir ngspice`

`cd ngspice`

Después se instalan las dependencias 

`sudo apt-get install libxaw7-dev libreadline-dev -y`

Se descarga el archivo tar y se extraen los archivos (en la guía original se propone descargar el ngspice-36, sin embargo esto produce un error ya que esta versión no existe más. En esta documentación se corrige el enlace y se descarga la versión 39)

`wget https://sourceforge.net/projects/ngspice/files/ng-spice-rework/39/ngspice-39.tar.gz`

`tar -zxvf ngspice-39.tar.gz`

Ahora se va a la carpeta descargada

`cd ngspice-39`

Y se ejecutan estan 3 lineas

`./configure --with-x --enable-xspice --enable-cider --with-readline=yes --enable-openmp --disable-debug CFLAGS="-m64 -O2" LDFLAGS="-m64 -s"`

`make -j8`

`sudo make install`

Para verificar que quedo correctamente instalada la herramienta se debe escribir "ngspice" dentro de la carpeta VLSI y asi se debe ver

![spice](https://user-images.githubusercontent.com/53229114/219784865-d2269ac3-24f2-4d13-888f-858e7850e3f1.png)

Por ultimo, para ver el sgspice funcionando con algunos ejemplos se puede ir a la siguiente ubicación
`/X/ngspice/ngspice-36/examples/soi/`
y alli ejectura la siguiente linea
“ngspice inv_dc.sp”
Se verán algunos ejemplos 
![example](https://user-images.githubusercontent.com/53229114/219785601-98c36200-6422-4fc9-8603-038a284420a7.png)

### Netgen
En la consola se debe ir a la carpeta "VLSI" y ejecutar los siguientes comandos:

`git clone https://github.com/RTimothyEdwards/netgen`

`cd netgen/`

`./configure`

`sudo make`

`sudo make install`

Finalmente se escribe en consola "netgen" y se comprueba que el programa abre y quedó bien instalado. 

![netgen](https://user-images.githubusercontent.com/53229114/219767255-9879a208-d111-41ac-9a6e-d9e4cf296187.png)

## Bibliografía 
[1] https://github.com/google/skywater-pdk

[2] https://www.linuxlinks.com/magic/

[3] https://ngspice.sourceforge.io