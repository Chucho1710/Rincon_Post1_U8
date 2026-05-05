# Laboratorio POST-1 – Unidad 8: Operaciones con Cadenas y Aritmética

**Asignatura:** Arquitectura de Computadores  
**Nombre** Juan Rincon

---

## Descripción General

Este laboratorio implementa en NASM bajo DOSBox programas que utilizan las instrucciones de procesamiento de cadenas **REP MOVSB**, **REP MOVSW**, **REPNE SCASB** y **REPE CMPSB** para copiar bloques de memoria, buscar caracteres en cadenas y comparar cadenas, verificando el comportamiento de los registros `SI`, `DI`, `CX` y el flag `DF` en cada operación.

---

## Entorno de Desarrollo

| Herramienta | Versión |
|---|---|
| DOSBox | 0.74 o superior |
| NASM (Netwide Assembler) | Disponible en el entorno DOSBox |
| Editor de texto | Notepad++, VS Code o similar |

---

## Estructura del Repositorio

```
apellido-post1-u8/
├── post1.asm       # Paso 1 y 2: Copia de cadena con REP MOVSB y REP MOVSW
├── post1c.asm      # Paso 3: Búsqueda de carácter con REPNE SCASB
├── post1d.asm      # Paso 4: Comparación de cadenas con REPE CMPSB
├── capturas/
└── README.md
```

---

## Descripción de las Instrucciones de Cadena Utilizadas

Las instrucciones de procesamiento de cadenas del x86 operan sobre bloques de memoria usando registros implícitos fijos. Antes de usarlas siempre se debe configurar el **flag de dirección DF**:

- `CLD` → DF=0: los punteros avanzan de dirección baja a alta (dirección normal).
- `STD` → DF=1: los punteros retroceden de alta a baja (útil para mover bloques solapados).

En todos los programas de este laboratorio se usa `CLD` (DF=0).

---

### REP MOVSB / REP MOVSW – Copia de Bloques de Memoria

`MOVSB` copia 1 byte desde `DS:SI` hacia `ES:DI` e incrementa ambos punteros en 1. `MOVSW` copia 2 bytes (una word) e incrementa los punteros en 2. El prefijo `REP` repite la operación `CX` veces, decrementando `CX` en cada iteración hasta que llega a 0.

**Registros involucrados:**

| Registro | Rol |
|---|---|
| `DS:SI` | Puntero fuente (origen) |
| `ES:DI` | Puntero destino |
| `CX` | Contador de iteraciones |
| `DF` | Dirección del avance (0 = adelante) |

En programas `.com`, `DS` y `ES` apuntan al mismo segmento. Por eso, antes de usar `MOVSB`/`MOVSW` se debe cargar `ES` con el valor de `DS` a través de `AX` como intermediario (los registros de segmento no se pueden cargar directamente con un valor inmediato):

```asm
mov ax, ds
mov es, ax
```

**Optimización con MOVSW:** para longitudes impares se copia el bloque principal con `REP MOVSW` (CX = longitud / 2) y el byte sobrante se copia con un `MOVSB` adicional, verificando la paridad con `AND ax, 1`.

---

### REPNE SCASB – Búsqueda de Carácter en Cadena

`SCASB` compara el byte en `AL` con el byte en `ES:DI` e incrementa `DI` en 1. El prefijo `REPNE` (Repeat While Not Equal) repite la operación mientras los bytes sean distintos (`ZF=0`) y `CX > 0`.

**Al terminar:**
- Si `ZF=1`: el carácter fue encontrado. `DI` apunta al byte *siguiente* al carácter hallado.
- Si `ZF=0` (`JNE` se cumple): el carácter no está en la cadena.

**Cálculo de la posición encontrada (base-0):**
```
posición = DI_final - dirección_inicio - 1
```

**Registros involucrados:**

| Registro | Rol |
|---|---|
| `AL` | Carácter a buscar |
| `ES:DI` | Puntero al inicio de la cadena |
| `CX` | Número máximo de caracteres a recorrer |
| `ZF` | Indica si se encontró coincidencia |

---

### REPE CMPSB – Comparación de Cadenas

`CMPSB` compara el byte en `DS:SI` con el byte en `ES:DI` e incrementa ambos punteros en 1. El prefijo `REPE` (Repeat While Equal) repite mientras los bytes sean iguales (`ZF=1`) y `CX > 0`.

**Al terminar:**
- Si `ZF=1`: todos los `CX` bytes comparados son iguales → cadenas idénticas.
- Si `ZF=0`: `SI` y `DI` apuntan al byte siguiente al **primer carácter diferente** → cadenas distintas.

**Registros involucrados:**

| Registro | Rol |
|---|---|
| `DS:SI` | Puntero a la primera cadena |
| `ES:DI` | Puntero a la segunda cadena |
| `CX` | Número de bytes a comparar |
| `ZF` | Indica si las cadenas son iguales |

---

## Programas del Laboratorio

### Paso 1 y 2: `post1.asm` – Copia con REP MOVSB y REP MOVSW

Copia la cadena `"HOLA, MUNDO!"` (13 bytes) desde el buffer `origen` hacia el buffer `destino` usando primero `REP MOVSB` y luego la versión optimizada con `REP MOVSW` + `MOVSB` para el byte impar. Imprime el contenido del buffer destino para verificar la copia.

**Salida esperada:**
```
Copiado: HOLA, MUNDO!
```

✅ **Checkpoint 1 (MOVSB):** El buffer `destino` contiene exactamente los 13 bytes copiados y el programa muestra `Copiado: HOLA, MUNDO!`

✅ **Checkpoint 2 (MOVSW):** La versión con `REP MOVSW` produce el mismo resultado. `REP MOVSW` copia 6 words (12 bytes) y el `MOVSB` final copia el byte 13.

---

### Paso 3: `post1c.asm` – Búsqueda con REPNE SCASB

Busca el carácter `'d'` dentro de la cadena `"Arquitectura de Computadores"` (29 caracteres). Si lo encuentra, calcula e imprime la posición en base-0. Si no lo encuentra, muestra `"No encontrado."`.

**Salida esperada:**
```
Hallado en posicion: 4
```

*(La `'d'` de `"Arquitectura"` está en el índice 4 base-0.)*

✅ **Checkpoint 3:** El programa localiza correctamente el carácter `'d'` en la posición 4. Al cambiar el carácter buscado por `'z'` (inexistente), el programa muestra `No encontrado.`

---

### Paso 4: `post1d.asm` – Comparación con REPE CMPSB

Compara dos pares de cadenas de 8 caracteres usando `REPE CMPSB` e imprime el resultado de cada comparación.

- **Caso 1:** `"NASM x86"` vs `"NASM x86"` → iguales
- **Caso 2:** `"NASM x86"` vs `"NASM ARM"` → diferentes (divergen en el quinto carácter: `'x'` ≠ `'A'`)

**Salida esperada:**
```
Iguales.
Diferentes.
```

✅ **Checkpoint 4:** `REPE CMPSB` identifica correctamente cadenas iguales y diferentes. En el caso 2, la instrucción se detiene en la posición 5 (byte donde `'x'` difiere de `'A'`).

---

## Instrucciones de Compilación (Resumen)

Dentro de DOSBox, navegar a la carpeta con los archivos `.asm` y ejecutar:

```
nasm -f bin prog_a.asm -o prog_a.com
nasm -f bin prog_b.asm -o prog_b.com
nasm -f bin prog_c.asm -o prog_c.com
nasm -f bin prog_d.asm -o prog_d.com
```

**Repositorio:** `rincon-post1-u8`