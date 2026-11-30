<div align="center">

# 📝 Fundamentos 01 - C + Shell

### Serie de ejercicios que consolida los conceptos fundamentales de C aprendidos durante la Piscine de 42

<br>

<img src="https://skillicons.dev/icons?i=c,bash" height="48" alt="C y Bash"><img src="assets/icon-make.svg" height="48" alt="GNU Make">

![Ejercicios](https://img.shields.io/badge/ejercicios-28-brightgreen?style=flat-square)
![Módulos](https://img.shields.io/badge/m%C3%B3dulos-11-blue?style=flat-square)
![Flags](https://img.shields.io/badge/gcc-Wall_Wextra_Werror-A42E2B?style=flat-square)
![Plataforma](https://img.shields.io/badge/plataforma-Linux_%C2%B7_macOS-lightgrey?style=flat-square&logo=linux&logoColor=white)

[Português](README.pt.md) · [English](README.md) · **Español**

</div>

---

## 📌 Descripción

Serie de ejercicios que consolida los conceptos fundamentales de C aprendidos durante la Piscine de 42 — desde scripting en shell hasta punteros a funciones y lectura de ficheros.

**Lenguaje:** C / Shell

---

## 🗺️ Ruta de aprendizaje

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/trilha-es-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/trilha-es-light.svg">
  <img src="assets/trilha-es-light.svg" alt="Mapa mental de la ruta de aprendizaje: nodo central Fundamentos 01 (C + Shell) ramificándose en 3 fases — Base (ex00–ex08), Núcleo del lenguaje C (ex09–ex19) y Memoria y abstracción (ex20–ex27)" width="100%">
</picture>
</div>

---

## 🏗️ Estructura del proyecto

```bash
Piscine_C_reloaded/
│
├── ex00/ … ex05/     # Shell          exo.tar · z · clean · find_sh.sh · MAC.sh · MaRViN
├── ex06/ … ex08/     # Funciones      ft_print_alphabet · ft_print_numbers · ft_is_negative
├── ex09/ … ex11/     # Punteros       ft_ft · ft_swap · ft_div_mod
├── ex12/ … ex14/     # Recursión      ft_iterative_factorial · ft_recursive_factorial · ft_sqrt
├── ex15/ … ex17/     # Cadenas        ft_putstr · ft_strlen · ft_strcmp
├── ex18/ … ex19/     # argc / argv    ft_print_params · ft_sort_params
├── ex20/ … ex21/     # malloc         ft_strdup · ft_range
├── ex22/ … ex23/     # Cabeceras      ft_abs.h · ft_point.h
├── ex24/             # libft
│   ├── Makefile
│   ├── includes/     # libft.h
│   ├── srcs/         # ft_putchar · ft_putstr · ft_strcmp · ft_strlen · ft_swap
│   └── main.c
├── ex25/ … ex26/     # Punt. func.    ft_foreach · ft_count_if
├── ex27/             # E/S ficheros
│   ├── Makefile
│   ├── ft_display_file.c
│   └── arvores.txt
│
├── README.md         # English
├── README.es.md      # Español
└── README.pt.md      # Português
```

---

## 📋 Ejercicios

### 🌱 Shell (ex00 – ex05)

*Primeros contactos con scripts de shell.*

---

### 🔧 Funciones Básicas y Condicionales (ex06 – ex08)

*Introducción a la escritura de funciones en C, uso de bucles y estructuras condicionales.*

- **ex06 — ft_print_alphabet** — Imprime el alfabeto en minúsculas usando un bucle `while`
- **ex07 — ft_print_numbers** — Imprime los dígitos del 0 al 9 usando un bucle `while`
- **ex08 — ft_is_negative** — Recibe un entero e imprime `N` si es negativo o `P` si es positivo

---

### 📍 Punteros (ex09 – ex11)

*Concepto de punteros: acceso y modificación de valores por referencia.*

- **ex09 — ft_ft** — Asigna el valor `42` a un entero mediante un puntero
- **ex10 — ft_swap** — Intercambia los valores de dos enteros mediante punteros
- **ex11 — ft_div_mod** — Calcula la división y el módulo, almacenando los resultados mediante punteros

---

### 🔁 Iteración y Recursión (ex12 – ex14)

*Comparación entre los dos enfoques para resolver el mismo problema.*

- **ex12 — ft_iterative_factorial** — Calcula el factorial de forma iterativa con `while`
- **ex13 — ft_recursive_factorial** — Calcula el factorial de forma recursiva
- **ex14 — ft_sqrt** — Devuelve la raíz cuadrada entera de un número (o 0 si no es exacta)

---

### 🔤 Manipulación de Cadenas (ex15 – ex17)

*Funciones fundamentales para trabajar con cadenas en C.*

- **ex15 — ft_putstr** — Imprime una cadena carácter a carácter
- **ex16 — ft_strlen** — Devuelve la longitud de una cadena
- **ex17 — ft_strcmp** — Compara dos cadenas lexicográficamente, devolviendo -1, 0 o 1

---

### 🧾 Argumentos de Línea de Comandos (ex18 – ex19)

*Uso de `argc` y `argv` para recibir y procesar argumentos en el terminal.*

- **ex18 — ft_print_params** — Imprime cada argumento pasado al programa en una línea separada
- **ex19 — ft_sort_params** — Ordena e imprime los argumentos en orden lexicográfico (bubble sort)

---

### 🧱 Asignación Dinámica de Memoria (ex20 – ex21)

*Uso de `malloc` para asignar memoria en tiempo de ejecución.*

- **ex20 — ft_strdup** — Duplica una cadena asignando memoria dinámicamente
- **ex21 — ft_range** — Crea y devuelve un array de enteros entre `min` y `max`

---

### 📦 Cabeceras, Macros y Structs (ex22 – ex23)

*Organización del código con ficheros de cabecera, macros y tipos personalizados.*

- **ex22 — ft_abs.h** — Define la macro `ABS(Value)` que devuelve el valor absoluto de un número
- **ex23 — ft_point.h** — Define la struct `t_point` con los campos `x` e `y` para representar un punto 2D

---

### 🔨 Makefile y Compilación (ex24)

*Automatización de la compilación con Makefile y generación de una biblioteca estática.*

- **ex24 — libft** — Crea la biblioteca estática `libft.a` con las reglas `all`, `clean`, `fclean` y `re`

---

### 🎯 Punteros a Funciones (ex25 – ex26)

*Funciones que reciben otras funciones como argumento.*

- **ex25 — ft_foreach** — Aplica una función a cada elemento de un array de enteros
- **ex26 — ft_count_if** — Cuenta cuántos elementos de un array de cadenas satisfacen una condición

---

### 📂 E/S de Ficheros (ex27)

*Lectura de ficheros usando las llamadas al sistema `open`, `read`, `write` y `close`.*

- **ex27 — ft_display_file** — Lee y muestra el contenido de un fichero pasado como argumento

---

## 💻 Cómo compilar

Para ejercicios con Makefile (ex24 y ex27):

```bash
cd ex24
make        # compila y genera libft.a
make clean  # elimina ficheros objeto
make fclean # elimina objetos y la biblioteca
make re     # recompila todo desde cero
```

Para ejercicios individuales en C:

```bash
gcc -Wall -Wextra -Werror ft_iterative_factorial.c -o factorial
./factorial
```

Para scripts de Shell:

```bash
chmod +x find_sh.sh
./find_sh.sh
```

> 💡 Las tres flags `-Wall -Wextra -Werror` son obligatorias en 42: cualquier warning se convierte en error de compilación.

---

<div align="center">

### ✨ Nota

Ejercicios de la **Piscine Reloaded** de [42](https://42.fr), resueltos como repaso de los fundamentos de C.

![42](https://img.shields.io/badge/42-Piscine-000000?style=for-the-badge&logo=42&logoColor=white)

</div>
