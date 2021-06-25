# Lista enlazada
En el caso de TEC-File-System, la lista enlazada simple es de gran ayuda. Esta se utiliza para ayudar a la verificación por paridad en caso de error. La lista enlazada se encarga de almacenar algunos vectores de bytes que luego serán utilizados en el proceso de reconstrucción de un archivo en caso de pérdida por error al igual que se utiliza para la particion de los archivos y poder enviar el archivo partido a los disk nodes.

```c++
class LinkedList {
private:
    Node<T> *first;
    int size;

public:
    LinkedList(){
        first = nullptr;
        size = 0;
    }
```

```c++
template <class T>
class Node {
private:
    T data;
    Node<T> *next;

public:
    Node(T data) {
        Node::data = data;
        next = nullptr;
    }
```

# Vectores de C++
Los vectores proporcionados por el lenguaje de C++ también son de gran ayuda. Estos son utilizados a la hora de generar las particiones de los bytes de un archivo y poder manejarlos con facilidad como en el caso de añadirlos y accesarlos a la lista enlazada en el proceso de la particion del archivo. 

```c++
#include <vector>
vector<byte> partA;
vector<string> partAStr;
```