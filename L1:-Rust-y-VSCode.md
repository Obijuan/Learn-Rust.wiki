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


