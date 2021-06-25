TEC-File-System es un proyecto desarollado en el lenguaje C++. Su implementación consiste en una simulación de la estructura de una base de datos de SQL. Se implementó un sistema de archivos que simula la acción de un disco en el cual existe una serie de nodos que contienen bloques de memoria. 

El usuario podrá almacenar archivos de texto (.txt) en el raid implementado. El programa se comunicará con una aplicación llamada "Controller Node", la cual se encarga de verificar que la cada nodo del disco siempre tenga el mismo tamaño. Estos archivos de texto se almacenarán en los nodos del disco, utilizando el RAID 5, el cuál tiene aceptación a fallos y permite reconstruir un archivo utilizando el XOR. 

# Disk Nodes

Los nodos de disco se encargan de almacenar los datos del cliente, tambien en cada nodo de disco se manejara un TECFS-Disk el cual se configura por medio de un archivo XML que contiene el IP, puerto, path. En estos nodos se guardaran los libros y el metadata

# Controller Node

El controller node debe encargarse de la gestion del almacenamiento y lectura de los libros que forman parte del RAID, tal como lo es el gestionamiento de la distribuicion de los libros en el RAID, el calculo de la paridad para tolerancia de fallos y obtener informacion sobre los libros

# Aplicacion de prueba

Esta aplicacion contendra lo que es el ceROBOT que se encarga de almacenar libros en el raid tomando como parametro una carpeto que contenga libros, tambien contiene el ceSEARCH que se encarga de buscar libros en el raid y si se encuentra un fallo esta procede a arreglar la informacion.