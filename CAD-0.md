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
Dentro de la carpeta creada (VLSI) se ejecutan los siguientes comandos para la instalación de magic
Primero se descarga el repositorio
`git clone https://github.com/RTimothyEdwards/magic.git`
Dentro del directorio de magic se ejecutan la siguientes lineas. Primero se revisan las dependencias y se configura el proceso de construccion e instalación

`cd magic`

`./configure`

Con las dos siguientes lineas se construyen los archivos del software en el makefile y despues se copia el programa(binarios),las librerias y los documentos en el sistema
`sudo make`

`sudo make install`

En este momento es posible escribir "magic" en consola y se abrira inmediatamente el programa. Sin embargo hace falte añadirle las librerias de skywater, para ello, en la consola se situa nuevamnete dentro de la carpeta VLSI y se crea un nuevo directorio con el nombre "cad". 
Se recomienda ejecutar el comando `pwd` y guardar la direccion de esta carpeta ya que sera util para los siguientes apsos. 
Nuevamente situadios en VLSI se ejecutran los siguiente comandos


### Xschem
Dentro de la carpeta VLSI se ejecutan las siguientes lineas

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