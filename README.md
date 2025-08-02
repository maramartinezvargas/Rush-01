# 🚀 Rush 01 - Piscine 42 Madrid

## 📌 Descripción
Este proyecto corresponde al **Rush 01** de la **C Piscine** en **42 Madrid**.  
El reto consiste en programar un **solucionador de un puzzle tipo Skyscrapers** sobre un tablero de 4x4.  

El programa recibe como entrada una serie de restricciones de visibilidad (desde arriba, abajo, izquierda y derecha) y debe colocar cajas de alturas del 1 al 4 en el tablero, cumpliendo las siguientes reglas:

- Cada fila y cada columna debe contener exactamente una caja de cada altura (1, 2, 3, 4).
- Desde cada punto de vista, debe verse el número correcto de cajas según las restricciones de entrada.
- En caso de error o de que no exista solución, el programa debe imprimir `Error`.

---

## 🏆 Resultado Obtenido
✅ **Nota final:** 112/100  
*(incluyendo bonus por funcionalidades adicionales)*

---

## 📂 Estructura del Proyecto
```text
ex00/
├── *.c       # Archivos fuente
├── *.h       # Archivos de cabecera (si aplica)
└── Makefile
```
---

## ⚙️ Compilación
El programa debe compilar con:

```bash
cc -Wall -Wextra -Werror -o rush-01 *.c
```

---

## ▶️ Ejecución
Formato de ejecución:
./rush-01 "col1up col2up col3up col4up col1down col2down col3down col4down row1left row2left row3left row4left row1right row2right row3right row4right"

### Ejemplo:
```
./rush-01 "4 3 2 1 1 2 2 2 4 3 2 1 1 2 2 2" | cat -e
```
### Salida esperada:
```
1 2 3 4$
2 3 4 1$
3 4 1 2$
4 1 2 3$
```

## 🧩 Bonus (opcional)
Si se desea, el programa puede ampliarse para manejar tableros de hasta 9x9.
⚠️ Importante: si el bonus funciona pero el obligatorio no pasa las pruebas, la nota será 0.

## 📋 Normas y Reglas
Cumplir la Norma de 42 (norminette).
Compilar sin errores ni warnings con los flags -Wall -Wextra -Werror.
Solo se permiten las funciones:
write
malloc
free
La entrega debe realizarse a través del repositorio Git asignado.
Cada miembro del grupo debe conocer y poder explicar todo el código.

---

## 👩‍💻 Evaluación
Se realizará una defensa grupal.
Cada integrante debe estar al tanto del proyecto.
El código se evaluará según:
Correctitud del programa.
Cumplimiento de la Norma.
Explicación del funcionamiento durante la defensa.

---

##📜 Créditos
Proyecto realizado durante la C Piscine de 42 Madrid
Versión del enunciado: 7.2
