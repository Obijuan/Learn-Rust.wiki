# LOG

## 2022-Jan-27

* [Libro: The Rust programming language](https://doc.rust-lang.org/book/)  

### Instalación

* https://doc.rust-lang.org/book/ch01-01-installation.html

El instalador de Rust es `rustup`

Los ejecutables se instalan en `~/.cargo/bin`. El path se ha modificado para que se ejecuten

Para comprobar que está instalado todo ok, hay que ejecutar este comando:

```
obijuan@Hoth:~/Develop/Rust-learn$ rustc --version
rustc 1.58.1 (db9d1b20b 2022-01-20)
```

La documentación de Rust se puede leer off-line con este comando:

```
rustup doc
```

Escribimos el hola mundo en el fichero `main.rs`:

```rust
fn main() {
    println!("Hello world!");
}
```

Para obtener el ejecutable tecleamos:

```
rustc main.rs 
```

Esto genera el fichero ejecutable `main`

En rust, los elmeentos que acaban en ! significa que son **macros**. Por tanto `println!` es una macro, NO una función

El gestor de paquetes de Rust es Cargo. Así se puede comprobar que está instalado:

```
$ cargo --version
cargo 1.58.0 (f01b232bc 2022-01-19)
```

El proyecto de prueba se genera así:

```
cargo new hello_cargo
```

Crea el directorio src con las fuentes del hola mundo, el fichero cargo.toml (Tom's obvious minimal Language) y el directorio target que se mete en el .gitignore

Los paquetes de código, en Rust, se llaman **crates**

Para compilar el ejemplo hacemos lo siguiente:

```
obijuan@Hoth:~/Develop/Rust-learn/hello_cargo$ cargo build
   Compiling hello_cargo v0.1.0 (/home/obijuan/Develop/Rust-learn/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 0.27s
obijuan@Hoth:~/Develop/Rust-learn/hello_cargo$
```

El ejecutable está generado en target/debug/hello-cargo

Sin embargo es mejor hacerlo todo en uno (compilación y ejecución)

```
obijuan@Hoth:~/Develop/Rust-learn/hello_cargo$ cargo run
    Finished dev [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/hello_cargo`
Hello, world!
obijuan@Hoth:~/Develop/Rust-learn/hello_cargo$
```

Hay un último comando: `cargo check` que compila pero no genera el ejecutable. Es mucho más rápido que cargo build

### Proyecto de ejemplo: adivinanzas

* https://doc.rust-lang.org/book/ch02-00-guessing-game-tutorial.html

Este es el primer ejemplo:

```rust
use std::io;

fn main() {
    println!("Guess the number!");

    println!("Please input your guess.");

    let mut guess = String::new();

    io::stdin()
        .read_line(&mut guess)
        .expect("Failed to read line");

    println!("You guessed: {}", guess);
}
```

La biblioteca estándard es `std`. Dentro de ella hay módulos. Uno de los módulos es el de salida: `io`

Las variables se declaran con `let`. Si no se especifica nada, son variables **inmutables**. No se pueden cambiar. Para hacer que se puedan modificar hay que añadir la palabra clave `mut` (mutable)

Si ahora añadimos una dependencia en `cargo.toml` 

```
rand = "0.8.3"
```

Al compilar se instalan y compilan las nuevas dependencias:


```
obijuan@Hoth:~/Develop/Rust-learn/guessing_game$ cargo build
   Compiling libc v0.2.115
   Compiling cfg-if v1.0.0
   Compiling ppv-lite86 v0.2.16
   Compiling getrandom v0.2.4
   Compiling rand_core v0.6.3
   Compiling rand_chacha v0.3.1
   Compiling rand v0.8.4
   Compiling guessing_game v0.1.0 (/home/obijuan/Develop/Rust-learn/guessing_game)
    Finished dev [unoptimized + debuginfo] target(s) in 2.93s
```

Todos los paquetes (crates) están disponibles en esta URL: https://crates.io/

Este comando se baja la documentación del proyecto actual y sus dependencias:

```
cargo doc --open
```

Este es el programa final:

```rust
use rand::Rng;
use std::cmp::Ordering;
use std::io;


fn main() {
    println!("Guess the nuber!");

    let secret_number = rand::thread_rng().gen_range(1..101);

    println!("The secret number is: {}", secret_number);

    loop {

        println!("Please input your guess.");

        let mut guess = String::new();

        io::stdin()
            .read_line(&mut guess)
            .expect("Failed to read line");

        let guess: u32 = match guess.trim().parse() {
            Ok(num) => num,
            Err(_) => continue,
        };

        println!("You guessed: {}", guess);

        match guess.cmp(&secret_number) {
            Ordering::Less => println!("Too small!"),
            Ordering::Greater => println!("Too big!"),
            Ordering::Equal => {
                println!("You win!");
                break
            }
        }
    }
}
```

En este capítulo hay muchos conceptos!


### Capítulo 3: Conceptos de programación generales

* https://doc.rust-lang.org/book/ch03-01-variables-and-mutability.html

La ocultación de variables es un concepto interesante. En este trozo de código, la variable space es inmutable. No se está modificndo, sino que se está definiendo una segunda variable nueva que oculta la primera

```rust
let spaces = "   ";
let spaces = spaces.len();

println!("Spaces: {}", spaces);
```
* El tipo se puede especificar en los literales. Por ejemplo `57u8` es el número 57 de 8 bits (tipo u8)

* Los numeros se pueden poner con _ para separar: Ej. 1_000 es lo mismo que 1000

* Hexadecimal: 0x77
* Octal: 0o77
* Binario: 0b1111_0000
* Byte:	b'A'

## 2022-Jan-29

Para practicar voy a utilizar el terminal ansi. Así puedo hacer animaciones, ventanas, etc...

* Creamos el proyecto:

```
cargo new ansi-test
```

Este es el primer programa de ejemplo, que simplemente borra la pantalla, pone el cursor en la posición 1,1 y se imprime un mensaje de hola mundo:

```rust
fn main() {

    //-- Borrar el terminal
    print!("{esc}[2J", esc = 27 as char);

    //-- Situar cursor en posicion 1,1
    print!("{esc}[1;1H", esc = 27 as char);

    //-- Imprimir un mensaje de prueba
    println!("Hello, world!");
}

```
## 2025-07-06

Hoy he visto en Twitter este curso de Google sobre Rust:

https://google.github.io/comprehensive-rust/es/

Voy a echar un vistazo. Igual aprovecho para retomarlo, y configurar VSCode para trabajar con Rust...

Voy a poner en marcha los ejemplos hola-mundo de este log. Primero en la consola, y luego veo cómo instalar el VSCode

EStas son las versiones que tengo instaladas al día de hoy:

```bash
obijuan@JANEL:~$ rustc --version
rustc 1.75.0 (82e1608df 2023-12-21) (built from a source tarball)
obijuan@JANEL:~$ cargo --version
cargo 1.75.0
obijuan@JANEL:~$
```

Para compilar el hola mundo entramos en el directorio y ejecutamos `cargo run`:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/hello_cargo$ cargo run
   Compiling hello_cargo v0.1.0 (/home/obijuan/Develop/Learn-Rust/hello_cargo)
    Finished dev [unoptimized + debuginfo] target(s) in 1.00s
     Running `target/debug/hello_cargo`
Hello, world!
```

Esto es lo que me gusta.... que compila a la primera y de forma fácil...

Voy a instalar esta extesión de VSCODE: https://code.visualstudio.com/docs/languages/rust

Al instalarla me dice que la versión tiene que ser 1.78 o superior. Yo tengo instalada la 1.75. Voy a actualizar

He instalado rustup con apt... y ahora estoy ejecutando el comando:

```bash
obijuan@JANEL:~$ rustup default stable
info: syncing channel updates for 'stable-x86_64-unknown-linux-gnu'
info: latest update on 2025-06-26, rust version 1.88.0 (6b00bc388 2025-06-23)
info: downloading component 'cargo'
info: downloading component 'clippy'
info: downloading component 'rust-docs'
info: downloading component 'rust-std'
 29.5 MiB /  29.5 MiB (100 %)  19.1 MiB/s in  1s ETA:  0s
info: downloading component 'rustc'
 76.3 MiB /  76.3 MiB (100 %)  26.9 MiB/s in  3s ETA:  0s
info: downloading component 'rustfmt'
info: installing component 'cargo'
info: installing component 'clippy'
info: installing component 'rust-docs'
 20.1 MiB /  20.1 MiB (100 %)  13.1 MiB/s in  1s ETA:  0s
info: installing component 'rust-std'
 29.5 MiB /  29.5 MiB (100 %)  18.7 MiB/s in  1s ETA:  0s
info: installing component 'rustc'
 76.3 MiB /  76.3 MiB (100 %)  19.9 MiB/s in  3s ETA:  0s
info: installing component 'rustfmt'
info: default toolchain set to 'stable-x86_64-unknown-linux-gnu'

  stable-x86_64-unknown-linux-gnu installed - rustc 1.88.0 (6b00bc388 2025-06-23)
```

Ahora ya tengo instalada una versión superior:

```bash
obijuan@JANEL:~$ rustc --version
rustc 1.88.0 (6b00bc388 2025-06-23)
obijuan@JANEL:~$ cargo --version
cargo 1.88.0 (873a06493 2025-05-10)
obijuan@JANEL:~$ 
```

La extesión permite depuración: Hay que instalar:  [CodeLLDB](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb) 

¡¡buenísimo!! Joder... ya lo tengo funcionando. La extensión está muy bien porque tiene un "run" en la parte superior, y un "Debug"... así que se puede ejecutar y depurar fácil y rápidamente.... ¡Eso es lo que quería! Así sí que se puede aprender bien rust...

Estoy escribiendo en esta wiki:  https://github.com/Obijuan/Learn-Rust/wiki/L1:-Rust-y-VSCode

Ya soy capaz de ejecutar programas en rust (y depurarlos paso a paso) desde el VSCode... ¡Listos para aprender rust!!

## 2025-07-08

Voy a seguir el log practicando con ejemplos sencillos de rust. Quiero ir aprendiendo poco a poco, y sobre todo, generando un camino que se adapte a mi aprendizaje. Los libros y manuales de rust que estoy leyendo no me terminan de convencer... así que quiero aprenderlo como yo creo que debería ser

El punto de partida es la macro **println!**, y las cadenas. Esto ya está dominado. Lo siguiente es practicar con variables....

* **var-01.rs**:
```rust
//-- Ejemplos de variables

fn main() {

  //-- Crear una variable entera
  let a = 10

  //-- Imprmir el valor de la variable 
  println!("Valor de a: {}", a);

}
```

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ rustc var-01.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./var-01 
Valor de a: 10
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$
```

El tamaño de las variables en Rust se puede definir explícitamente. Si no se indica, entiendo que se usará por defecto el tamaño de la palabra de la máquina. En mi máquina linux debería ser de 64-bits....

* **var-02.rs**

```rust
//-- Ejemplos de variables
//-- Cálculo del tamaño de una variable

fn main() {

  //-- Crear una variable entera
  let a = 10;

  //-- Imprmir el valor de la variable 
  println!("Tamaño de a: {} bytes", std::mem::size_of_val(&a));

}
```

El módulo **std::mem** pertenece a las bibliotecas estándares de rust (y por tanto NO hay que importar nada!). Tiene una función para devolver el tamaño de una variable. Se pasa como argumento la referencia a la variable (puntero)

Por defecto, si el tipo lo infiere rust, parece que se usan números de **32-bits**

* **Var-03.rs**
```rust
//-- Tipos y tamaños de variables

fn main() {

  //-- Variables enteras
  let a = 10;  //-- Inferida
  let b: u8 = 20;  //-- Byte
  let c: u16 = 30; //-- Media palabra
  let d: u32 = 40; //-- Palabra
  let e: u64 = 50; //-- Doble palabra

  //-- Imprmir el valor de la variable 
  println!("Tamaño de a: {} bytes", std::mem::size_of_val(&a));
  println!("Tamaño de b: {} bytes", std::mem::size_of_val(&b));
  println!("Tamaño de c: {} bytes", std::mem::size_of_val(&c));
  println!("Tamaño de d: {} bytes", std::mem::size_of_val(&d));
  println!("Tamaño de e: {} bytes", std::mem::size_of_val(&e));
}
```

* Resultado:
```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./var-03
Tamaño de a: 4 bytes
Tamaño de b: 1 bytes
Tamaño de c: 2 bytes
Tamaño de d: 4 bytes
Tamaño de e: 8 bytes
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$
```

* **var-04.rs**:

```rust
//-- Documentacion de rust
//-- Imprimir los tipos y sus tamaños 

fn main() {


    println!("───────────────────────────────────────────");
    println!(" TIPOS Y TAMAÑOS DE VARIABLES en RUST");
    println!("───────────────────────────────────────────");
    println!(" ENTEROS SIN SIGNO");
    println!("────────────────────────");
    println!("🟢  u8    ──> {} byte", std::mem::size_of::<u8>());
    println!("🟢  u16   ──> {} bytes", std::mem::size_of::<u16>());
    println!("🟢  u32   ──> {} bytes", std::mem::size_of::<u32>());
    println!("🟢  u64   ──> {} bytes", std::mem::size_of::<u64>());
    println!("🟢  usize ──> {} bytes", std::mem::size_of::<usize>());
    println!("🟢  u128  ──> {} bytes", std::mem::size_of::<u128>());
    println!("────────────────────────");
    println!(" ENTEROS CON SIGNO");
    println!("────────────────────────");
    println!("🟢  i8    ──> {} byte", std::mem::size_of::<i8>());
    println!("🟢  i16   ──> {} bytes", std::mem::size_of::<i16>());
    println!("🟢  i32   ──> {} bytes", std::mem::size_of::<i32>());
    println!("🟢  i64   ──> {} bytes", std::mem::size_of::<i64>());
    println!("🟢  isize ──> {} bytes", std::mem::size_of::<isize>());
    println!("🟢  i128  ──> {} bytes", std::mem::size_of::<i128>());


    println!("");

}

```

* Resultado:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./var-04 
───────────────────────────────────────────
 TIPOS Y TAMAÑOS DE VARIABLES en RUST
───────────────────────────────────────────
 ENTEROS SIN SIGNO
────────────────────────
🟢  u8    ──> 1 byte
🟢  u16   ──> 2 bytes
🟢  u32   ──> 4 bytes
🟢  u64   ──> 8 bytes
🟢  usize ──> 8 bytes
🟢  u128  ──> 16 bytes
────────────────────────
 ENTEROS CON SIGNO
────────────────────────
🟢  i8    ──> 1 byte
🟢  i16   ──> 2 bytes
🟢  i32   ──> 4 bytes
🟢  i64   ──> 8 bytes
🟢  isize ──> 8 bytes
🟢  i128  ──> 16 bytes

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$
```

El tipo **usize** tiene el mismo tamaño que un **puntero** en la arquitectura en la que se ejecuta. Como estoy en un ordenador de 64-bits, sale que usize es de 64-bits... isize es igual, pero con signo... 

* **var-05.rs**
```rust
//-- Documentacion de rust
//-- Imprimir valores máximos y mínimos de los tipos

fn main() {


    println!("───────────────────────────────────────────");
    println!(" TIPOS Y TAMAÑOS MÁXIMOS Y MÍNIMOS");
    println!("───────────────────────────────────────────");
    println!(" ENTEROS SIN SIGNO");
    println!("────────────────────────");
    println!("🟢  u8    ──> MAX: {}", u8::MAX);
    println!("🟢  u16   ──> MAX: {}", u16::MAX);
    println!("🟢  u32   ──> MAX: {}", u32::MAX);
    println!("🟢  u64   ──> MAX: {}", u64::MAX);
    println!("🟢  usize ──> MAX: {}", usize::MAX);
    println!("🟢  u128  ──> MAX: {}", u128::MAX);
    println!("────────────────────────");
    println!(" ENTEROS CON SIGNO");
    println!("────────────────────────");
    println!("🟢  i8: (MIN: {}, MAX: {})", i8::MIN, i8::MAX);
    println!("🟢  i16: (MIN: {}, MAX: {})", i16::MIN, i16::MAX);
    println!("🟢  i32: (MIN: {}, MAX: {})", i32::MIN, i32::MAX);
    println!("🟢  i64: (MIN: {}, MAX: {})", i64::MIN, i64::MAX);
    println!("🟢  isize: (MIN: {}, MAX: {})", isize::MIN, isize::MAX);
    println!("🟢  i128: (MIN: {}, MAX: {})", i128::MIN, i128::MAX);
    println!("");

}
```

* Resultado:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./var-05
───────────────────────────────────────────
 TIPOS Y TAMAÑOS MÁXIMOS Y MÍNIMOS
───────────────────────────────────────────
 ENTEROS SIN SIGNO
────────────────────────
🟢  u8    ──> MAX: 255
🟢  u16   ──> MAX: 65535
🟢  u32   ──> MAX: 4294967295
🟢  u64   ──> MAX: 18446744073709551615
🟢  usize ──> MAX: 18446744073709551615
🟢  u128  ──> MAX: 340282366920938463463374607431768211455
────────────────────────
 ENTEROS CON SIGNO
────────────────────────
🟢  i8: (MIN: -128, MAX: 127)
🟢  i16: (MIN: -32768, MAX: 32767)
🟢  i32: (MIN: -2147483648, MAX: 2147483647)
🟢  i64: (MIN: -9223372036854775808, MAX: 9223372036854775807)
🟢  isize: (MIN: -9223372036854775808, MAX: 9223372036854775807)
🟢  i128: (MIN: -170141183460469231731687303715884105728, MAX: 170141183460469231731687303715884105727)

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ 
```

Para imprimir en hexadecimal se usa `:x` en el formato. Si la `x` es minúscula, se usan letras minúsculas en el hexadecimal. Si es `X` serán mayúsculas. Si se poner el prefijo `#` (`#:x`) entonces se añade `0x`... ¡¡Mooola!!

* **var-06.rs**

```rust
//-- Documentacion de rust
//-- Imprimir valores máximos y mínimos de los tipos
//-- SALIDA EN HEXADECIMAL

fn main() {


    println!("───────────────────────────────────────────");
    println!(" TIPOS Y TAMAÑOS MÁXIMOS Y MÍNIMOS");
    println!("───────────────────────────────────────────");
    println!(" ENTEROS SIN SIGNO");
    println!("────────────────────────");
    println!("🟢  u8    ──> MAX: {:#X}", u8::MAX);
    println!("🟢  u16   ──> MAX: {:#X}", u16::MAX);
    println!("🟢  u32   ──> MAX: {:#X}", u32::MAX);
    println!("🟢  u64   ──> MAX: {:#X}", u64::MAX);
    println!("🟢  usize ──> MAX: {:#X}", usize::MAX);
    println!("🟢  u128  ──> MAX: {:#X}", u128::MAX);
    println!("────────────────────────");
    println!(" ENTEROS CON SIGNO");
    println!("────────────────────────");
    println!("🟢  i8: (MIN: {:#X}, MAX: {:#X})", i8::MIN, i8::MAX);
    println!("🟢  i16: (MIN: {:#X}, MAX: {:#X})", i16::MIN, i16::MAX);
    println!("🟢  i32: (MIN: {:#X}, MAX: {:#X})", i32::MIN, i32::MAX);
    println!("🟢  i64: (MIN: {:#X}, MAX: {:#X})", i64::MIN, i64::MAX);
    println!("🟢  isize: (MIN: {:#X}, MAX: {:#X})", isize::MIN, isize::MAX);
    println!("🟢  i128: (MIN: {:#X}, MAX: {:#X})", i128::MIN, i128::MAX);
    println!("");
}


* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./var-06
───────────────────────────────────────────
 TIPOS Y TAMAÑOS MÁXIMOS Y MÍNIMOS
───────────────────────────────────────────
 ENTEROS SIN SIGNO
────────────────────────
🟢  u8    ──> MAX: 0xFF
🟢  u16   ──> MAX: 0xFFFF
🟢  u32   ──> MAX: 0xFFFFFFFF
🟢  u64   ──> MAX: 0xFFFFFFFFFFFFFFFF
🟢  usize ──> MAX: 0xFFFFFFFFFFFFFFFF
🟢  u128  ──> MAX: 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF
────────────────────────
 ENTEROS CON SIGNO
────────────────────────
🟢  i8: (MIN: 0x80, MAX: 0x7F)
🟢  i16: (MIN: 0x8000, MAX: 0x7FFF)
🟢  i32: (MIN: 0x80000000, MAX: 0x7FFFFFFF)
🟢  i64: (MIN: 0x8000000000000000, MAX: 0x7FFFFFFFFFFFFFFF)
🟢  isize: (MIN: 0x8000000000000000, MAX: 0x7FFFFFFFFFFFFFFF)
🟢  i128: (MIN: 0x80000000000000000000000000000000, MAX: 0x7FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF)

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ 
```

En este ejemplo se muestra cómo imprimir una variable de 1 byte en diferentes bases:

* **var-07.rs**

```rust
//-- Impresión en diferentes bases

fn main() {


    let a: u8 = 0xAA;

    println!("Valor decimal     : {}", a);
    println!("Valor hexadecimal : {:#X}", a);
    println!("Valor binario     : {:#b}", a);

}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./var-07 
Valor decimal     : 170
Valor hexadecimal : 0xAA
Valor binario     : 0b10101010
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$
```

Las constantes se definen con **const**. El compilador hace algo similar a #define: mete el valor directametne donde aparece en el código. Por eso las constantes NO TIENEN dirección. Y no se pueden cambiar... Hay que pensar en ellas como en un #define... lo bueno es que NO HAY PREPROCESADOR. Está todo integrado en el compilador...

Para calcular el tamaño de una constante, se usa la misma función **size_of_val()** que usamos con las variables, y se pasa la referencia a la constante. PERO en realidad no hay direcciones. El compilador sabe que es una constante, y sabe su tamaño (porque es obligatorio en la definición). Por eso lo sustituye directamente. Así que aunque en el codigo aparece `std::mem::size_of_val(&A)`, en realidad NO HAY DIRECCIONES

LAS CONSTANTES SIEMPRE EN MAYÚSCULAS

* **const-01.rs**:

```rust
//-- Impresión en diferentes bases

fn main() {

    //-- Consatante sin tipo definido
    const A: u8 = 20;
    const B: u16 = 30;
    const C: u32 = 40;

    println!("🟢 Constante A: {}, tamaño: {}", A, std::mem::size_of_val(&A));
    println!("🟢 Constante B: {}, tamaño: {}", B, std::mem::size_of_val(&B));
    println!("🟢 Constante C: {}, tamaño: {}", C, std::mem::size_of_val(&C));
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./const-01 
🟢 Constante A: 20, tamaño: 1
🟢 Constante B: 30, tamaño: 2
🟢 Constante C: 40, tamaño: 4
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ 
```

(DEBUG)  
🚧 TODO 🚧

