# Lista enlazada
En el caso de TEC-File-System, la lista enlazada simple es de gran ayuda. Esta se utiliza para ayudar a la verificación por paridad en caso de error. La lista enlazada se encarga de almacenar algunos vectores de bytes que luego serán utilizados en el proceso de reconstrucción de un archivo en caso de pérdida por error al igual que se utiliza para la particion de los archivos y poder enviar el archivo partido a los disk nodes.

# Vectores de C++
Los vectores proporcionados por el lenguaje de C++ también son de gran ayuda. Estos son utilizados a la hora de generar las particiones de los bytes de un archivo y poder manejarlos con facilidad. 