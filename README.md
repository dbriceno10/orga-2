# Organización de Computadores II

Repositorio de ejercicios y laboratorios de organización de computadores. Incluye diseños de lógica digital, máquinas de estados y programas en ensamblador RISC-V.

## Contenido

### Circuitos digitales

Los archivos `.circ` se abren y simulan con **Logisim-evolution**:

- `laborga2.circ`: compuertas XOR, multiplexores, sumadores, operaciones bit a bit y una ALU.
- `Lab1.circ`: XOR, multiplexores, sumadores, ALU, latch y flip-flops.
- `Lab2.circ`: circuitos combinacionales y secuenciales; incluye registros, contadores y una FSM para reconocer la secuencia `101`.

`Lab1.circ` y `laborga2.circ` fueron guardados con Logisim-evolution 4.1.0; `Lab2.circ`, con la versión 5.0.0. Para evitar incompatibilidades, ábrelos con la versión correspondiente o una posterior.

### Máquinas de estados

Los archivos `.jff` se pueden abrir con **JFLAP**:

- `contador2bit.jff`: máquina de Mealy que recorre los estados de un contador de 2 bits al recibir entradas `1`.
- `moore.jff`: máquina de Moore con estados `S0`, `S1`, `S10` y `S101`, que representa el seguimiento de la secuencia `101`.

### Ensamblador RISC-V

La carpeta `lab2/` contiene cinco ejercicios en archivos `.s`:

| Archivo | Ejercicio |
| --- | --- |
| `ex1_strlen.s` | Calcula la longitud de una cadena terminada en nulo. |
| `ex2_bitwise.s` | Extrae el canal verde de un valor RGBA mediante operaciones de bits. |
| `ex3_abi.s` | Convierte a mayúsculas las letras minúsculas de una cadena y demuestra el uso de la pila y registros preservados. |
| `ex4_broken.s` | Suma los elementos de un arreglo, procesándolos de dos en dos y manejando el elemento sobrante. |
| `ex5_decoder.s` | Decodifica palabras de entrada según su opcode: copiar, saltar, aplicar XOR o terminar. |

## Ejecución

- **Circuitos:** abre el archivo `.circ` en Logisim-evolution y selecciona el subcircuito que quieras simular.
- **Máquinas de estados:** abre el archivo `.jff` en JFLAP.
- **Programas RISC-V:** abre el `.s` en un simulador compatible con las instrucciones RISC-V y las llamadas `ecall` usadas por el programa (por ejemplo, RARS). Ejecuta cada archivo por separado; los datos de prueba y la impresión del resultado están definidos en cada programa.
