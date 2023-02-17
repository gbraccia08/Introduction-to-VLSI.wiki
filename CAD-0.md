## Documentación del proceso de intalación de las herramientas
Para el desarrollo practico del curso se utilizarán diferentes herramientas, todas de codigo libre, que permitiran hacer el diseño y simulacion de sistemas VLSI.
Entre las herramientas a utilizar e instalar se encuentran los siguientes programas:

* xcshem: para el diseño de esquemáticos
* ngspice: para la simualción de los esquemáticos
* klayout: para el diseño de la mask layout
* magic: chekeo del esquematico 

### Skywater130 
Skywater130 es una herramienta open source que proporciona un kit de diseño  que permite la creación de sistemas VLSI. Ya que se trata de un PDK de código abierto solo permite hacer chips de prueba y verificación del diseño inicial, más no se garantiza que los diesños puedan ser usados para manufacturación. Skywater130 es una colaboración entre Google y SkyWater Technology Foundry para 

Para su instalacion en el sistema operativo linux se hace uso de los siguiente comandos. Para garantizar una mejor organizacion a la hora de instalar los archivosa se debe crear una carpeta, en mi caso la nombre VLSI, donde se descargaran todos los archivos.

`git clone https://github.com/google/skywater-pdk`

`cd skywater-pdk`

`git submodule init libraries/*/latest`
`git submodule update`

`make -j$(nproc)`

`make timing -j$(nproc)`

Posteriormente se isntalan las dependencias con el siguiente comando

`sudo apt-get install m4 tcsh csh libxpm-dev libx11-dev tcl-dev tk-dev libcairo2-dev mesa-common-dev libglu1-mesa-dev libncurses-dev gcc -y`

### Magic
Magic es una herramienta de código abierto, interactiva y de integración a muy gran escala (VLSI), escrita en los años 80 en Berkeley por John Ousterhout, creador del popular lenguaje de interpretación de scripts Tcl[1]. Este programa contiene reglas de diseño geométrico, transistores, conectividad y enrutamiento y se destaca por su facilidad de uso para el diseño y simulacion de sistemas VLSI.
Magic utiliza dos ventanas: una para el texto y otra para mostrar los diseños.
Entre sus funcionalidades se encuentran:

* Utiliza reglas de diseño y estructuras de circuito simplificadas.
* Geometría "corner-stitched", en la que todos los diseños se representan como una pila de planos, y cada plano consiste enteramente en "tiles (rectángulos). Esto proporciona una implementación eficiente de estas operaciones.
* Comprobación de las reglas de diseño en tiempo real para mantener una imagen actualizada de las infracciones.
* Arado: permite el estiramiento y la compactación interactivos.
* Herramientas de enrutamiento.
* Gestor de celdas.[1]


Para su instalación se deben seguir los siguientes pasos.
Dentro de la carpeta creada previamente (VLSI) se ejecutan los siguientes comandos:
Primero se descarga el repositorio

`git clone https://github.com/RTimothyEdwards/magic.git`

Dentro del directorio de magic se ejecutan la siguientes lineas. Primero se revisan las dependencias y se configura el proceso de construcción e instalación del programa

`cd magic`

`./configure`

Despues se construyen los archivos del software en el makefile y se copia el programa, las librerías y los documentos en nuestro sistema

`sudo make`

`sudo make install`

En este momento es posible escribir "magic" en consola y se abrirá inmediatamente el programa. Sin embargo hace falta añadirle las librerías de skywater130 instaladas en el paso anterior. Para ello, en la consola se sitúa nuevamente dentro de la carpeta VLSI y se crea un nuevo directorio con el nombre "cad". 
Se recomienda ejecutar el comando `pwd` y guardar la dirección de esta carpeta ya que será útil para los siguientes pasos. 
Nuevamente situados en la carpeta VLSI se ejecutan los siguiente comandos

`git clone https://github.com/RTimothyEdwards/open_pdks`

`cd open_pdks`

`sudo ./configure --enable-sky130-pdk=/home/user/X/skywater-pdk/libraries`

--with-sky130-local-path=/home/user/X/cad

`sudo make -j$(nproc)`

`sudo make install`

Posteriormente se deben configurar los parametros para poder crear dispositivos de diseños en magic de la tecnología skywater130.
De esta manera se pueden generar rápidamente layouts de nmos, pmos, ndiff resistor, via1, via2, mcon, p diff resistor, poly resistor y algún metal, entre otros, con las opciones "Dispositivos 1" y "Dispositivos 2" que se van a agregar a magic
Para ello primero se debe ubicar el archivo sky130A.magicrc que está en la siguiente 
ubicacion
`magic -rcfile /usr/local/share/pdk/sky130A/libs.tech/magic/sky130A.magicrc`
Ahora se debe crear una nueva carpeta llamada "mag" en la misma ubicacion de VSLI y copiar el archivo sky130A.magicrc alli. Despues se debe renombrar el archivo como “magicrc”.
Una vez completado esto se ejecutan los siguientes comandos
cd ~/

`gedit .bashrc`

Esto abrira un archivo bash. Se debe ir hasta la ultima linea de codigo y debajo de esta escribir 

`alias magic_design="magic -rcfile /home/oem/Desktop/mag/magicrc"`

La ubicacion de este comando es la ubicacion donde se haya creado el directorio mag.
Ahora con el comando `source .bashrc` se guarda el archivo recién editado.

Y listo! Ahora es posible mediante el comando `magic_design` abrir magic con las librerías incluidas.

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

Despues copiamos este arxchivo en el archivo oculto .xschem

En este punto al ejecutar `xschem` ya se puede abrir.

### Ngspice
In the command box, go to “X” directory and set the following commands:
# Create a folder named ngspice

`mkdir ngspice`

`cd ngspice`

Despues se instalan las dependencias 

`sudo apt-get install libxaw7-dev libreadline-dev -y`

Se descarga el archivo tar y se extraen los archivos 

`wget https://sourceforge.net/projects/ngspice/files/ng-spice-rework/36/ngspice-36.tar.gz`

`tar -zxvf ngspice-36.tar.gz`

Ahora se va a la carpeta descragada

`cd ngspice-36`

Type in the command box the next three lines

`./configure --with-x --enable-xspice --enable-cider --with-readline=yes --enable-openmp --disable-debug CFLAGS="-m64 -O2" LDFLAGS="-m64 -s"`

`make -j8`

`sudo make install`



### Netgen
En la consola se debe ir a la carepta "VLSI" y ejecutar los siguientes comandos:

`git clone https://github.com/RTimothyEdwards/netgen`

`cd netgen/`

`./configure`

`sudo make`

`sudo make install`

Finalemnte se escribe en consola "netgen" y se comprueba que el programa abre y qued bien instalado. 