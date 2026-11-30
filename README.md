# Generación de armónicos de alto orden en una cadena unidimensional

**Efecto de la transición de Peierls y de la decoherencia electrónica**

Trabajo de Fin de Grado · Grado en Física · Universidad Europea de Madrid · Curso 2025-2026

| | |
|---|---|
| **Autor** | Rodrigo González Moya |
| **Director** | Luis Poderoso Labrador |
| **Codirector** | Álvaro Jiménez Galán |

📄 **Memoria completa:** [Generación de Altos Armónicos en cadenas unidimensionales.pdf](Generaci%C3%B3n%20de%20Altos%20Arm%C3%B3nicos%20en%20cadenas%20unidimensionales.pdf)

---

## Resumen

Cuando un láser intenso actúa sobre un sólido, los electrones oscilan y emiten luz en múltiplos de la frecuencia del láser: es la **generación de armónicos de alto orden (HHG)**. El espectro emitido depende de la estructura electrónica del material y, en particular, de su brecha energética.

En este trabajo se estudia una **cadena unidimensional** descrita por un Hamiltoniano *tight-binding* en dos situaciones:

- **Metal**: todos los enlaces son iguales.
- **Semiconductor**: los enlaces se alternan por la **distorsión de Peierls** (modelo SSH), lo que abre un gap.

La interacción con el láser se trata con la **ecuación maestra de Lindblad**, que permite incluir **decoherencia electrónica**. Se consideran condiciones de contorno abiertas y periódicas y distintos tamaños de cadena.

**Resultados principales**

- La distorsión de Peierls modifica tanto el espectro de armónicos como las trayectorias electrónicas.
- La decoherencia apenas afecta a los armónicos en metales, pero tiene un efecto importante en semiconductores.
- Las cadenas metálicas necesitan un tamaño mayor para alcanzar el comportamiento periódico.

**Palabras clave:** física de attosegundos · HHG · dinámica electrónica · decoherencia · modelo tight-binding · transición de Peierls

---

## Estructura del repositorio

```
├── Bandas/
│   ├── 00_teoria_modelo_dos_bandas.ipynb
│   ├── 01_curvas_teoricas_bandas_metalica_vs_dimerizada.ipynb
│   ├── 02_bandas_simuladas_metal_semi_N.ipynb
│   ├── 03_corriente_inducida_peierls.ipynb
│   └── 04_calculo_corriente_SSH_finito_infinito.ipynb
│
├── Dinamica_electronica/
│   ├── campo_electrico_snapshots.ipynb
│   ├── funciones_de_onda.ipynb
│   ├── poblaciones_sin_decoherencia/
│   └── poblaciones_con_decoherencia/
│
├── HHG_sin_decoherencia/
│   ├── Pulsos_laser/
│   │   └── pulsos_laser.ipynb  (+ figuras)
│   ├── HHG_sin_decoherencia_w0.100.ipynb
│   ├── HHG_sin_decoherencia_w0.387.ipynb
│   └── HHG_sin_decoherencia_w0.500.ipynb
│
├── HHG_con_decoherencia/
│   ├── HHG_metal_vs_semi_w0.100.ipynb
│   ├── HHG_metal_vs_semi_w0.387.ipynb
│   ├── HHG_metal_vs_semi_w0.500.ipynb
│   └── desfase.ipynb
│
└── Generación de Altos Armónicos en cadenas unidimensionales.pdf
```

### `Bandas/` — estructura electrónica

| Notebook | Contenido |
|---|---|
| `00_teoria_modelo_dos_bandas` | Desarrollo analítico (SymPy) del caso metálico puro y de la distorsión de Peierls ±δ. |
| `01_curvas_teoricas_bandas_metalica_vs_dimerizada` | Relaciones de dispersión teóricas de la cadena metálica frente a la dimerizada. |
| `02_bandas_simuladas_metal_semi_N` | Bandas obtenidas diagonalizando el Hamiltoniano para cadenas finitas de distintos tamaños N. |
| `03_corriente_inducida_peierls` | Corriente inducida por el láser en la cadena 1D con distorsión de Peierls. |
| `04_calculo_corriente_SSH_finito_infinito` | Corriente en el modelo SSH para cadenas finitas e infinitas, variando la frecuencia ω y el desfase. |

### `Dinamica_electronica/` — evolución temporal de los electrones

| Archivo / carpeta | Contenido |
|---|---|
| `campo_electrico_snapshots` | Campo eléctrico del pulso con los instantes en los que se toman las instantáneas. |
| `funciones_de_onda` | Funciones de onda en metal y semiconductor para distintos tamaños de cadena. |
| `poblaciones_sin_decoherencia/` | Evolución de las poblaciones por sitio (mapas de calor, instantáneas y animaciones) en metal (N = 50, 200, 300, 600) y semiconductor (N = 50, 100, 150, 600). |
| `poblaciones_con_decoherencia/` | Lo mismo incluyendo decoherencia: metal (N = 50, 200, 400, 600) y semiconductor (N = 50, 100, 150, 600). |

### `HHG_sin_decoherencia/` y `HHG_con_decoherencia/` — espectros de armónicos

| Archivo | Contenido |
|---|---|
| `Pulsos_laser/pulsos_laser` | Pulsos láser usados (ω = 0.100, 0.387 y 0.500 u.a.) y su envolvente mediante la transformada de Hilbert. |
| `HHG_sin_decoherencia_w*` | Espectros HHG de metal y semiconductor para cada frecuencia del láser, sin decoherencia. |
| `HHG_metal_vs_semi_w*` | Comparación de espectros HHG entre metal y semiconductor con decoherencia. |
| `desfase` | Efecto del tiempo de desfase (*dephasing*) sobre el espectro. |

---

## Cómo usar los notebooks

Los notebooks están guardados **con sus salidas**, así que las figuras se pueden ver directamente en GitHub sin ejecutar nada.

Para ejecutarlos hace falta Python 3 con:

```bash
pip install numpy scipy matplotlib pandas sympy jupyter
```

> **Nota sobre los datos.** Los notebooks de `Bandas/` son autocontenidos. El resto leen ficheros `.dat` generados por el código de simulación de la dinámica (espectros `hhg.idir.*.dat`, campo eléctrico `electric_field.total*.dat`, instantáneas `snapshot.*.dat`, `dephasing.dat`…). Estos ficheros **no se incluyen en el repositorio** por su tamaño, así que esos notebooks solo se pueden volver a ejecutar si se dispone de los datos de simulación.

---

## Cita

Si este trabajo te resulta útil, puedes citarlo como:

> González Moya, R. (2026). *Generación de armónicos de alto orden en una cadena unidimensional: efecto de la transición de Peierls y de la decoherencia electrónica*. Trabajo de Fin de Grado, Universidad Europea de Madrid.
