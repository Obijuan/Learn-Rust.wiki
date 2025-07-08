🚧 Portada  

# Descripción

🚧

# Contenido

* [Instalación de Rust](#instalaci%C3%B3n-de-rust)  
  * [Instalando rustup](#instalando-rustup)  
  * [Instalando la Toolchain](#instalando-la-toolchain)  
  * [Comprobando la toolchain](#comprobando-la-toolchain)  
* [Extensiones de VSCode](#extensiones-de-vscode)  
* [Programa Hola mundo](#programa-hola-mundo)  
  * [Ejecución desde la consola](#ejecuci%C3%B3n-desde-la-consola)  
  * [Ejecución desde el VSCode](#ejecuci%C3%B3n-desde-el-vscode)  
  * [Depuración paso a paso](#depuraci%C3%B3n-paso-a-paso)  
  * [Localización del ejecutable](#localizaci%C3%B3n-del-ejecutable)  
* [Creando un proyecto nuevo](#creando-un-proyecto-nuevo)  
  * [Proyecto nuevo desde la consola](#proyecto-nuevo-desde-la-consola)  
  * [Proyecto nuevo desde vscode](#proyecto-nuevo-desde-vscode)  
* [Compilando directamente, sin Cargo](#compilando-directamente-sin-cargo)  


🚧TODO🚧

# Introducción

🚧

# Instalación de RUST

Comenzamos instalando Rust. El compilador y todas las herramientas necesarias (toolchain) se instalan a partir de un programa llamado **rustup**

## Instalando rustup

En ubuntu se puede instalar directamente con `sudo apt install rustup`

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/rust-install-01.png)  

Una vez instalado comprobamos que efectivamente está instalado, para lo que **comprobamos su versión** con `rustup --version`

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/rust-install-02.png)  

Con el comando `rustup show` obtenemos más información

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/rust-install-03.png)  

El directorio donde están los archivos de configuración es **.rustup** en el **HOME**

## Instalando la toolchain

La toolchain se instala con el comando `rustup install stable`. Hay varias toolchains disponibles, pero nos quedamos con la **estable**. 

Esto es lo que me gusta de Rust: que es auto-contenido. En cada sistema operativo se instala el ejecutable **rustup** y luego él solito se auto-instala TODAS las herramientas necesarias. Es una gran comodidad, y simplifica todo un montón. Ahí es donde se nota que **Rust** es un lenguaje moderno

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/rust-install-04.png)  

## Comprobando la toolchain

Si ahora volvemos a ejecutar `rustup show` nos aparece la versión del compilador de rust, que en este caso es la **1.88**

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/rust-install-05.png)  

Comprobamos la versión invocando directamente de las herramientas que vamos a utilizar, con los comandos `rustc --version` y `cargo --version`

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/rust-install-06.png)  

# Extensiones de VSCode

Para trabajar con Rust desde VSCode instalamos estas dos extensiones:

* [Rust Analyzer](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer). Es la extensión principal. Permite resaltado de sintáxis, autocompletado, documentación y ejecución de programas

* [CodeLLDB](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb). Permite **depurar** paso a paso los programas de Rust

Una vez instaladas lo podemos comprobar, desde las extensiones, buscamos `rust` y las dos extensiones que nos aparecen son las que necesitamos

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/vscode-ext-01.png)      

# Programa Hola mundo

Vamos a partir de un ejemplo **Hola mundo** que simplemente imprime unos mensajes en la pantalla. Este es el código:

```rust
fn main() {
    println!("Hola mundo!");
    println!("Probando...");
    println!("══════════════════════════════");
    println!("Mensaje 1");
    println!("━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━");
    println!("Mensaje 2");
    println!("──────────────────────────────");
}
```

Abrimos desde el VSCode el repositorio donde están estos ejemplo: [Learn Rust](https://github.com/Obijuan/Learn-Rust), y navegamos hacia el ejemplo `hello-world-01` que se encuentra en la carpeta **wiki/L1/Examples/hello-world-01**. Abrimos el fichero **main.rs** de ese directorio

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/hello-world-01.png)  

Vemos que el fichero se muestra con **resaltado de sintáxis**. Sin embargo, la extensión no nos permite ejecutar el programa por la estructura de los directorio que hemos creado. En la parte inferior vemos que aparece un mensaje en rojo, indicando que **rust-analycer** ha fallado

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/hello-world-02.png)  

En los siguientes apartados veremos cómo solucionarlo

## Ejecución desde la consola

La ejecución del programa desde la consola del VSCode se hace sin problemas. Señalamos el directorio **hello-world-01**, abrimos un terminal integrado y ejecutamos el comando `cargo run`:

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/hello-world-03.png)  

En el terminal vemos los mensajes impresos

## Ejecución desde el VSCode

Para **ejecutar** y **depurar** los programas desde el VSCode, abrimos una **ventana nueva del VSCode** y en ella sólo abrimos el directorio del ejemplo a probar (y NO el proyecto completo). En nuestro caso abrimos el directorio **hello-world-01**

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/hello-world-04.png)  

Ahora sí que vemos que la extensión funciona correctamente. Ya no aparece el mensaje rojo en la parte inferior, y se muestran las opciones **Run** y **Debug** en la parte superior del código

Para ejecutar el código no hay más que apretar **Run**. Se nos abre el terminal automáticamente y se ejecuta el código

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/hello-world-05.png)  

En esta **animación** lo vemos en acción:

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/hello-world-06.gif)  

## Depuración paso a paso

Para ejecutar el programa paso a paso primero establecemos un **punto de ruptura** y luego pinchamos en **Debug**

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/hello-world-08.png)  

Se ejecuta el programa hasta el punto de ruptura, donde se para. En la consola vemos los mensajes que hay hasta el momento:

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/hello-world-09.png)  

Ahora seguimos ejecutando paso a paso, viendo cómo se ejecutan las instrucciones:

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/hello-world-10.png)  

En cualquier momento podemos pulsar el botón de **continuar** para reanudar la ejecución y terminar
En esta **animación** se muestra el proceso completo

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/hello-world-07.gif)  

## Localización del ejecutable

Cuando ejecutamos el programa, bien desde la consola o bien desde el VSCode, el fichero ejecutable queda almacenado en el directorio **target/debug**

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/hello-world-11.png)  

Este fichero ejecutable también se puede ver directametne desde la consola integrada del VSCode

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/hello-world-12.png)  

# Creando un proyecto nuevo

Normalmente los proyectos de rust incluyen bibliotecas (conocidas como **crates**) y múltiples ficheros Todo esto se mete dentro de un proyecto con una estructura fija. Mediante el comando `cargo new` se crea automáticamente este árbol de directorios, y se queda todo listo para empezar

Es una herramienta **independiente** de VSCode, que se ejecuta en la **línea de comnados**

## Proyecto nuevo desde la consola

Primero vamos a crear el proyecto **test-01** desde la consola. Nos vamos al directorio donde albergar este proyecto, que lo llamamos por ejemplo `test`. Dentro de ese directorio ejecutamos `cargo new test-01`

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/project-01.png)  

Se nos crea la estructura de directorios y ficheros de un **proyecto "Hola mundo"**. Lo podemos ver con el comando `tree`

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/project-02.png)  

El **directorio principal** (o home) de la aplicación es el nombre que le hemos dado al proyecto: **test-01**. Dentro de este home encontramos el fichero **Cargo.toml** que se usa para establecer la configuración del proyecto: nombre, versión, dependencias... Es similar al `package.json` de Nodejs

Las fuentes se encuentran en `src`, donde el programa principal tiene que estar en el fichero `main.rs`

El proceso de crear un proyecto nuevo y compilarlo es **extremadamente rápido**. Ejecutamos `cargo new`, entramos en el directorio del proyecto y ejecutamos con `cargo run`:

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/project-03.png)  

## Proyecto nuevo desde VSCode

Desde el VSCode no se pueden crear proyectos nuevos gráficamente, sino que hay que abrir un **terminal integrado** y usar `cargo new` como en el apartado anterior. Vamos a crear el mismo proyecto `test-01` desde el repositorio de este tutorial. Una vez creado editamos el fichero `main.rs`:

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/project-vscode-01.png)  

Como no tenemos abierto el VSCode desde el directorio home de la aplicación (directorio test-01), el plugin no funciona, y no podemos ejecutar desde el VSCode (como hemos visto en las secciones anteriores)

Pero si lo abrimos en otra ventana de VSCode, entonces no hay problema, y lo podemos ejecutar:

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/project-vscode-02.png)  

# Compilando directamente, sin Cargo

A veces nos puede interesar compilar directamente un fichero rust, sin usar cargo ni tener una estructura de directorios, igual que hacemos con el GCC. Esto es muy útil sobre todo cuando se está empezando, para hacer pruebas sencillas

Para compilar basta ir al directorio donde está el fichero `.rs` y ejecutar el compilador de rust: `rustc`

![](https://github.com/Obijuan/Learn-Rust/blob/main/wiki/L1/rustc-01.png)  

En este ejemplo estamos editando el fichero `prueba-01.rs`, que no es más que un "Hola mundo". Abrimos un terminal integrado en ese directorio y ejecutamos `rustc prueba-01.rs`. Se ejecuta el compilador y se genera el ejecutable "prueba-01" en el mismo directorio. Lo ejecutamos y ¡Listo!. Es muy muy rápido...

🚧 TODO 🚧



