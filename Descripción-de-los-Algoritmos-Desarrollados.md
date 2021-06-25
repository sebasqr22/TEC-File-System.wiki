## Se desarrollo un algoritmo para la particion de los libros ingresados al RAID que funciona de la siguiente manera:

Cuando el usuario presiona el boton de partir todos los libros en la carpeta, el codigo se encarga de verificar y abrir todos los archivos que existen en esa carpeta y enviarlos a controller node para que este los parta y distribuya dentro de los discos del RAID como si fueran diferentes bloques de memoria al igual que hacer el calculo de paridad del archivo en caso de perdida de un disco, el TECFS-Disk se encarga de verificar que el archivo que se quiere introducir al RAID no sobrepase un limite de peso. 

```c++
LinkedList<vector<byte>> splitFile(string file) {
    ifstream toSplit;
    int counter = 0, partSize = 0;
    string content;
    LinkedList<vector<byte>> book;
    toSplit.open(file);

    for (int i=0; toSplit.eof() != true; i++) {
        content += toSplit.get();
        counter++;
    }
    content.pop_back();
    partSize = counter / 3;
    int start = 0, end = partSize;

    vector<byte> parityVector = calculateParity(book.getElement(0)->getData(), book.getElement(1)->getData(), book.getElement(2)->getData());
    book.insertAtEnd(parityVector);
```

## Se desarrollo un algoritmo para la composicion de los archivos encontrados en los diferentes discos del RAID que funciona de la siguiente manera:

El usuario ingresa palabras clave del titulo del libro y presiona en el boton de buscar, el codigo se encarga de buscar en todos los discos y bloques del disco archivos que contengan esa palabra clave y retorna una lista de los mismos, luego se saca la informacion de todas las partes del libro original, en caso de que falte una parte el codigo se encarga de recuperarla haciendo XOR de los bits encontrados, y se crea un archivo con el titulo del libro y la informacion completa del mismo.

```c++
vector<string> openBooks(string name) {
    for (int j=0; j < 20; j++) {
        for (int i=0; i < 4; i++) {
            string route = "./RAID/disk" + to_string(i) + "/bloque" + to_string(j) + "/";
            if ((dir = opendir(route.c_str())) != nullptr) {
                while ((diread = readdir(dir)) != nullptr) {
                    string fname = diread->d_name;
                    string line, content;
                    if (fname.find(name) != string::npos) {
                        ifstream is(route + fname);
                        if (is.is_open()) {
                            while (getline(is, line)) {
                                content += line;
                            }
                        }
                        is.close();
                        bookParts.push_back(content);
                        bookPartsName.push_back(fname);
                        cout << "found book: " << fname << " in " << route << endl;
                        //cout << "contents: " << content << endl;
                    }
                }
            }
        }
    }
}
```

```c++
string joinBookParts(string part1, string part2, string part3) {
    string book = string(vector1.begin(), vector1.end());
    return book;
}
```
```c++
string recoverData(string partAStr, string partBStr, string parityString) {
    vector<byte> recoveredVector;
    string recovered(recoveredVector.begin(), recoveredVector.end());
    return recovered;
```

## Se desarrollo un algoritmo encargado de encontrar el tamaño de cada uno de los nodos de disco que pertenecen al raid que funciona de la siguiente manera:

El codigo se encarga de abrir todos los nodos del disco, todos los bloques de memoria y sumar el tamaño de los archivos encontrados en el directorio

```c++
       void DiskNodeSize(vector<string> diskNodes){
            DIR * dir; struct dirent *diread;
            for (string diskNode : diskNodes){ 
                vector<string> files;
                string directory = "./RAID/" + diskNode;
                cout << "Directorio: " << directory << endl;
                if ((dir = opendir(directory.c_str())) != nullptr){
                    while ((diread = readdir(dir)) != nullptr){
                        if (string(diread->d_name).find(".txt") != string::npos)
                            files.push_back(diread->d_name);
                    }
                    closedir(dir);
                }
                int a = 0;
                for (auto file : files){
                    cout << "file name: " << file << endl; 
                    a += FileSize(directory + "/" + string(file));
                }
                cout << "Total Size: " << a << endl;
            }
        }
```

## Se desarrollo un algoritmo de Huffman que se utiliza de la siguiente manera:

El algoritmo de Huffman es utilizado para comprimir los mensajes enviados entre las aplicaciones y que este sea visto de una manera mas sencilla por parte del receptor del mensaje comprimido

Tambien el algoritmo es utilizado para descomprimir el mensaje recibido y poder saber que fue lo que se comunico a través de este mensaje comprimido