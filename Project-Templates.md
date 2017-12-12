# Creación de Project Templates con SideWaffle

El SDK de Visual Studio (necesita ser instalado cuando se instala VS) incluye templates de proyecto para crear un proyecto customizado. Crear e instalar nuestros propios templates es una característica experimental hasta este punto (12 Dec 2017). Se puede intentar la experiencia de crear templates si tenemos el Visual Studio 2017 y su SDK, los templates no son complicados de crear.

Para crear un template de un proyecto existente, necesitamos agregar un nuevo archivo que estará dentro de la carpeta _.template.config\template.config_ (_template.json_ para el caso de dot net new). Debemos poner el folder _.template.config_ en la ruta de los archivos que deberían convertirse en el template. 

La extensión de Visual Studio SideWaffle Template Creator (http://sidewaffle.com/) nos permite agregar Snippets, Project e Item Templates a Visual Studio, además también nos permite crear nuestros propios Project Templates customizados de manera sencilla para “dotnet new” y Visual Studio. SideWaffle es creada por la comunidad y gente de Microsoft.

Una vez instalada la extensión de SideWaffle en Visual Studio, para crear un Template Project a partir de un proyecto existente realizamos los siguientes pasos:

1.	Dar clic derecho al proyecto que vamos a utilizar como template y seleccionamos la opción “Create Template…”

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/1.png|alt=imagen1]]

Esta acción nos desplegará una caja de dialogo para configurar el archivo _template.json_ y el archivo _.template.config_ como en el siguiente ejemplo:

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/2.png|alt=imagen2]]

La siguiente acción creará el folder _.template.config_ y agregara el archivo llamado _template.config_ a él (también agrega _template.json_). Este folder no se añadirá al proyecto pero existirá en el disco en la ruta del directorio del proyecto:

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/3.png|alt=imagen3]]

El siguiente es el archivo _template.config_ generado:

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/4.png|alt=imagen4]]

2.	Modificar los datos que necesitamos en el archivo _template.config_ particularmente poner atención en el parámetro SideWaffleNewProjNode que tendrá la ruta del nodo en donde aparecerá el template al momento de crear un nuevo proyecto en Visual Studio.

3.	Lo siguiente es hacer “Unload” al proyecto de la solución para editar el archivo .csproj y agregar el comentario (`<!--/-:cdn -->`) para evitar un bug en VS 2017.

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/5.png|alt=imagen5]]
 
[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/6.png|alt=imagen6]]

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/7.png|alt=imagen7]]

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/8.png|alt=imagen8]]

4.	Agregamos el proyecto Template Pack a la solución vía clic derecho a la solución, nuevo proyecto, esto nos creará un nuevo proyecto VSIX en la solución (OJO: si no se puede crear el proyecto es posible que el Visual Studio le falte el Visual Studio SDK que nos permite abrir proyectos VSIX):

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/9.png|alt=imagen9]]

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/10.png|alt=imagen10]]

5.	Editar el archivo _source.etension.vsixmanifest_ del nuevo proyecto VSIX que contiene el manifiesto para los datos de la extensión del template en Visual Studio:

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/11.png|alt=imagen11]]

6.	Establecer como proyecto de inicio el nuevo proyecto Pack VSIX.
7.	Al correr la solución nos abrirá una instancia experimental de Visual Studio con la que podremos probar la creación de nuevos proyectos con el nuevo template:

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/12.png|alt=imagen12]]

Para instalar el nuevo Project Template, necesitamos cambiar a “Release” las opciones de compilación, compilamos la solución y en la carpeta bin/Release tendremos el archivo .vsix que podremos instalar en una instancia de VS 2017.

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/13.png|alt=imagen13]]

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/14.png|alt=imagen14]]

8.	Si queremos desinstalar el Project Template del Visual Studio, abrimos las extensiones y actualizaciones de Visual Studio y desinstalamos la extensión del template:

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/15.png|alt=imagen15]]

[[https://github.com/artchess/wikiimages/blob/master/Project%20Templates/16.png|alt=imagen16]]

9.	En las siguientes ligas hay más información acerca de SideWaffle y Project Templates
* Página de SideWaffle [http://sidewaffle.com/ ](http://sidewaffle.com/ )
* Crear template con “dot net new” [https://blogs.msdn.microsoft.com/dotnet/2017/04/02/how-to-create-your-own-templates-for-dotnet-new/](https://blogs.msdn.microsoft.com/dotnet/2017/04/02/how-to-create-your-own-templates-for-dotnet-new/)
* Template Engine (wiki) [https://github.com/dotnet/templating/wiki](https://github.com/dotnet/templating/wiki)
* Template Engine (Repositorio) [https://github.com/dotnet/templating/](https://github.com/dotnet/templating/)
* Template Engine (Ejemplos) [https://github.com/dotnet/dotnet-template-samples](https://github.com/dotnet/dotnet-template-samples)
* Documentación de Microsoft para crear custom projects e ítem templates [https://docs.microsoft.com/en-us/visualstudio/extensibility/creating-custom-project-and-item-templates](https://docs.microsoft.com/en-us/visualstudio/extensibility/creating-custom-project-and-item-templates) 
* Este tutorial está basado y adaptado y extendido al español del siguiente video de Sayed Ibrahim Hashimi [@sayedihashimi](https://twitter.com/sayedihashimi) [https://www.youtube.com/watch?v=g6az_N95dVM](https://www.youtube.com/watch?v=g6az_N95dVM) 
