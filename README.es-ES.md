

# Usar-Graphics.h-en-Atom-CodeBlocks-y-DevC-
*Cómo usar graphics.h en los últimos IDE's &amp; editores 2018*

### Siga los pasos para CODE::BLOCKS :-

1. Clone los archivos de este repositorio. Y descargue el [Code::Blocks](http://sourceforge.net/projects/codeblocks/files/Binaries/17.12/Windows/codeblocks-17.12mingw-setup.exe). 
2. Ahora copie los archivos de cabecera __*graphics.h*__ y __*winbgim.h*__ en el directorio ```C:\Program Files\CodeBlocks\MinGW\include```.
3. Ahora copie el archivo de biblioteca __*libbgi.a*__ en el directorio ```C:\Program Files\CodeBlocks\MinGW\lib```. 
> ```Nota:``` Es posible que su instalación de codeblocks esté en otra carpeta como **Program Files(x86)**; por defecto codeblocks se instala en este directorio. Por lo tanto, busque su ruta correspondiente.
4. Ahora abra su codeblocks y vaya a ```Settings > Compiler Settings > Linker Settings```. Haga clic en ```Add``` para **enlazar bibliotecas** y busque su archivo de biblioteca __*libbgi.a*__; debería ser como ```C:\Program Files\CodeBlocks\MinGW\lib\libbgi.a```.
5. En Linker Settings pegue estos enlazadores en __*Other linker options*__.

        -lbgi
        -lgdi32
        -lcomdlg32
        -luuid
        -loleaut32
        -lole32
6. ¡Felicidades! :tada: :metal: Ahora ejecute cualquier programa gráfico. Recuerde que su programa debe tener la extensión __*nombre_del_archivo*__.```cpp```. Porque ```C``` no soporta *sstream*.

>Para **Dev C++** debe hacer lo mismo hasta el paso del __*Linker*__. Necesita agregar los enlazadores al proyecto, simplemente pegue los enlazadores en ```Project Options > Parameters > Linkers```. __O__ Puede hacerlo para cada proyecto pegándolos en ```Tools > Compiler Options > General > in second textbox```

### Siga los pasos para Atom :-
1. Clone los archivos de este repositorio. Y descargue [Atom](https://atom.io/).
2. Descargue el compilador GCC [MinGW](https://sourceforge.net/projects/mingw/). E instálelo. Marque todas las opciones para la instalación.
3. Establezca la ruta para el compilador. Vaya a ```Control Panel > System > Advanced System Settings > Environment   Variables > Path > Edit > New > pegue C:\MinGW\bin```
4. Ahora abra Atom e instale un paquete ```gpp-compiler``` desde __*presione (ctrl + coma) abrirá la configuración > Install*__.
5. Después de eso, pegue esos enlazadores, vaya a ```Open settings > Packages > Settings of gpp-compiler package > C++ Compiler Options```.
6. ¡Listo! Cree un nuevo archivo y presione *f5* para ejecutar el programa.

# Gráficos en Linux Ubuntu/Mint/Fedora
1. Primero descargue el archivo binario adecuado, según su sistema operativo Linux
La versión actual de SDL_bgi es  **2.2.3**. Para compilarlo desde el código fuente, necesitará un compilador (gcc o  [clang](http://clang.llvm.org/) son adecuados), make, y SDL2. En distribuciones Debian y similares a Ubuntu, necesitará el paquete 'libsdl2-dev' y sus dependencias.

La compilación ha sido probada en GNU/Linux Mint 18.*, Fedora 26, Windows ([MSYS2](https://www.msys2.org/)  + mingw-w64,  [Code::Blocks](http://codeblocks.org/),  [Dev-C++](http://orwelldevcpp.blogspot.com/)  ), y Mac OS X Yosemite.

-   Código fuente:  [SDL_bgi-2.2.3.tar.gz](https://sourceforge.net/projects/libxbgi/files/SDL_bgi-2.2.3.tar.gz)
-   Paquete RPM de fuente:  [SDL_bgi-2.2.3-1.src.rpm](https://sourceforge.net/projects/libxbgi/files/SDL_bgi-2.2.3-1.src.rpm)
-   Paquete RPM binario de 64 bits (Fedora):  [SDL_bgi-2.2.3-1.x86_64.rpm](https://sourceforge.net/projects/libxbgi/files/SDL_bgi-2.2.3-1.x86_64.rpm)
-   Paquete DEB binario de 64 bits, para distribuciones Linux similares a Debian:  [sdl_bgi_2.2.3-1_amd64.deb](https://sourceforge.net/projects/libxbgi/files/sdl_bgi_2.2.3-1_amd64.deb)
-   Binarios para Windows (MSYS2 + mingw-w64, CodeBlocks, Dev-C++):  
    [SDL_bgi-2.2.3-win.zip](https://sourceforge.net/projects/libxbgi/files/SDL_bgi-2.2.3-win.zip)
-   Código fuente de versiones anteriores:  
    [SDL_bgi-2.2.2.tar.gz](https://sourceforge.net/projects/libxbgi/files/SDL_bgi-2.2.2.tar.gz)  
    [SDL_bgi-1.0.1.tar.gz](https://sourceforge.net/projects/libxbgi/files/SDL_bgi-1.0.1.tar.gz)
    
2. Para compilar un programa que use SDL_bgi, asegúrese de que incluya el archivo de cabecera 'graphics.h'. Luego:

    ```gcc -o program program.c -lSDL_bgi -lSDL2```
3. Si desea integrar esto con sus editores favoritos, simplemente agregue los enlazadores. 

    ```-lSDL_bgi```
    ```-lSDL2```
