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

### Desensamblador Risc-v

Como proyecto para aprender Rust, voy a empezar a hacer un desensamblador

Esta es la primera versión, cuya misión aprender a calcular expresiones (de desplazamiento de bits) y usar constantes
Este programa simplemetne optiene los campos de dos instrucciones addi (bueno, en realidad una es la pseudoinstrucción nop)

* **exp-01.rs**

```rust
//-- Trabajando con expresiones
//-- Mini-desensamblador RISC-V

fn main() {

    //-- Consatantes: Instrucciones RISC-V
    const INST1: u32 = 0x00000013;  //-- NOP: addi x0, x0, 0
    const INST2: u32 = 0x0aa00093;  //-- add x1, x0, 0xAA

    //-- Posiciones de los campos en la instruccion
    const OPCODE_POS: u8 = 0;       //-- Posición del opcode
    const RD_POS: u8 = 7;
    const FUNC3_POS: u8 = 12;  //-- Posición del campo func3
    const RS1_POS: u8 = 15;  //-- Posición del registro fuente 1
    const RS2_POS: u8 = 20;  //-- Posición del registro fuente 2
    const FUNC7_POS: u8 = 25;  //-- Posición del campo func7
    const IMM12_POS: u8 = 20;  //-- Posición del campo inmediato de 12 bits
    const FIELD_3B: u32 = 0x07;  //-- Campo de 3 bits
    const FIELD_5B: u32 = 0x1F;  //-- Campo de 5 bits
    const FIELD_7B: u32 = 0x7F;  //-- Campo de 7 bits
    const FIELD_12B: u32 = 0xFFF;  //-- Campo de 12 bits

    //-- Máscaras para extraer campos de la instrucción
    const OPCODE_MASK: u32 = FIELD_7B << OPCODE_POS;  //-- Máscara del opcode
    const RD_MASK: u32 = FIELD_5B << RD_POS;  //-- Registro destino
    const FUNC3_MASK: u32 = FIELD_3B << FUNC3_POS;  //-- Máscara del campo func3
    const RS1_MASK: u32 = FIELD_5B << RS1_POS;  //-- Registro fuente 1
    const RS2_MASK: u32 = FIELD_5B << RS2_POS;
    const FUNC7_MASK: u32 = FIELD_7B << FUNC7_POS;
    const IMM12_MASK: u32 = FIELD_12B << IMM12_POS;  //-- Máscara del campo inmediato de 12 bits

    //-- {:#010X}
    //--   # --> Imprimir prefijo 0x
    //--   0 --> Rellenar con ceros por la izquierda
    //--   10 --> Tamaño total del numero: 10 caracteres (8 digitos + 2 de 0x)
    //--   X --> Imprimir en hexadecimal (mayúsculas)
    println!("🟢 Instrucción: {:#010X}", INST1);

    let opcode_1 = (INST1 & OPCODE_MASK) >> OPCODE_POS;
    let rd_1 = (INST1 & RD_MASK) >> RD_POS;
    let func3_1 = (INST1 & FUNC3_MASK) >> FUNC3_POS;
    let rs1_1 = (INST1 & RS1_MASK) >> RS1_POS;
    let _rs2_1 = (INST1 & RS2_MASK) >> RS2_POS;
    let imm_1 = (INST1 & IMM12_MASK) >> IMM12_POS;
    let _func7_1 = (INST1 & FUNC7_MASK) >> FUNC7_POS;
    
    println!("   - Opcode: {:#4X}", opcode_1);
    println!("   - rd: x{}", rd_1);
    println!("   - func3: {:#05b}", func3_1);
    println!("   - rs1: x{}", rs1_1);
    println!("   - Inmediato: {:#X}", imm_1);


    println!("🟢 Instrucción: {:#010X}", INST2);
    let opcode_2 = (INST2 & OPCODE_MASK) >> OPCODE_POS;
    let rd_2 = (INST2 & RD_MASK) >> RD_POS;
    let func3_2 = (INST2 & FUNC3_MASK) >> FUNC3_POS;
    let rs1_2 = (INST2 & RS1_MASK) >> RS1_POS;
    let _rs2_2 = (INST2 & RS2_MASK) >> RS2_POS;
    let imm_2 = (INST2 & IMM12_MASK) >> IMM12_POS;
    let _func7_2 = (INST2 & FUNC7_MASK) >> FUNC7_POS;
    println!("   - Opcode: {:#4X}", opcode_2);
    println!("   - rd: x{}", rd_2);
    println!("   - func3: {:#05b}", func3_2);
    println!("   - rs1: x{}", rs1_2);
    println!("   - Inmediato: {:#X}", imm_2);
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./exp-01 
🟢 Instrucción: 0x00000013
   - Opcode: 0x13
   - rd: x0
   - func3: 0b000
   - rs1: x0
   - Inmediato: 0x0
🟢 Instrucción: 0x0AA00093
   - Opcode: 0x13
   - rd: x1
   - func3: 0b000
   - rs1: x0
   - Inmediato: 0xAA
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$
```

Voy a aprovechar para ir refactorizando y ampliando este código inicial. Lo primero es convertir en globales las constantes. Al fin y al cabo son constantes!!! Las voy a sacar fuera... (Luego irán en un módulo)

Listo!. También he refactorizado en funciones

* **exp-02.rs**

```rust
//-- Trabajando con expresiones
//-- Mini-desensamblador RISC-V

//────────────────────────────────────────────────
//  CONSTANTES PARA ACCESO A LA ISA DEL RISCV   
//────────────────────────────────────────────────
//  Definir anchura de campos. Estos campos son los que luego se llevan
//  a la posición concreta en la instrucción, para calcular la máscara
//  con la que extraer el campo
//───────────────────────────
//  ANCHURAS de LOS CAMPOS
//───────────────────────────
const FIELD_3B: u32 = 0x07;  //-- Campo de 3 bits de ancho
const FIELD_5B: u32 = 0x1F;  //-- Campo de 5 bits
const FIELD_7B: u32 = 0x7F;  //-- Campo de 7 bits
const FIELD_12B: u32 = 0xFFF;  //-- Campo de 12 bits
//────────────────────────────────────────────────
//  POSICIONES de LOS CAMPOS
//────────────────────────────────────────────────
const OPCODE_POS: u8 = 0;  
const RD_POS: u8 = 7;
const FUNC3_POS: u8 = 12;  
const RS1_POS: u8 = 15;  
const RS2_POS: u8 = 20;  
const FUNC7_POS: u8 = 25;  
const IMM12_POS: u8 = 20;  
//────────────────────────────────────────────────
//  CALCULAR LAS MASCARAS DE ACCESO A LOS CAMPOS
//────────────────────────────────────────────────
//  Se calculan desplazando los campos de la anchura correspondiente
//  a la posición del campo
//──────────────────────────────────────────────
const OPCODE_MASK: u32 = FIELD_7B << OPCODE_POS; 
const RD_MASK: u32 = FIELD_5B << RD_POS;  
const FUNC3_MASK: u32 = FIELD_3B << FUNC3_POS;  
const RS1_MASK: u32 = FIELD_5B << RS1_POS;  
const RS2_MASK: u32 = FIELD_5B << RS2_POS;
const FUNC7_MASK: u32 = FIELD_7B << FUNC7_POS;
const IMM12_MASK: u32 = FIELD_12B << IMM12_POS;  

fn get_opcode(inst: u32) -> u32 {
//────────────────────────────────────────────────
// Entrada: Instrucción RISC-V
// Salida: Opcode de la instrucción
//────────────────────────────────────────────────
  //-- Aplicar la máscara para extraer el campo
  //-- y desplazarlo a la posición 0
  (inst & OPCODE_MASK) >> OPCODE_POS
}

fn get_rd(inst: u32) -> u32 {
//────────────────────────────────────────────────
// Entrada: Instrucción RISC-V
// Salida: Registro destino (rd) de la instrucción
//────────────────────────────────────────────────
  //-- Aplicar la máscara para extraer el campo
  //-- y desplazarlo a la posición 0
  (inst & RD_MASK) >> RD_POS
}

fn get_func3(inst: u32) -> u32 {
//────────────────────────────────────────────────
// Entrada: Instrucción RISC-V
// Salida: Func3 de la instrucción
//────────────────────────────────────────────────
  //-- Aplicar la máscara para extraer el campo
  //-- y desplazarlo a la posición 0
  (inst & FUNC3_MASK) >> FUNC3_POS
}

fn get_rs1(inst: u32) -> u32 {
//────────────────────────────────────────────────
// Entrada: Instrucción RISC-V          
// Salida: Registro fuente 1 (rs1) de la instrucción
//────────────────────────────────────────────────
  //-- Aplicar la máscara para extraer el campo
  //-- y desplazarlo a la posición 0
  (inst & RS1_MASK) >> RS1_POS
}

fn get_rs2(inst: u32) -> u32 {
//────────────────────────────────────────────────
// Entrada: Instrucción RISC-V
// Salida: Registro fuente 2 (rs2) de la instrucción
//────────────────────────────────────────────────
  //-- Aplicar la máscara para extraer el campo
  //-- y desplazarlo a la posición 0    
    (inst & RS2_MASK) >> RS2_POS    
}

fn get_imm12(inst: u32) -> u32 {
//────────────────────────────────────────────────
// Entrada: Instrucción RISC-V
// Salida: Inmediato de 12 bits de la instrucción
//────────────────────────────────────────────────
  //-- Aplicar la máscara para extraer el campo
  //-- y desplazarlo a la posición 0
  (inst & IMM12_MASK) >> IMM12_POS
}

fn get_func7(inst: u32) -> u32 {
//────────────────────────────────────────────────
// Entrada: Instrucción RISC-V
// Salida: Func7 de la instrucción
//────────────────────────────────────────────────
  //-- Aplicar la máscara para extraer el campo
  //-- y desplazarlo a la posición 0
  (inst & FUNC7_MASK) >> FUNC7_POS
}

fn print_fields(inst: u32) {
//────────────────────────────────────────────────
// Entrada: Instrucción RISC-V
// Salida: Imprime los campos de la instrucción
//────────────────────────────────────────────────

    //-- Extraer los campos de la instrucción
    let opcode = get_opcode(inst);
    let rd = get_rd(inst);
    let func3 = get_func3(inst);
    let rs1 = get_rs1(inst);
    let rs2 = get_rs2(inst);
    let imm = get_imm12(inst);
    let func7 = get_func7(inst);

    //-- Imprimir los campos extraídos
    println!("   - Opcode: {:#4X}", opcode);
    println!("   - rd: x{}", rd);
    println!("   - func3: {:#05b}", func3);
    println!("   - rs1: x{}", rs1);
    println!("   - rs2: x{}", rs2);
    println!("   - Inmediato: {:#X}", imm);
    println!("   - Func7: {:#07b}", func7);
}
//────────────────────────────────────────────────

fn main() {

    //-- Consatantes: Instrucciones RISC-V
    const INST1: u32 = 0x00000013;  //-- NOP: addi x0, x0, 0
    const INST2: u32 = 0x0aa00093;  //-- add x1, x0, 0xAA    

    //-- Mostrar la instrucción actual
    println!("🟢 Instrucción: {:#010X}", INST1);

    //-- Imprimir los campos
    print_fields(INST1);

    println!("🟢 Instrucción: {:#010X}", INST2);
    print_fields(INST2);
}
```

El resultado es el mismo que antes:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./exp-02 
🟢 Instrucción: 0x00000013
   - Opcode: 0x13
   - rd: x0
   - func3: 0b000
   - rs1: x0
   - rs2: x0
   - Inmediato: 0x0
   - Func7: 0b00000
🟢 Instrucción: 0x0AA00093
   - Opcode: 0x13
   - rd: x1
   - func3: 0b000
   - rs1: x0
   - rs2: x10
   - Inmediato: 0xAA
   - Func7: 0b00101
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$
```

Me está gustando mucho rust!!! Tenía ganas de volver a sentir el poder del alto nivel, pero a bajo nivel!!!!

Seguimos probando más literales. Me encanta que se pueda usar el carácter `_` en cualquier momento para separar dígitos

* **exp-03.rs**

```rust
//-- Más sobre literales y constantes en Rust

fn main() {

    //-- Definimos constantes
    const OCTAL: u8 = 0o10;
    const C1:u32 = 1_100;

    //-- En las literales se puede especificar el tipo
    //-- mediante un sufijo. ¡Es muy cómodo!
    let var1 = 0xFFu8;
    let var2 = 0xFFu16;

    //-- El underscore se puede usar siempre que queramos
    //-- con los numeros para mejorar la legibilidad
    let var3 = 0xAA_u8;
    const C2: u32 = 0xBEBE_CAFE;
    const C3: u32 = 0b0011_0000_0001_0010;
    const C4: u16 = 0xCA__FE;
    
    let var4 = 0xAA_usize;

    println!("🟢 Constante OCTAL: {}", OCTAL);
    println!("🟢 Constante C1: {}", C1);
    println!("🟢 Variable var1: {}", var1);
    println!("🟢 Variable var2: {}", var2);
    println!("🟢 Variable var3: {}", var3);
    println!("🟢 Constante C2: {}", C2);
    println!("🟢 Constante C3: {}", C3);
    println!("🟢 Variable var4: {}", var4);
    println!("🟢 Constante C4: {}", C4);
}

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./exp-03 
🟢 Constante OCTAL: 8
🟢 Constante C1: 1100
🟢 Variable var1: 255
🟢 Variable var2: 255
🟢 Variable var3: 170
🟢 Constante C2: 3200174846
🟢 Constante C3: 12306
🟢 Variable var4: 170
🟢 Constante C4: 51966
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$
```

Para realizar conversiones entre tipos se utiliza **as**

* **exp-04.rs**

```rust
//-- Ejemplo de conversiones de tipos

fn main() {

    //-- varx: tipos originales
    //-- vary: tipos convertidos

    let varx1: i32 = 42;
    let vary1: u32 = varx1 as u32;

    let varx2: i8 = -1;
    let vary2: u8 = varx2 as u8;

    let vary3: u16 = varx2 as u16;

    let vary4: u32 = varx2 as u32;

    //-- Ejemplos de truncado
    let varx3: u32 = 0xCAFE_BACA;
    let vary5: u16 = varx3 as u16;
    let vary6: u8 = varx3 as u8;

    //-- Imprimimos los resultados
    println!("🟢 varx1,vary1: {}, {}", varx1, vary1);
    println!("🟢 varx2,vary2: {}, {}", varx2, vary2);
    println!("🟢 varx2,vary3: {}, {}", varx2, vary3);
    println!("🟢 varx2,vary4: {}, {}", varx2, vary4);
    println!("🟢 varx3,vary5: {:#x}, {:#x}", varx3, vary5);
    println!("🟢 varx3,vary6: {:#x}, {:#x}", varx3, vary6);
}

* **Resultado**: 

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./exp-04 
🟢 varx1,vary1: 42, 42
🟢 varx2,vary2: -1, 255
🟢 varx2,vary3: -1, 65535
🟢 varx2,vary4: -1, 4294967295
🟢 varx3,vary5: 0xcafebaca, 0xbaca
🟢 varx3,vary6: 0xcafebaca, 0xca
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$
```

Vamos a provocar algunos overflows... a ver qué pasa...

* **exp-05.rs**

```rust
//-- Ejemplo de overflows

fn main() {

    let var1: u8 = 255;
    let var2: u8 = var1 + 1; 

    println!("var1: {}, var2: {}", var1, var2);
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./exp-05 

thread 'main' panicked at exp-05.rs:6:20:
attempt to add with overflow
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$
```

Se produce un pánico... y te dice en qué línea se ha producido. Esto es así porque por defecto se compila en modo "depuración". Si se compila en modo depuración entonces no habría pánico, simplemente el valor de la variable sería 0. Todavía no sé como se compila para producción

Vamos a probar el tipo bool, y la conversión de bool a entero:

* **exp-06.rs**

```rust
//-- Ejemplo booleanos

fn main() {

    let bool1 = true;
    let bool2 = false;
    let bool3 = bool1 && bool2;
    let bool4 = bool1 || bool2;
    let bool5 = !bool1;
    let bool6 = bool1 == bool2;
    let bool7 = bool1 != bool2;

    let var1: u8 = 42;
    let var2: u8 = 42;
    let var3: u8 = 3;
    let bool8 = var1 == var2;
    let bool9 = var1 != var3;
    let bool10 = var1 < var2;
    let bool11 = var1 > var3;

    //-- Conversion de booleanos a enteros
    let var4: u8 = bool1 as u8;
    let var5: u8 = bool2 as u8;

    println!("bool1: {}", bool1);
    println!("bool2: {}", bool2);
    println!("bool3 (bool1 && bool2): {}", bool3);
    println!("bool4 (bool1 || bool2): {}", bool4);
    println!("bool5 (!bool1): {}", bool5);
    println!("bool6 (bool1 == bool2): {}", bool6);
    println!("bool7 (bool1 != bool2): {}", bool7);
    println!("bool8 (var1 == var2): {}", bool8);
    println!("bool9 (var1 != var3): {}", bool9);
    println!("bool10 (var1 < var2): {}", bool10);
    println!("bool11 (var1 > var3): {}", bool11);
    println!("var4 (bool1 as u8): {}", var4);
    println!("var5 (bool2 as u8): {}", var5);
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./exp-06 
bool1: true
bool2: false
bool3 (bool1 && bool2): false
bool4 (bool1 || bool2): true
bool5 (!bool1): false
bool6 (bool1 == bool2): false
bool7 (bool1 != bool2): true
bool8 (var1 == var2): true
bool9 (var1 != var3): true
bool10 (var1 < var2): false
bool11 (var1 > var3): true
var4 (bool1 as u8): 1
var5 (bool2 as u8): 0
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$
```

Me encanta cómo el tipo `true` se convierte a u8 como `1`, y `false` como `0`

### Pruebas unitarias

Rust permite incluir las pruebas unitarias en el propio fichero, lo que está de puta madre!!!. Voy a hacer pruebas para familiarizarme con su uso

* **unit-test-01.rs**

En el fichero está el programa principal, que define una función de incremento (inc()) y la usa...  
Pero también está la función para pasar un test unitario

```rust
//────────────────────────────────────────────────//
// Programa ejecutable
// Esto es lo que se compila y ejecuta en modo 
// normal
//────────────────────────────────────────────────//


//-- Definimos la función de incremento
fn inc(x: u8) -> u8 {
    //-- Incrementamos el valor de x
    x + 1
}


fn main() {

    println!("Programa Main:");
    println!("Prueba de la función inc");
    println!("Valor: {}, inc: {}", 5, inc(5));

}

//────────────────────────────────────────────────//
//  Pruebas unitarias
//  Estas funciones se ejecuta en modo test
//  En este modo el programa no se ejecuta
//────────────────────────────────────────────────//

#[test]
fn test_inc() {
//────────────────────────────────────────────────//
//  Prueba unitaria para la funcion inc
//────────────────────────────────────────────────//
    assert_eq!(inc(5), 6);
    assert_eq!(inc(0), 1);
    assert_eq!(inc(127), 128);
    assert_eq!(inc(100), 101);
}
```

Primero ejecutamos el programa normalmente:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ rustc unit-test-01.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./unit-test-01 
Programa Main:
Prueba de la función inc
Valor: 5, inc: 6
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ 
```

Ahora compilamos para hacer las pruebas, y lo volvemos a ejecutar

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ rustc --test unit-test-01.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$ ./unit-test-01 

running 1 test
test test_inc ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-08$
```

Es una pasada... El que los test unitarios estén incorporados en el propio lenguaje es una auténtica pasada... cada vez me gusta más rust... joder.. es la leche

## 2025-07-09

La documentación oficial de rust está en este enlace:

https://doc.rust-lang.org/stable/

Voy a continuar con el desensamblador de rv. Es momento de añadir algunas funciones de test para ir fijando conceptos

* **rv-dasm.rs**

(No se incluye las fuentes, sólo las funciones de test)

```rust
#[test]
fn test_get_opcode() {
    //-- Test de la función get_opcode

    //-- Instrucciones reales
    assert_eq!(get_opcode(0x0000_0013), 0x13);
    assert_ne!(get_opcode(0x0000_0013), 0x00);
    assert_eq!(get_opcode(0x0aa0_0093), 0x13);

    //-- Instrucciones inventadas
    assert_eq!(get_opcode(0xffff_ffff), 0x7f);
    assert_eq!(get_opcode(0x0000_0000), 0x00);
    assert_eq!(get_opcode(0xaaaa_aaaa), 0x2a);
    assert_eq!(get_opcode(0x0000_0000_0000_0000__0000_00000_0000001), 0x01);
    assert_eq!(get_opcode(0x0000_0000 | 0b0000001), 0x01);
}

#[test]
fn test_get_rd() {
    //-- Test de la función get_rd

    //-- Instrucciones reales
    assert_eq!(get_rd(0x0000_0013), 0);
    assert_eq!(get_rd(0x0aa0_0093), 1);

    //-- Instrucciones inventandas
    assert_eq!(get_rd(0x0000_0000 | 0b00000_0000000), 0);
    assert_eq!(get_rd(0x0000_0000 | 0b00001_0000000), 1);
    assert_eq!(get_rd(0xFFFF_0000 | 0b00010_0000000), 2); 
    assert_eq!(get_rd(0xFFFF_0000 | 0b00100_0000000), 4); 
    assert_eq!(get_rd(0xFFFF_0000 | 0b01000_0000000), 8); 
    assert_eq!(get_rd(0xFFFF_0000 | 0b10000_0000000), 16);
    assert_eq!(get_rd(0xFFFF_0000 | 0b10001_0000000), 17); 
    assert_eq!(get_rd(0xFFFF_0000 | 0b11111_0000000), 31); 
}

#[test]
fn test_get_func3() {
  //-- Test de la función get_func3

  assert_eq!(get_func3(0b_0000000_00000_00000_000_00000_0000000), 0b000);
  assert_eq!(get_func3(0b_0000000_00000_00000_001_00000_0000000), 0b001);
  assert_eq!(get_func3(0b_0000000_00000_00000_010_00000_0000000), 0b010);
  assert_eq!(get_func3(0b_0000000_00000_00000_100_00000_0000000), 0b100);
  assert_eq!(get_func3(0b_0000000_00000_00000_111_00000_0000000), 0b111);
}
```

Qué fácil es hacer los tests!!!!

Todavía no están hechas todas las funciones. Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-09$ rustc --test rv-dasm.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-09$ ./rv-dasm 

running 3 tests
test test_get_func3 ... ok
test test_get_opcode ... ok
test test_get_rd ... ok

test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-09$
```

## 2025-07-10

Sigo con **rv-dasm.rs**. Ya he metido los tests de todas las funciones creadas

```rust
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc --test rv-dasm.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./rv-dasm 

running 7 tests
test test_get_func3 ... ok
test test_get_func7 ... ok
test test_get_opcode ... ok
test test_get_imm12 ... ok
test test_get_rd ... ok
test test_get_rs1 ... ok
test test_get_rs2 ... ok

test result: ok. 7 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```
## Instrucciones if

Para seguir con el desensamblador tengo que aprender las instrucciones if en rust. Son similares al resto de lenguajes

* **if-01.rs**

```rust
//-- Probando las condicionales

fn main() {

    let a = 10;

    if a == 10 {
        println!("a es igual a 10");
    } else {
        println!("a es DISTINTO DE 10");
    }
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc if-01.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./if-01 
a es igual a 10
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

## rv-dasm

Sigo con el desensamblador. Ya tenemos una versión que desensambla las instrucciones de tipo ADDI

* **rv-dasm.rs**

(No se muestra todo el código, solo una parte)

```rust
fn print_instruction(inst: u32) {
//────────────────────────────────────────────────
// Entrada: Instrucción RISC-V
// Salida: Imprime la instrucción en formato legible
//────────────────────────────────────────────────
    //-- Extraer el opcode de la instrucción  
    let opcode = get_opcode(inst);

    //-- Comprobar el tipo de instrucción que es, según el opcode
    if opcode == OPCODE_I_ARITH || opcode == OPCODE_I_LOAD {

        //-- Sabemos el formato, podemos obtener todos los campos
        let rd = get_rd(inst);
        let func3 = get_func3(inst);
        let rs1 = get_rs1(inst);
        let imm = get_imm12(inst);

        //-- Distinguir entre el tipo I de instruccion:
        //--   - Instrucciones aritmeticas (ADDI, ANDI, ORI,...)
        //--   - Instrucciones de carga (LW, LH, LB,...)
        if opcode == OPCODE_I_ARITH {

            //-- Según el campo func3, podemos distinguir
            //-- entre las diferentes instrucciones aritméticas
            if func3 == FUNC3_I_ADDI {
                println!("🟢 [{:#010X}]: addi x{}, x{}, {}", inst, rd, rs1, imm as i32);
            } else {
                println!("   * Instrucción: I-ARITH DESCONOCIDA");
            }

        } else if opcode == OPCODE_I_LOAD {
            println!("   - Instrucción: I-LOAD");
            println!("     - Operación: x{} = Mem[x{} + {:#X}]", rd, rs1, imm);
        } else {
            println!("   - Instrucción: DESCONOCIDA");
            print_fields(inst);
        }

    } else {
        println!("   - Instrucción: DESCONOCIDA");
        print_fields(inst);
    }

}


//────────────────────────────────────────────────
//  PROGRAMA PRINCIPAL
//────────────────────────────────────────────────
fn main() {

    //-- Constantes: Instrucciones RISC-V
    const INST0: u32 = 0x00000013; //-- addi x0, x0, 0
    const INST1: u32 = 0x00100093; //-- addi x1, x0, 1
    const INST2: u32 = 0x00200113; //-- addi x2, x0, 2
    const INST3: u32 = 0xfff00193; //-- addi x3, x0, -1
    const INST4: u32 = 0x7ff00213; //-- addi x4, x0, 0x7ff
    const INST5: u32 = 0x00308f93; //-- addi x31, x1, 3
    const INST6: u32 = 0x00410413; //-- addi x8, x2, 4
    const INST7: u32 = 0x00820813; //-- addi x16, x4, 8
    const INST8: u32 = 0x01040893; //-- addi x17, x8, 16
    const INST9: u32 = 0xff040893; //-- addi x18, x8, -16
    const INST10: u32 = 0x80040893; //-- addi x17, x8, -2048
    const INST11: u32 = 0x0aa00093; //-- addi x1, x0, 0xAA    

    //-- Desensamblar las instrucciones
    print_instruction(INST0);
    print_instruction(INST1);
    print_instruction(INST2);
    print_instruction(INST3);
    print_instruction(INST4);
    print_instruction(INST5);
    print_instruction(INST6);
    print_instruction(INST7);
    print_instruction(INST8);
    print_instruction(INST9);
    print_instruction(INST10);
    print_instruction(INST11);
}
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc rv-dasm.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./rv-dasm 
🟢 [0x00000013]: addi x0, x0, 0
🟢 [0x00100093]: addi x1, x0, 1
🟢 [0x00200113]: addi x2, x0, 2
🟢 [0xFFF00193]: addi x3, x0, -1
🟢 [0x7FF00213]: addi x4, x0, 2047
🟢 [0x00308F93]: addi x31, x1, 3
🟢 [0x00410413]: addi x8, x2, 4
🟢 [0x00820813]: addi x16, x4, 8
🟢 [0x01040893]: addi x17, x8, 16
🟢 [0xFF040893]: addi x17, x8, -16
🟢 [0x80040893]: addi x17, x8, -2048
🟢 [0x0AA00093]: addi x1, x0, 170
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

Y estas son las pruebas unitarias:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc --test rv-dasm.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./rv-dasm 

running 8 tests
test test_get_func7 ... ok
test test_get_func3 ... ok
test test_get_imm12 ... ok
test test_get_opcode ... ok
test test_get_rd ... ok
test test_get_rs1 ... ok
test test_get_rs2 ... ok
test test_sign_ext ... ok

test result: ok. 8 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

El siguiente paso es construir un array de constantes, con las instrucciones a desensamblar, y recorrerlo...
Pero primero hay que saber más sobre arrays

## Arrays

* **array-01.rs**

Ejemplo de construcción de un array, y de impresión de sus elementos

```rust
//-- Pruebas con arrays
//-- Los arrays en rust tienen siempre tamaño fijo
//-- y su tipo es homogéneo

fn main() {

    //-- Array de 5 elementos
    let a = [10, 20, 30, 40, 50];

    //-- Imprimir el array completo
    //-- NOTA: hay que usar {:?} para imprimir arrays
    println!("Array: {:?}", a);

    //-- Acceder a los elementos individuales, mediante
    //-- su índice que empieza por 0
    println!("Elemento 0: {}", a[0]);
    println!("Elemento 1: {}", a[1]);
    println!("Elemento 2: {}", a[2]);
    println!("Elemento 3: {}", a[3]);
    println!("Elemento 4: {}", a[4]);
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc array-01.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./array-01 
Array: [10, 20, 30, 40, 50]
Elemento 0: 10
Elemento 1: 20
Elemento 2: 30
Elemento 3: 40
Elemento 4: 50
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ 
```

* **array-02.rs**

Para saber la longitud del array utilizamos el método **len()**

```rust
//-- Pruebas con arrays

fn main() {

    //-- Array de 5 elementos
    let a = [10, 20, 30, 40, 50];

    //-- Imprimir el array completo
    println!("Array: {:?}", a);

    //-- Imprimir longitud del array
    println!("Longitud: {}", a.len());

}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc array-02.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./array-02
Array: [10, 20, 30, 40, 50]
Longitud: 5
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ 
```
## rv-dasm

Voy a refactorizar algunas funciones, según voy a prendiendo cosas de rust

* **rv-dasm-02.rs**

He creado esta función:

```rust
fn is_type_i(opcode: u32) -> bool {
//────────────────────────────────────────────────
// Entrada: opcode RISC-V
// Salida: true si es una instrucción tipo I
//────────────────────────────────────────────────
    //-- Las instrucciones de tipo I son bien las de tipo
    //-- aritmético (ADDI, ANDI, ORI,...) o las de LOAD (LW, LH, LB,...)
    if opcode == OPCODE_I_ARITH || opcode == OPCODE_I_LOAD {
        true
    } else {
        false
    }
}
```

Observamos que if ex **una expresión**. No hay `;` tras true y false. Lo que hace `if` es devolver uno de los dos valores. Ese valor devuelto es el que la propia función, a su vez, devuelve. Al ser los if expresiones, se puede **retornar**, asignar,...

Esta es la función de pruebas:

```rust
#[test]
fn test_is_type_i() {
  //-- Test de la función is_type_i

  //-- Tipos correctos
  assert!(is_type_i(OPCODE_I_ARITH));
  assert!(is_type_i(OPCODE_I_LOAD));
  assert!(is_type_i(0x13));  //-- ADDI
  assert!(is_type_i(0x03));  //-- LW

  //-- Tipos incorrectos
  assert!(!is_type_i(0x00));
  assert!(!is_type_i(0x01));
  assert!(!is_type_i(0x02));
  assert!(!is_type_i(0x04));
  assert!(!is_type_i(0xFF));
}
```

Pasamos los tests completos:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./rv-dasm-02 

running 9 tests
test test_get_func3 ... ok
test test_get_imm12 ... ok
test test_get_func7 ... ok
test test_get_opcode ... ok
test test_get_rd ... ok
test test_get_rs1 ... ok
test test_get_rs2 ... ok
test test_is_type_i ... ok
test test_sign_ext ... ok

test result: ok. 9 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ 
```

## Bucles for

Los arrays se recorren muy fácilmente con los bucles for:

* **for-01.rs**

```rust
//-- Pruebas con arrays y bucles 

fn main() {

    //-- Array de 5 elementos
    let a = [10, 20, 30, 40, 50];

    //-- Imprimir el array completo
    println!("Array: {:?}", a);

    //-- Imprimir longitud del array
    println!("Longitud: {}", a.len());

    //-- Recorrer el array imprimiendo cada elemento
    for element in a.iter() {
        println!("Elemento: {}", element);
    }   

    //-- Recorrer el array usando el índice
    for i in 0..a.len() {
        println!("Elemento {} --> {}", i, a[i]); 
    }

}
```

Podemos acceder directamente al elemento, usando el **interador**  .iter(). O bien podemos utilizar el índice, desde un valor inicial (0) hasta uno final (excluido). Esto de denominan rangos (Range)

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc for-01.rs
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./for-01 
Array: [10, 20, 30, 40, 50]
Longitud: 5
Elemento: 10
Elemento: 20
Elemento: 30
Elemento: 40
Elemento: 50
Elemento 0 --> 10
Elemento 1 --> 20
Elemento 2 --> 30
Elemento 3 --> 40
Elemento 4 --> 50
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

## rv-dasm

* **rv-dasm-03.rs**

He refactorizado el programa principal para meter las instrucciones en un array constante, y luego usar un bucle para recorrerlo, mostrando cada instrucción en humano

```rust
//────────────────────────────────────────────────
//  PROGRAMA PRINCIPAL
//────────────────────────────────────────────────
fn main() {

    //-- Instrucciones RISC-V a desensamblar
    const INSTS: [u32; 12] = [
        0x00000013_u32, // 1: addi x0, x0, 0
        0x00100093_u32, // 2: addi x1, x0, 1
        0x00200113_u32, // 3: addi x2, x0, 2
        0xfff00193_u32, // 4: addi x3, x0, -1
        0x7ff00213_u32, // 5: addi x4, x0, 0x7ff
        0x00308f93_u32, // 6: addi x31, x1, 3
        0x00410413_u32, // 7: addi x8, x2, 4
        0x00820813_u32, // 8: addi x16, x4, 8
        0x01040893_u32, // 9: addi x17, x8, 16
        0xff040893_u32, // 10: addi x18, x8, -16
        0x80040893_u32, // 11: addi x17, x8, -2048
        0x0aa00093_u32  // 12: addi x1, x0, 0xAA    
    ];
 
    //-- Desensamblar las instrucciones
    for i in 0..INSTS.len() {
        print_instruction(INSTS[i]);
    }      
}
```

* **Resultado**:

```rust
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc rv-dasm-03.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./rv-dasm-03
🟢 [0x00000013]: addi x0, x0, 0
🟢 [0x00100093]: addi x1, x0, 1
🟢 [0x00200113]: addi x2, x0, 2
🟢 [0xFFF00193]: addi x3, x0, -1
🟢 [0x7FF00213]: addi x4, x0, 2047
🟢 [0x00308F93]: addi x31, x1, 3
🟢 [0x00410413]: addi x8, x2, 4
🟢 [0x00820813]: addi x16, x4, 8
🟢 [0x01040893]: addi x17, x8, 16
🟢 [0xFF040893]: addi x17, x8, -16
🟢 [0x80040893]: addi x17, x8, -2048
🟢 [0x0AA00093]: addi x1, x0, 170
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

No hay test nuevos. Los antiguos se siguen pasando sin problemas:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc --test rv-dasm-03.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./rv-dasm-03

running 9 tests
test test_get_imm12 ... ok
test test_get_opcode ... ok
test test_get_func7 ... ok
test test_get_func3 ... ok
test test_get_rs1 ... ok
test test_get_rd ... ok
test test_get_rs2 ... ok
test test_is_type_i ... ok
test test_sign_ext ... ok

test result: ok. 9 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

## Cadenas

Voy a empezar a trabajar con cadenas en Rust. Necesito que la salida del desensamblador sea una cadena, que luego se puede imprimir o no... lo bueno de separarlo así es que puedo hacer funciones de test para comprobar las diferentes familias de instrucciones. Ahora no se puede porque sólo se llevan a la consola

## Caracteres

Pero primero vamos con lo básico: caracteres

Empezamos por lo más básico: Definir una variable de tipo caracter e imprimirla:

* **char-01.rs**

```rust
//-- Pruebas con el tipo char

fn main() {

    //-- Variable de tipo char
    let a: char = 'a';

    println!("El valor de a es: {}", a);
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc char-01.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./char-01 
El valor de a es: a
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ 
```

* Ejemplo **char-02.rs**

El tamaño de la variable char es de 32 bits (4 bytes). Es debido a que permite almacenar caracteres unicode

```rust
//-- Pruebas con el tipo char

fn main() {

    //-- Variable de tipo char
    let a: char = 'a';

    println!("El valor de a es: {}", a);

    //-- Imprimir el tamaño de la variable
    println!("El tamaño de a es: {} bytes", std::mem::size_of_val(&a));
    println!("El tamaño de char es: {} bytes", std::mem::size_of::<char>());    
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc char-02.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./char-02 
El valor de a es: a
El tamaño de a es: 4 bytes
El tamaño de char es: 4 bytes
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

* Ejemplo **char-03.rs**

En este ejemplo utilizamos caracteres unicode

```rust
//-- Probando caracteres unicode

fn main() {
    // Caracteres unicode
    let char1 = 'a'; // Letra a
    let char2 = 'ñ'; // Letra ñ
    let char3 = 'ü'; // Letra ü
    let char4 = '😊'; // Emoji
    let char5 = '🟢'; 
    let char6 = '🚀'; // Cohete
    let char7 = '─'; 

    println!("Caracter 1: {}", char1);
    println!("Caracter 2: {}", char2);
    println!("Caracter 3: {}", char3);
    println!("Caracter 4: {}", char4);
    println!("Caracter 5: {}", char5);
    println!("Caracter 6: {}", char6);
    println!("Caracter 7: {}", char7);   
}
```

* **Resultado**:
```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc char-03.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./char-03 
Caracter 1: a
Caracter 2: ñ
Caracter 3: ü
Caracter 4: 😊
Caracter 5: 🟢
Caracter 6: 🚀
Caracter 7: ─
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ 
```

* Ejemplo: **char-04.rs**

Este es el mismo ejemplo, pero empleando lo que ya sabemos: arrays y bucle for...

```rust
//-- Probando caracteres unicode

fn main() {

    let chars = [
        'a', // Letra a
        'ñ', // Letra ñ
        'ü', // Letra ü
        '😊', // Emoji
        '🟢', // Círculo verde
        '🚀', // Cohete
        '─'  // Línea horizontal
    ];

    //-- Imprimir los caracteres
    for c in chars.iter() {
        print!("{} ", c);
    }
    println!();    
}
``` 

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc char-04.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./char-04 
a ñ ü 😊 🟢 🚀 ─ 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ 
```

## Caracteres ASCII

También es posible trabajar directamente con caracteres ASCII. El tipo usado es `u8`. Para definir caracteres ASCII usando literales hay que poner el prefijo `b`. Por ejemplo: b'a', b'0', b'A'...

Para imprimir un elmento `u8` como carácter ascii hay que transformarlo en char usando `as`

* Ejemplo **char-05.rs**

```rust

fn main() {

   //-- Ejemplo de caracter ascii
   let char1: u8 = b'a';

   //-- Tamaño de char1
   println!("Tamaño de char1: {} byte", std::mem::size_of_val(&char1));

   //
   println!("Valor de char1: {}", char1);
   println!("Impresión como carácter: {}", char1 as char);
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc char-05.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./char-05
Tamaño de char1: 1 byte
Valor de char1: 97
Impresión como carácter: a
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

## Cadenas

Vamos a por las cadenas. El tipo básico que define las cadenas es &str (Referencia a cadena). Las cadenas literales se define utilizando las dobles comillas `"`

* Ejemplo **cad-01.rs**

```rust
//-- Ejemplos de cadenas

fn main() {

    //-- El tipo basico de las cadenas es &str
    //-- (Referencia a una cadena)
    //-- Las cadenas se define en utf8, y pueden contener
    //-- cualquier caracter unicode

    let cad1: &str = "🟢Hola!!🙂";
    let cad2: &str = "Holi!";

    //-- Imprimir las cadenas
    println!("Valor de cad1: {}", cad1);
    println!("Valor de cad2: {}", cad2);
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc cad-01.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./cad-01 
Valor de cad1: 🟢Hola!!🙂
Valor de cad2: Holi!
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ 
```

* Ejemplo **char-02.rs**

No es necesario indicar el tipo `&str` explícitamente al crear la cadena, porque rust lo induce

```rust
//-- Ejemplos de cadenas

fn main() {

    let cad1  = "🟢Hola!!🙂";
    let cad2  = "Holi!";

    //-- Imprimir las cadenas
    println!("Valor de cad1: {}", cad1);
    println!("Valor de cad2: {}", cad2);
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc cad-02.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./cad-02 
Valor de cad1: 🟢Hola!!🙂
Valor de cad2: Holi!
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ 
```

* Ejemplo **char-03.rs**

Las cadenas las podemos utilizar en las expresiones, como si fuesen variables normales. Lo que se devuelve es la referencia (el puntero a la cadena)

```rust
/-- Ejemplos de cadenas

fn main() {

    let formal = true;

    //-- Cadena condicional

    let saludo = if formal {
        "Hola, ¿cómo está usted?"
    } else {
        "🟢¡Holi!!!🙂"
    };


    println!("{}", saludo);    
}
```

* **Resultado**:

Lo ejecutamos dos veces, cambiando en cada caso el valor de la variable `formal`. Vemos que efectivamente salen cadenas distintas

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc cad-03.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./cad-03 
Hola, ¿cómo está usted?
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc cad-03.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./cad-03 
🟢¡Holi!!!🙂
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

* Ejemplo: **char-04.rs**

Las cadenas se pueden definir como **estáticas**. Esto significa que nunca se van a modificar a lo largo del programa, y por tanto el compilador las puede guardar en el mismo fichero que el ejecutable. Son como código máquina

Esto nos interesará cuando creemos funciones que devuelvan una cadena. La cadena debe ser estática para indicar que no se puede eliminar (no está guardada por tanto en la pila que va y viene con las funciones, sino que está en una zona fija de memoria)

```rust
fn main() {

    //-- Cadena estática
    let cad1: &'static str = "🟢Hola!!🙂";

    //-- Imprimir la cadena
    println!("Valor de cad1: {}", cad1);
}
```

* **Resultado**: El esperado:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc cad-04.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./cad-04 
Valor de cad1: 🟢Hola!!🙂
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

* Ejemplo: **cad-05.rs**

La cadena la crea la función, y devuelve la referencia. Como es estática no se elimina nunca de memoria

```rust
//-- Funcion que devuelve una cadena
//-- La cadena devuelta debe ser estática
//-- Es una referencia que nunca se libera
//-- y por tanto no desaparece al acabar la función
fn saludo_formal(formal: bool) -> &'static str {
    if formal {
        "Hola, ¿cómo está usted?"
    } else {
        "🟢¡Holi!!!🙂"
    }
}


fn main() {

    println!("{}", saludo_formal(true));    

}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc cad-05.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./cad-05 
Hola, ¿cómo está usted?
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

* Ejemplo: **cad-06.rs**

Normalmente se usan cadenas dinámicas, que se guardan en el heap. Se le pide espacio de memoria al sistema operativo y se coloca la cadena ahí. Luego se pasa como referencia. Cuando se deja de usar la cadena se libera el espacio. Todo esto está dentro de la biblioteca **std**

Este programa crea una cadena dinámica, la imprime, y luego se libera. Esta liberación se hace automáticamente una vez se sale del ámbito de main

```rust
fn main() {

    //-- Crear una cadena dinámica
    let cad1 = String::from("🟢¡Holi!!!🙂");

    //-- Imprimirla
    println!("{}", cad1);
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./cad-06 
🟢¡Holi!!!🙂
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

* Ejemplo: **cad-07.rs**

En este ejemplo se crean 2 ámbito: el global de main, y uno dentro de este. En cada ámbito se crea una cadena dinámicamente. Al salir del ámbito interior, la variable cad2 desaparece, y rust libera el espacio. Esto se hace automáticamente en tiempo de compilación. Es posible porque se siguen unas reglas básicas, y rust es capaz de determina cuándo se crea la cadena y cuándo se deja de usar

```rust
fn main() {

    //-- Crear una cadena dinámica
    let cad1 = String::from("🟢¡Holi!!!🙂");

    //-- Nuevo ámbito
    {
        //-- Crear otra cadena dinamica
        let cad2 = String::from("🟢Cadena 2");

        println!("{}", cad2)
    } //-- Aquí cad2 desaparece, y el espacio se libera

    //-- Imprimir la otra cadena
    println!("{}", cad1);

} //-- Aquí cad1 desaparece, liberando el espacio
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./cad-07 
🟢Cadena 2
🟢¡Holi!!!🙂
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

* Ejemplo: **cad-08.rs**

En este ejemplo hacemos una función de conversión de entero a string. La función toma un valor y devuelve una cadena dinámica con ese valor convertido a cadena. Esta cadena llega al programa principal y se imprime. Esto es la base para el desensamblador

```rust
fn int_to_str(value: i32) -> String {
//------------------------------------------
//-- Convertir un numero a una cadena
//-- ENTRADA: valor
//-- SALIDA: Cadena
//-----------------------------------------
    format!("{}", value)
}

fn main() {

    //-- Convertir un entero
    let cad = int_to_str(255);

    //-- Imprimirlo
    println!("{}", cad)
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc cad-08.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./cad-08 
255
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

## rv-dasm

Con todo lo aprendido ya está creada la primera versión de la función get_inst_string() para obtener la cadena asociada a un código máquina. Ahora ya se pueden hacer pruebas específicas. Todo lo relacionado con la instrucción addi se ha llevado a la función de test: test_get_instr_string_addi()

* **rv-dasm-04.rs**

El programa principal ahora sólo prueba dos instrucciones addi (el resto están en la función de prueba)

(No se muestra el código completo)  

```rust
fn get_instr_string(inst: u32) -> String {

    //-- Extraer el opcode de la instrucción  
    let opcode = get_opcode(inst);

    //-- Comprobar el tipo de instrucción que es, según el opcode
    if is_type_i(opcode) {

        //-- Sabemos el formato, podemos obtener todos los campos
        let rd = get_rd(inst);
        let func3 = get_func3(inst);
        let rs1 = get_rs1(inst);
        let imm = get_imm12(inst);

        //-- Distinguir entre el tipo I de instruccion:
        //--   - Instrucciones aritmeticas (ADDI, ANDI, ORI,...)
        //--   - Instrucciones de carga (LW, LH, LB,...)
        if opcode == OPCODE_I_ARITH {

            //-- Según el campo func3, podemos distinguir
            //-- entre las diferentes instrucciones aritméticas
            if func3 == FUNC3_I_ADDI {
                format!("addi x{}, x{}, {}", rd, rs1, imm as i32)
            } else {
                String::from(" * Instrucción: I-ARITH DESCONOCIDA")
            }

        } else if opcode == OPCODE_I_LOAD {
            format!("     * I-LOAD: x{} = Mem[x{} + {:#X}]", rd, rs1, imm)
        } else {
            println!("   - Instrucción: DESCONOCIDA");
            print_fields(inst);
            String::from("DESCONOCIDA")
        }

    } else {
        println!("   - Instrucción: DESCONOCIDA");
        print_fields(inst);
        String::from("DESCONOCIDA")
    }
}


//────────────────────────────────────────────────
//  PROGRAMA PRINCIPAL
//────────────────────────────────────────────────
fn main() {

    //-- Instrucciones RISC-V a desensamblar
    let insts = [
        0x00100093, // addi x1, x0, 1
        0x00200113, // addi x2, x0, 2   
    ];


    for i in 0..insts.len() {

        let machine_code: u32 = insts[i];

        //-- Pasar la instruccion a String
        let inst: String = get_instr_string(insts[i]);

        //-- Imprimirla!
        println!("🟢 [{machine_code:#010X}]: {inst}");

    }
}
```
Este es el **resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc rv-dasm-04.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./rv-dasm-04 
🟢 [0x00100093]: addi x1, x0, 1
🟢 [0x00200113]: addi x2, x0, 2
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

Y esta es la función de test:

```rust
#[test]
fn test_get_instr_string_addi() {
    //-- Test de la funcion get_instr_string
    //-- Instrucciones addi 

    assert_eq!(get_instr_string(0x00000013), "addi x0, x0, 0");
    assert_eq!(get_instr_string(0x00100093), "addi x1, x0, 1");
    assert_eq!(get_instr_string(0x00200113), "addi x2, x0, 2");
    assert_eq!(get_instr_string(0xfff00193), "addi x3, x0, -1");
    assert_eq!(get_instr_string(0x7ff00213), "addi x4, x0, 2047");
    assert_eq!(get_instr_string(0x00308f93), "addi x31, x1, 3");
    assert_eq!(get_instr_string(0x00410413), "addi x8, x2, 4");
    assert_eq!(get_instr_string(0x00820813), "addi x16, x4, 8");
    assert_eq!(get_instr_string(0x01040893), "addi x17, x8, 16");
    assert_eq!(get_instr_string(0xff040893), "addi x17, x8, -16");
    assert_eq!(get_instr_string(0x80040893), "addi x17, x8, -2048");
    assert_eq!(get_instr_string(0x0aa00093), "addi x1, x0, 170");    
}
```

Resultado de las pruebas:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ rustc --test rv-dasm-04.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$ ./rv-dasm-04 

running 10 tests
test test_get_func7 ... ok
test test_get_func3 ... ok
test test_get_rd ... ok
test test_get_opcode ... ok
test test_get_imm12 ... ok
test test_get_instr_string_addi ... ok
test test_get_rs1 ... ok
test test_get_rs2 ... ok
test test_is_type_i ... ok
test test_sign_ext ... ok

test result: ok. 10 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-10$
```

# 2025-07-12

El desensamblador lo he renombrado a icerv-dasm y me lo he llevado a su propio repositorio:

https://github.com/Obijuan/icerv-dasm

Ahí ya puedo utilizar la extensión de rust sin problemas. El desarrollo lo continuo por allí, aunque las cosas que voy probando y aprendiendo las pondré en este log
 
# 2025-07-22

Voy a seguir aprendiendo cosas y documentándolas aquí. Todo lo aprendido lo iré incorporando al desensamblador del RV

## Tipos enumerados

* **enum-01.rs**

Vamos a hacer pruebas con los tipos enumerados. Empezamos por este programa, donde definimos el tipo enumerado `Test`, y creamos una variable de este tipo... el problema surge a la hora de imprimir su valor para depurar

```rust
//-- Pruebas de los tipos enumerados

//-- Definimos un enumerado simple
enum Test {
    Valor1,
    Valor2,
    Valor3,
}

fn main() {
    let a = Test::Valor1;

    //-- Los enumerados por defecto NO se pueden imprimir
    //-- Este codigo da un error de compilación 
    //-- Con :? se pueden imprimir variables para depuración
    println!("El valor de 'a' es: {:?}", a);
}
``` 

Este programa produce un error de compilación porque la macro println!() no sabe cómo imprimir el tipo de numerado. El patrón `:?` indica a la macro que se quiere imprimir una variable especial, en modo depuración

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ rustc  enum-01.rs 
error[E0277]: `Test` doesn't implement `Debug`
  --> enum-01.rs:16:42
   |
16 |     println!("El valor de 'a' es: {:?}", a);
   |                                          ^ `Test` cannot be formatted using `{:?}`
   |
   = help: the trait `Debug` is not implemented for `Test`
   = note: add `#[derive(Debug)]` to `Test` or manually `impl Debug for Test`
   = note: this error originates in the macro `$crate::format_args_nl` which comes from the expansion of the macro `println` (in Nightly builds, run with -Z macro-backtrace for more info)
help: consider annotating `Test` with `#[derive(Debug)]`
   |
4  + #[derive(Debug)]
5  | enum Test {
   |

error: aborting due to 1 previous error

For more information about this error, try `rustc --explain E0277`.
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ 
```

El error da la solución... Para poder imprimir el tipo enumerado hay que añadir `#[derive(Debug)] que lo que hace es ampliar este tipo enumerado añadiendo los métodos necesarios para poderlo imprimir con `:?`

* **enum-02.rs**

```rust
//-- Pruebas de los tipos enumerados

//-- Definimos un enumerado simple

//-- Con este atributo el compilador añade los métodos necesarios al 
//-- tipo Test para que se pueda imprimir
//-- Este atributo sólo afecta al enum Test
#[derive(Debug)]
enum Test {
    Valor1,
    Valor2,
    Valor3,
}

fn main() {
    let a = Test::Valor1;
    let b = Test::Valor2;
    let c = Test::Valor3;

    //-- Imprimir el tipo enumerado
    //-- Ahora ya NO da error
    println!("El valor de 'a' es: {:?}", a);
    println!("El valor de 'b' es: {:?}", b);
    println!("El valor de 'c' es: {:?}", c);
}
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ rustc  enum-02.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ ./enum-02 
El valor de 'a' es: Valor1
El valor de 'b' es: Valor2
El valor de 'c' es: Valor3
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ 
```

Ahora ya sí se imprimen los valores enumerados. ¡Me encanta Rust!. Ahora ya sí que lo voy entendiendo! El atributo derive lo que hace es "derivar" el interfaz Debug para la estructura/tipo enumerado definido. El compilador simplemente añade su implementación, y ya está...

* **enum-03.rs**

```rust
//-- Pruebas de los tipos enumerados

//-- Definimos un enumerado simple
enum Test {
    Valor1,
    Valor2,
    Valor3,
}

fn main() {
    let a:Test = Test::Valor1;

    //-- Imprimir el tipo enumerado
    //-- Con match podemos hacer una cosa u otra en función
    //-- del valor de la variable
    match a {
        Test::Valor1 => println!("El valor es Valor1"),
        Test::Valor2 => println!("El valor es Valor2"),
        Test::Valor3 => println!("El valor es Valor3"),
    }
}
```

Este es el resultado:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ rustc  enum-03.rs 
warning: variants `Valor2` and `Valor3` are never constructed
 --> enum-03.rs:6:5
  |
4 | enum Test {
  |      ---- variants in this enum
5 |     Valor1,
6 |     Valor2,
  |     ^^^^^^
7 |     Valor3,
  |     ^^^^^^
  |
  = note: `#[warn(dead_code)]` on by default

warning: 1 warning emitted

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ ./enum-03 
El valor es Valor1
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ 
```

El warning es debido a que no se están usando todos los tipos definidos. NO tiene mayor importancia

* **enum-04.rs**

Los tipos enumerados tiene un valor entero asignado, que por defecto empieza en 0. Lo podemos utilizar convirtiéndolo a i32

```rust
//-- Pruebas de los tipos enumerados

//-- Definimos un enumerado simple
enum Test {
    Valor1,  //-- Valor 0
    Valor2,  //-- Valor 1
    Valor3,  //-- Valor 2
}

fn main() {

    //-- Los tipos enumerados tiene valores por defecto (son numeros)
    //-- Podmeos usar su valor cambiando al tipo i32
    println!("Valor1: {}", Test::Valor1 as i32);
    println!("Valor2: {}", Test::Valor2 as i32);
    println!("Valor3: {}", Test::Valor3 as i32);
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ rustc enum-04.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ ./enum-04 
Valor1: 0
Valor2: 1
Valor3: 2
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ 
```

Estos valores los podemos asignar como nosotros queramos... lo cual es MUY MUY interesante... Por ejemplo puede servir para codificar los opcodes del RISCV

* **enum-05.rs**

```rust
//-- Pruebas de los tipos enumerados

//-- Enumerado para los opcodes de un RISC-V
enum Opcode {
    TipoR = 0b_01100_11,
    TipoS = 0b_01000_11,
    TipoB = 0b_11000_11,
    TipoUlui = 0b_01101_11,
    TipoUauipc = 0b_00101_11,
    TipoJjal = 0b_11011_11,
    TipoJjalr = 0b_11001_11,
    TipoEcallEbreak = 0b_11100_11,
}

fn main() {

    //-- Print Opcodes
    println!("");
    println!("Opcodes RISC-V:");
    println!("──────────────");
    println!("🟢 Tipo-R: {:#04X}", Opcode::TipoR as u8);
    println!("🟢 Tipo-S: {:#04X}", Opcode::TipoS as u8);
    println!("🟢 Tipo-B: {:#04X}", Opcode::TipoB as u8);
    println!("🟢 Tipo-U-lui: {:#04X}", Opcode::TipoUlui as u8);
    println!("🟢 Tipo-U-auipc: {:#04X}", Opcode::TipoUauipc as u8);
    println!("🟢 Tipo-J-jal: {:#04X}", Opcode::TipoJjal as u8);
    println!("🟢 Tipo-J-jalr: {:#04X}", Opcode::TipoJjalr as u8);
    println!("🟢 TipoEcallEbreak: {:#04X}", Opcode::TipoEcallEbreak as u8);
    println!("");   
}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ rustc enum-05.rs 
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ ./enum-05 

Opcodes RISC-V:
──────────────
🟢 Tipo-R: 0x33
🟢 Tipo-S: 0x23
🟢 Tipo-B: 0x63
🟢 Tipo-U-lui: 0x37
🟢 Tipo-U-auipc: 0x17
🟢 Tipo-J-jal: 0x6F
🟢 Tipo-J-jalr: 0x67
🟢 TipoEcallEbreak: 0x73

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-22$ 
```

# 2025-07-23

## Tipos enumerados

* **enum-06.rs**

Voy a seguir haciendo pruebas con los tipos enumerados. Este es un tipo para representar los registros del RISC-V, y añadir un método para imprimirlos

```rust
//-- Pruebas de tipos enumerados

//-- Tipo enumerado para representar un registro RISCV
//-- Hay que implementar la interfaz Clone y Copy para
//-- pasar el valor por copia a la funcion as_str()
#[derive(Clone, Copy)] 
enum Reg {
    X0,
    X1,
    X2,
    X3,
    X4,
    X5,
    X6,
    X7,
    X8,
    X9,
    X10,
    X11,
    X12,
    X13,
    X14,
    X15,
    X16,
    X17,
    X18,
    X19,
    X20,
    X21,
    X22,
    X23,
    X24,
    X25,
    X26,
    X27,
    X28,
    X29,
    X30,
    X31,
}    

impl Reg {
    //-- Convertir el registro a cadena
    fn as_str(&self) -> String {
        format!("x{}", *self as u8)
    }
}

fn main() {
    //-- Imprimir el valor de un registro
    let r= Reg::X10;
    println!("Registro {}", r.as_str());
}   
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-23$ rustc enum-06.rs 
warning: multiple variants are never constructed
  --> enum-06.rs:8:5
   |
7  | enum Reg {
   |      --- variants in this enum
8  |     X0,
[...] Muchos Warnings
warning: 1 warning emitted

obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-23$ ./enum-06 
Registro x10
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-23$ 
```

* **enum-07.rs**

Un experimento para el modelado de instrucciones del RISCV. El resultado es poder imprimir las instrucciones fácilmente

```rust
//-- Pruebas de tipos enumerados

//-- Tipo enumerado para representar un registro RISCV
//-- Hay que implementar la interfaz Clone y Copy para
//-- pasar el valor por copia a la funcion as_str()
#[derive(Clone, Copy)] 
enum Reg {
    X0,
    X1,
    X2,
    X3,
    X4,
    X5,
    X6,
    X7,
    X8,
    X9,
    X10,
    X11,
    X12,
    X13,
    X14,
    X15,
    X16,
    X17,
    X18,
    X19,
    X20,
    X21,
    X22,
    X23,
    X24,
    X25,
    X26,
    X27,
    X28,
    X29,
    X30,
    X31,
}    

impl Reg {
    //-- Convertir el registro a cadena
    fn as_str(&self) -> String {
        format!("x{}", *self as u8)
    }
}

enum InstructionRV32 {
    ADDI(Reg, Reg, i32),
}

impl InstructionRV32 {
    //-- Convertir la instrucción a cadena
    fn as_str(&self) -> String {
        match self {
            InstructionRV32::ADDI(rd, rs1, imm) => {
                format!("addi {}, {}, {}", rd.as_str(), rs1.as_str(), imm)
            },
        }
    }
}   

fn main() {
    //-- crear una instrucción
    let instr = InstructionRV32::ADDI(Reg::X1, Reg::X2, 10);

    //-- imprimir la instrucción
    println!("{}", instr.as_str());
    
}   
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-23$ rustc enum-07.rs 
[...]
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-23$ ./enum-07
addi x1, x2, 10
obijuan@JANEL:~/Develop/Learn-Rust/wiki/Log/2025-07-23$
```
# 2025-08-07

Ya tengo una primera versión del desensamblador icerv-dasm. También lo estoy utilizando para aprender cosas de rust, que no estoy documentando aquí. Los tipos enumerados ya los tengo controlados

Los ejemplos a partir de ahora los voy a poner en un directorio que cuelgue del home del repositiorio, para poder ejecutarlos fácilmente con el plugin de rust del vscode. He descubierto que se pueden tener todos los ejecutables de rust que quieras si se meten en el directorio src/bin/...  Se trataría de un paquete rust con mucho ejecutables, todos los que queramos. 

He creado el primer ejemplo hola mundo. La estrucutra es la siguiente:

```bash
learn-examples/
├── Cargo.lock
├── Cargo.toml
├── src
│   ├── bin
│   │   └── 2025-08-07-ex01-test.rs
│   └── main.rs
└── target
```

A partir de ahora se ejecutarán los ejemplos desde el vscode, pero se podría hacer así desde el terminal:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/learn-examples$ cargo run --bin 2025-08-07-ex01-test
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/2025-08-07-ex01-test`
Test!!!!
obijuan@JANEL:~/Develop/Learn-Rust/learn-examples$
```
# 2025-08-08

## Panic

* 2025-08-08-ex01-panic.rs

Generación de una excepción para abortar

```rust
fn main()
{
    //-- Generar una excepción para abortar
    panic!("😱😱😱😱😱😱Abortado!");
}
```

* **Resultado**:

```bash
 *  Executing task: cargo run --package learn-examples --bin 2025-08-08-ex01-panic 

   Compiling learn-examples v0.1.0 (/home/obijuan/Develop/Learn-Rust/learn-examples)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.10s
     Running `target/debug/2025-08-08-ex01-panic`

thread 'main' panicked at src/bin/2025-08-08-ex01-panic.rs:5:5:
😱😱😱😱😱😱Abortado!
stack backtrace:
   0: __rustc::rust_begin_unwind
             at /rustc/6b00bc3880198600130e1cf62b8f8a93494488cc/library/std/src/panicking.rs:697:5
   1: core::panicking::panic_fmt
             at /rustc/6b00bc3880198600130e1cf62b8f8a93494488cc/library/core/src/panicking.rs:75:14
   2: _2025_08_08_ex01_panic::main
             at ./src/bin/2025-08-08-ex01-panic.rs:5:5
   3: core::ops::function::FnOnce::call_once
             at /home/obijuan/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust/library/core/src/ops/function.rs:250:5
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
```

## Option

Ahora que los enumerados los tengo controlados, es el momento de aprender un poco más sobre **Option**. Es un enumerado que tiene 2 posibles valores: Some() y None, para indicar un resultado opcional. Si el enumerado contiene valor, este está dentro de **Some()**

Es un tipo que se usa muchísimo, y está definido en la biblioteca std, por lo que no hace falta usar use. Se puede usar directamente por defecto

* 2025-08-08-ex02-option.rs

En este ejemplo se asignan los dos valores, y se usa **unwrap()** para obtenerlos. Si existe el valor, unwrap lo devuelve, pero si NO existe se genera un **panic**

```rust
fn main()
{
    //-- Valor opcional. Asignado valor 5
    let a: Option<u8> = Some(5);

    //-- Valor opcional. Ninguno asignado
    let b: Option<u8> = None;

    //-- Con unwrap_or se optiene el valor
    println!("🟢 Valor a: {}", a.unwrap());
    println!("🟢 Valor b: {}", b.unwrap());
}
```
* **Resultado**:

```bash
🟢 Valor a: 5

thread 'main' panicked at src/bin/2025-08-08-ex02-option.rs:12:34:
called `Option::unwrap()` on a `None` value
[...]
```

* 2025-08-08-ex03-option.rs

Con el método unwrap_or() se asigna un valor por defecto si es None

```bash
fn main()
{
    //-- Valor opcional. Asignado valor 5
    let a: Option<u8> = Some(5);

    //-- Valor opcional. Ninguno asignado
    let b: Option<u8> = None;

    //-- Valor por defecto
    const DEFAULT:u8 = 0;

    //-- Con unwrap_or se optiene el valor. si es None
    //-- se devuelve un valor por defecto
    println!("🟢 Valor a: {}", a.unwrap_or(DEFAULT));
    println!("🟢 Valor b: {}", b.unwrap_or(DEFAULT));
}
```

* **Resultado**:

```bash
🟢 Valor a: 5
🟢 Valor b: 0
```

* 2025-08-08-ex04-option.rs

Con **match** se comprueban todos los valores posibles

```rust
fn main()
{
    //-- Valor opcional. Asignado valor 5
    let a: Option<u8> = Some(5);

    //-- Ningún valor asignado
    let b: Option<u8> = None;

    //-- Comprobar todos los casos de a
    match a {
        Some(valor) => {
            println!("🟢 Valor a: {}", valor); }
        None => {println!("🟢 Valor a: Ningún valor asignado");}
    }

    //-- Comprobar todos los casos de b
    match b {
        Some(valor) => {
            println!("🟢 Valor b: {}", valor); }
        None => {println!("🟢 Valor b: Ningún valor asignado");}
    }

}
```

* **Resultado**:

```bash
🟢 Valor a: 5
🟢 Valor b: Ningún valor asignado
```

* 2025-08-08-ex05-option.rs

La estructura **if let** es equivalente a **match**. Es más conveniente para usar con Option que match, pero son equivalentes

```rust
fn main()
{
    //-- Valor opcional. Asignado valor 5
    let a: Option<u8> = Some(5);

    //-- Ningún valor asignado
    let b: Option<u8> = None;

    //-- Comprobar todos los casos de a
    if let Some(valor) = a {
        println!("🟢 Valor a: {}", valor);
    }
    else {
        println!("🟢 Valor a: Ningún valor asignado");
    }

    //-- Comprobar todos los casos de b
    if let Some(valor) = b {
        println!("🟢 Valor b: {}", valor);
    }
    else {
        println!("🟢 Valor b: Ningún valor asignado");
    }

}
```

* **Resultado**:

```bash
🟢 Valor a: 5
🟢 Valor b: Ningún valor asignado
```

* 2025-08-08-ex06-option.rs

Otro método es **expect**, que imprime un mensaje y luego provoca un panic en caso de valor None

```rust
fn main()
{
    //-- Valor opcional. Asignado valor 5
    let a: Option<u8> = Some(5);

    //-- Ningún valor asignado
    let b: Option<u8> = None;

    //-- Comprobar todos los casos de a
    println!("🟢 Valor a: {}", a.expect("No asignado"));
    

    //-- Comprobar todos los casos de b
    println!("🟢 Valor b: {}", b.expect("No asignado"));

    println!("Este mensaje NO se imprime porque se aborta antes")
}
```

* **Resultado**:

```bash
🟢 Valor a: 5

thread 'main' panicked at src/bin/2025-08-08-ex05-option.rs:15:34:
No asignado
[...]
```

## Libro: Practical Rust projects

Voy a hacer lo ejemplos del libro **Practical Rust projects**. El código fuente está en este link: https://github.com/Apress/practical-rust-projects

* **main.rs**

```rust
fn main() {

    //-- Lectura del primer argumento
    let msg = std::env::args().nth(1)
        .expect("Mensaje NO especificado. Uso: catsay < mensaje >");
    println!();
    println!("🟢 Mensaje:");
    println!("──────────────────────────────");
    println!("{}", msg);
    println!("──────────────────────────────");
    println!();
}
```

Si lo ejecutamos directamente desde visual code se produce una excepcion porque no se especifica el mensaje en los argumentos pasados

```bash
 *  Executing task: cargo run --package catsay --bin catsay 

    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.02s
     Running `target/debug/catsay`

thread 'main' panicked at src/main.rs:5:10:
Mensaje NO especificado. Uso: catsay < mensaje >
stack backtrace:
[...]
```

Los argumentos se los pasamos a través de la línea de comandos. Este es el **resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/catsay$ cargo run -- "ola ke ase"
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/catsay 'ola ke ase'`

🟢 Mensaje:
──────────────────────────────
ola ke ase
──────────────────────────────

obijuan@JANEL:~/Develop/Learn-Rust/catsay$ 
```

## Más sobre argumentos

El método std::env::args() devuelve un iterador, que nos permite movernos por los argumentos. Vamos a hacer programas de prueba para trabajar con este iterador

* **2025-08-08-ex07-args.rs**

```rust
fn main()
{
    //-- Obtener el iterador de los argumentos
    let args = std::env::args();

    println!("➡️ Argumentos:");
    println!("  🟢 Cantidad: {}", args.len());
    for arg in args {
        println!("  🟢 Argumento: {}", arg);
    }
}
```

* **Resultado 1**: cuando se ejecuta directamente obtenemos esto:

```bash
*  Executing task: cargo run --package learn-examples --bin 2025-08-08-ex07-args 

    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/2025-08-08-ex07-args`
➡️ Argumentos:
  🟢 Cantidad: 1
  🟢 Argumento: target/debug/2025-08-08-ex07-args
```

Ahora le pasamos argumentos:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/learn-examples$ cargo run --bin 2025-08-08-ex07-args -- hola como estas
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/2025-08-08-ex07-args hola como estas`
➡️ Argumentos:
  🟢 Cantidad: 4
  🟢 Argumento: target/debug/2025-08-08-ex07-args
  🟢 Argumento: hola
  🟢 Argumento: como
  🟢 Argumento: estas
obijuan@JANEL:~/Develop/Learn-Rust/learn-examples$ 
```

* **2025-08-08-ex08-args.rs**

En este ejemplo se muestra el número de orden de cada argumento

```rust
fn main()
{
    //-- Obtener el iterador de los argumentos
    let args = std::env::args();

    println!("➡️ Argumentos:");
    println!("  🟢 Cantidad: {}", args.len());

    for (i, arg) in args.enumerate() {
        println!("  🟢 Argumento {}: {}",i,arg);
    }

}
```

* **Resultado**:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/learn-examples$ cargo run --bin 2025-08-08-ex08-args -- hola como estas
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/2025-08-08-ex08-args hola como estas`
➡️ Argumentos:
  🟢 Cantidad: 4
  🟢 Argumento 0: target/debug/2025-08-08-ex08-args
  🟢 Argumento 1: hola
  🟢 Argumento 2: como
  🟢 Argumento 3: estas
obijuan@JANEL:~/Develop/Learn-Rust/learn-examples$ 
```

## Option

* **2025-08-08-ex09-option.rs**

Este es un ejemplo de Option, en el que se define una función identifidad que devuelve el mismo valor recibido, pero además lo imprime. Se utiliza un match según el caso. Si es `None` se retorna sin imprimir nada

```rust
//-- Recibir un valor (opcional) e imprimir su valor
//-- Se devuelve el propio valor recibido
//-- Es una especie de funcion identidad
fn id(a: Option<u8>) -> Option<u8> 
{
    //-- Obtener el valor de a, si existe
    //-- De lo contrario se retorna None
    let c = match a {
        Some(valor) => { valor }
        None => return None
    };

    println!("Valor: {}", c);

    return Some(c);
}

fn main()
{
    let a: Option<u8> = Some(5);
    let b: Option<u8> = None;

    //-- Imprimir el valor de a, si existe
    id(a);

    //-- Imprimir el valor de b, si existe
    id(b);

}
```

* **Resultado**:

```bash
 *  Executing task: cargo run --package learn-examples --bin 2025-08-08-ex09-option 

    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.00s
     Running `target/debug/2025-08-08-ex09-option`
Valor: 5
```

## Operador ?

* **2025-08-08-ex10-option.rs**

El operador ? es exactamente igual que el código anterior con match, pero más abreviado. Si la variable `a` es None, el operador ? retorna de la función devolviendo None

```rust
//-- Recibir un valor (opcional) e imprimir su valor
//-- Se devuelve el propio valor recibido
//-- Es una especie de funcion identidad
fn id(a: Option<u8>) -> Option<u8> 
{
    //-- Obtener el valor de a, si existe
    //-- De lo contrario se retorna None
    let c = a?;
    println!("Valor: {}", c);

    return Some(c);
}

fn main()
{
    let a: Option<u8> = Some(5);
    let b: Option<u8> = None;

    //-- Imprimir el valor de a, si existe
    id(a);

    //-- Imprimir el valor de b, si existe
    id(b);
}
```

El resultado es exactamente igual que el caso anterior:

```bash
 *  Executing task: cargo run --package learn-examples --bin 2025-08-08-ex10-option 

   Compiling learn-examples v0.1.0 (/home/obijuan/Develop/Learn-Rust/learn-examples)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.13s
     Running `target/debug/2025-08-08-ex10-option`
Valor: 5
```

## Tipo Result

El tipo Result se utiliza muchísimo. Representa un valor que es correcto (OK) o bien se retorna un Error. O uno u otro. Y cada uno puede ser de un tipo diferente

```rust
fn main()
{
    let a: Result<u8,String> = Ok(5);
    let b: Result<u8,String> = Err("Error".to_string());

    match a {
        Ok(value) => {
            println!("Valor de a: {}", value);
        }
        Err(msg) => {
            println!("Error: {}", msg);
        }
    }
    

    match b {
        Ok(value) => {
            println!("Valor de b: {}", value);
        }
        Err(msg) => {
            println!("Valor de b: {}", msg);
        }
    }
}
```

* **Resultado**:

```bash
*  Executing task: cargo run --package learn-examples --bin 2025-08-08-ex11-result 
[...]
Valor de a: 5
Valor de b: Error
```

* **2025-08-08-ex12-result.rs**

```rust
fn id(a: Result<u8, &str>) -> Result<u8, &str> 
{
    let c = a?;

    println!("Valor: {}", c);
    return Ok(c);
}

fn main()
{
    let a: Result<u8, &str> = Ok(5);
    let b: Result<u8, &str> = Err("Error");

    id(a).expect("Panic!");
    id(b).expect("panic!");
}
```

* **Resultado**

```bash
 *  Executing task: cargo run --package learn-examples --bin 2025-08-08-ex12-result 

   Compiling learn-examples v0.1.0 (/home/obijuan/Develop/Learn-Rust/learn-examples)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.12s
     Running `target/debug/2025-08-08-ex12-result`
Valor: 5

thread 'main' panicked at src/bin/2025-08-08-ex12-result.rs:15:11:
panic!: "Error"
[...]
```

## Vectores

El tipo Vec<T> es una **lista** de elementos de tipo T

* **2025-08-08-ex13-vec.rs**

En este ejemplo se crea un vector de 3 elementos, y se imprimen

```rust
fn main() 
{
    //-- Definir una lista de 3 bytes
    let v: Vec<u8> = vec![0xff, 0xaa, 0x00];

    //-- Imprimir longitud del vector
    println!("Numero de bytes: {}", v.len());

    //-- Imprimir los bytes
    for byte in v {
        println!("Byte: {:#X}", byte);
    }
}
```

* **Resultado**:

```bash
Numero de bytes: 3
Byte: 0xFF
Byte: 0xAA
Byte: 0x0
```

* **2025-08-09-ex01-vec.rs**

Con la macro `vec!` se pueden inicializar los vectores con el formato `[Elemento; valor]`

```rust
fn main() 
{
    //-- Vector de 5 elementos inicializados a 0
    //-- [Valor; tamaño]
    let v: Vec<u8> = vec![0; 5];

    //-- Imprimir longitud del vector
    println!("Numero de bytes: {}", v.len());

    //-- Imprimir los bytes
    print!("Vector: [");
    for byte in v {
        print!("{:#X} ", byte);
    }
    println!("]");
}
```

* **Resultado**:

```bash
Numero de bytes: 5
Vector: [0x0 0x0 0x0 0x0 0x0 ]
```

* **2025-08-09-ex02-vec.rs**

El vector puede ser de cualquier tipo, incluidas las cadenas:

```rust
fn main() 
{
    //-- Vector de 5 elementos inicializados a 0
    //-- [Valor; tamaño]
    let v: Vec<u8> = vec![0; 5];

    //-- Imprimir longitud del vector
    println!("Numero de bytes: {}", v.len());

    //-- Imprimir los bytes
    print!("Vector: [");
    for byte in v {
        print!("{:#X} ", byte);
    }
    println!("]");
}
```

* **Resultado**:

```bash
Numero de bytes: 3
Vector: cad1 cad2 cad3 
```

* **2025-08-09-ex03-vec.rs**

```rust
fn main() 
{
    //-- Vector de bytes vacío
    let mut v: Vec<u8> = Vec::new();

    //-- Meter elementos dinámicamente
    v.push(0x01);
    v.push(0x02);
    v.push(0x03);

    //-- Imprimir todos los elementos
    for e in v {
        println!("{}", e);
    }
}
```

* **Resultado**:

```bash
1
2
3
```

* **2025-08-09-ex04-vec.rs**

```rust
fn main() 
{
    //-- Vector de bytes vacío
    let mut v: Vec<u8> = Vec::new();

    //-- Meter elementos dinámicamente
    v.push(0x01);
    v.push(0x02);
    v.push(0x03);

    for i in 0..5 {

        //-- Leer un elemento
        let e = v.get(i);
        match e {
            Some(value) => {
                println!("Vector {}: {}", i, value);
            }
            None => {
                println!("Vector {}: No existe", i);
            }
        }
    }
}
```

* **Resultado**:

```bash
Vector 0: 1
Vector 1: 2
Vector 2: 3
Vector 3: No existe
Vector 4: No existe
```

## Lectura de la entrada estándar

**2025-08-09-ex05-stdin.rs**

```rust
//-- Modulo io de la biblioteca estándard
use std::io;

fn main() 
{
    //-- Descriptor de acceso a la entrada estándar
    let stdin = io::stdin();

    //-- Buffer donde guardar la cadena
    let mut buffer = String::new();

    println!("Introduce una cadena: ");

    //-- Leer cadena
    let status = stdin.read_line(&mut buffer);

    //-- Comprobar el resultado de la operación
    match status {
        Ok(bytes) => {
            println!("Bytes leidos: {}", bytes);
            println!("Cadena: {}", buffer);
        }
        Err(msg) => {
            println!("Error!: {}", msg);
        }
    }
}
```

* **Resultado**:

```bash
Introduce una cadena: 
vamos!!!!
Bytes leidos: 10
Cadena: vamos!!!!
```

* **2025-08-09-ex06-stdin.rs**

En este ejemplo se hace lo mismo, pero de forma más concisa

```rust
//-- Modulo io de la biblioteca estándard
use std::io;

fn main() 
{
    //-- Descriptor de acceso a la entrada estándar
    let stdin = io::stdin();

    //-- Buffer donde guardar la cadena
    let mut buffer = String::new();

    println!("Introduce una cadena: ");

    //-- Leer cadena
    //-- Terminar si hay error
    stdin.read_line(&mut buffer)
        .expect("Error en la lectura");

    println!("Cadena: {}", buffer);
}
```

* **Resultado**:

```bash
Introduce una cadena: 
holi!!!
Cadena: holi!!!
```

* **2025-08-09-ex07-stdout.rs**

```rust
//-- Modulo io de la biblioteca estándard
use std::io::{self, Write};

fn main() 
{
    //-- Descriptor para la salida estándar
    let mut stdout = io::stdout();

    //-- Descriptor para la entrada estándar
    let stdin = io::stdin();

    //-- Imprimir cadena y hacer flush!
    print!("Introduce cadena: ");
    stdout.flush().expect("Error en flush!");

    //-- Leer cadena
    let mut cad= String::new();
    stdin.read_line(&mut cad)
        .expect("Error en la lectura");

    println!("Cadena: {}", cad);
}
```

* **Resultado**:

```bash
Introduce cadena: holi!
Cadena: holi!
```

## Escritura en fichero binario

* **2025-08-09-ex08-file.rs**

En este ejemplo se genera el archivo binario "test.bin" con 4 bytes

use std::{fs::File, io::Write};

fn main() 
{
    //-- Nombre del archivo binario
    const FILE_NAME:&str = "test.bin";

    //-- Crear fichero
    let mut file = File::create(FILE_NAME)
        .expect("Error al crear el archivo!!");

    //-- Datos a escribir
    let data = [0x01, 0x02, 0x03, 0x04];

    //-- Escribir!
    file.write(&data).expect("Error en la escritura");
}

Una vez ejecutado, aparece el archivo `test.bin`. Comprobamos su contenido con el comando `hd`:

```bash
obijuan@JANEL:~/Develop/Learn-Rust/learn-examples$ ls
Cargo.lock  Cargo.toml  src  target  test.bin
obijuan@JANEL:~/Develop/Learn-Rust/learn-examples$ hd test.bin 
00000000  01 02 03 04                                       |....|
00000004
obijuan@JANEL:~/Develop/Learn-Rust/learn-examples$ 
```

## Lectura de ficheros binarios

* **2025-08-09-ex09-file.rs**

Ejemplo de lectura del archivo binario "test.bin". Su contenido se muestra en la consola

```rust
use std::{fs::File, io::Read};

fn main() 
{
    //-- Nombre del archivo binario
    const FILE_NAME:&str = "test.bin";

    //-- Abrir fichero
    let mut file = File::open(FILE_NAME)
        .expect("Error al leer fichero...");    

    //-- Buffer donde leer el contenido del fichero
    let mut buffer: Vec<u8> = Vec::new();

    //-- Leer el archivo
    file.read_to_end(&mut buffer)
        .expect("Error en la lectura!");

    //-- Imprimir todos los valores que hay en el buffer
    println!("Contenido del fichero {}", FILE_NAME);
    for byte in buffer {
        print!("{} ", byte);
    }
    println!();
}
```

* **Resultado**:

```bash
Contenido del fichero test.bin
1 2 3 4
```


(DEBUG)  
🚧 TODO 🚧



