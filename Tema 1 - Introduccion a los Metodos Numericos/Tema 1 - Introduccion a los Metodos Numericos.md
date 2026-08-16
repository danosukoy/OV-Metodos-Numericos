# Tema 1: Introducción a los Métodos Numéricos y Análisis de Errores

> [!NOTE]
> **Curso:** CC2104 - Métodos Numéricos  
> **Fuentes de la Bóveda:** 
> - [[SILABO_CC2104_2026-2.md|Sílabo CC2104]]
> - [[Análisis numérico -- Richard L_ Burden; Annette M_ Burden; Douglas J_ Faires -- 10, 2017 -- Cengage Learning Editores -- isbn13 9786075264110 -- 8b84557e0b5a5c8effd22ce47bc2737f -- Anna’s Archive.md|Burden & Faires (10ª ed.)]]
> - [[Métodos Numéricos para Ingenieros -- Steven C_ Chapra; Raymond P_ Canale -- 7ª ed, México, D_F, 2015 -- McGraw-Hill Interamericana; McGraw-Hill -- isbn13 9781456246891 -- e023549a9fdd90a089e96f227b32a114 -- Anna’s Archive.md|Chapra & Canale (7ª ed.)]]
> - [[Numerical Methods Using Matlab -- Mathews, Fink -- 3, 1999 -- Prentice Hall -- 11104fc26c272e4777c4fe6b7c96dbc6 -- Anna’s Archive.md|Mathews & Fink (3ª ed.)]]

---

## 1. Introducción y Motivación

Los **métodos numéricos** son técnicas mediante las cuales los problemas matemáticos se reformulan de tal forma que puedan resolverse mediante operaciones aritméticas. En la práctica de la ingeniería y las ciencias computacionales, la mayoría de modelos continuos no poseen solución analítica exacta, por lo que es indispensable recurrir a aproximaciones numéricas eficientes y estables.

Dado que las computadoras operan con **memoria finita**, los cálculos numéricos están inevitablemente sujetos a **errores de representación y de procesamiento**. Comprender la naturaleza y propagación de estos errores es el primer paso crítico en los Métodos Numéricos.

---

## 2. Representación de Números en Computadoras (Estándar IEEE 754)

El estándar **IEEE 754** especifica la forma en que los sistemas de cómputo almacenan y procesan números reales en notación binaria de punto flotante.

### 2.1 Formato de Punto Flotante

Cualquier número real no nulo \(x\) se representa en notación de punto flotante binario según la ecuación:

$$
x = \underbrace{(-1)^s}_{\text{Signo}} \times \underbrace{(1 + m)}_{\text{Mantisa normalizada}} \times \underbrace{2^{E - \text{sesgo}}}_{\text{Escala exponencial}}
$$

Donde:
- \(s \in \{0, 1\}\): Bit de signo (\(0\) para números positivos, \(1\) para negativos).
- \(m\): Mantisa o fracción binaria normalizada (\(0 \le m < 1\)), con un bit implícito igual a 1 antes de la coma binaria.
- \(E\): Exponente codificado con un desplazamiento o *sesgo* (*bias*).

### 2.2 Comparación de Formatos (IEEE 754)

| Característica | Precisión Simple (`single`) | Precisión Doble (`double`) |
| :--- | :--- | :--- |
| **Tamaño total** | 32 bits | 64 bits |
| **Bit de Signo (\(s\))** | 1 bit | 1 bit |
| **Exponente (\(E\))** | 8 bits (sesgo = 127) | 11 bits (sesgo = 1023) |
| **Mantisa (\(m\))** | 23 bits | 52 bits |
| **Rango de Exponente** | \([-126, 127]\) | \([-1022, 1023]\) |
| **Rango numérico aprox.** | \(1.18 \times 10^{-38}\) a \(3.40 \times 10^{38}\) | \(2.23 \times 10^{-308}\) a \(1.79 \times 10^{308}\) |
| **Cifras decimales de precisión** | \(\sim 7\) dígitos | \(\sim 15 - 16\) dígitos |
| **Épsilon de Máquina (\(\epsilon_{\text{mach}}\))** | \(2^{-23} \approx 1.192 \times 10^{-7}\) | \(2^{-52} \approx 2.2204 \times 10^{-16}\) |

> [!IMPORTANT]
> **Épsilon de la Máquina (\(\epsilon_{\text{mach}}\)):**  
> Es el menor número flotante positivo tal que:
> $$
> 1.0 + \epsilon_{\text{mach}} > 1.0
> $$
> En MATLAB, este valor se obtiene directamente mediante la función `eps` (para `double`) o `eps('single')`.

---

## 3. Definiciones y Cuantificación de Errores

Sea \(x\) el valor exacto (verdadero) y \(\tilde{x}\) el valor aproximado.

### 3.1 Error Verdadero y Error Absoluto

$$
\begin{aligned}
\text{Error Verdadero:} \quad & E_v = x - \tilde{x} \\[6pt]
\text{Error Absoluto:} \quad & E_{\text{abs}} = |x - \tilde{x}|
\end{aligned}
$$

### 3.2 Error Relativo y Porcentual

$$
\begin{aligned}
\text{Error Relativo:} \quad & e_r = \dfrac{|x - \tilde{x}|}{|x|}, \quad \text{con } x \neq 0 \\[8pt]
\text{Error Porcentual:} \quad & \varepsilon_t = \left( \dfrac{|x - \tilde{x}|}{|x|} \right) \times 100\%
\end{aligned}
$$

### 3.3 Error Aproximado e Iterativo (\(\varepsilon_a\))

En métodos iterativos, al no conocer el valor real \(x\), se estima el error relativo comparando la iteración actual (\(x^{(k)}\)) con la anterior (\(x^{(k-1)}\)):

$$
\varepsilon_a = \left| \dfrac{x^{(k)} - x^{(k-1)}}{x^{(k)}} \right| \times 100\%
$$

### 3.4 Criterio de Parada de Scarborough

Para garantizar que un resultado numérico sea correcto en al menos \(n\) cifras significativas, se aplica la condición:

$$
\varepsilon_a < \varepsilon_s = \left(0.5 \times 10^{2-n}\right)\%
$$

---

## 4. Tipos de Errores Numéricos

```mermaid
flowchart TD
    A[Error Total Numérico] --> B[Error de Redondeo]
    A --> C[Error de Truncamiento]
    B --> B1[Derivado de la representación binaria finita IEEE 754]
    C --> C1[Derivado de la aproximación de procesos matemáticos infinitos]
```

### 4.1 Error de Redondeo (*Rounding Error*)
Surge porque la computadora solo puede representar números reales con una cantidad finita de bits (mantisa finita).

### 4.2 Error de Truncamiento (*Truncation Error*)
Ocurre cuando se reemplaza una operación matemática continua o infinita por una versión finita o discreta. La herramienta fundamental para analizarlo es la **Serie de Taylor**:

$$
f(x) = f(x_0) + f'(x_0)(x - x_0) + \dfrac{f''(x_0)}{2!}(x - x_0)^2 + \dots + \dfrac{f^{(n)}(x_0)}{n!}(x - x_0)^n + R_n(x)
$$

donde el término de residuo o error viene dado por la forma de Lagrange:

$$
R_n(x) = \dfrac{f^{(n+1)}(\xi)}{(n+1)!}(x - x_0)^{n+1}, \quad \xi \in [x_0, x]
$$

---

## 5. Propagación de Errores y Estabilidad

### 5.1 Propagación Unidimensional
Dada la función \(y = f(x)\) y una aproximación \(\tilde{x} = x + \Delta x\):

$$
\Delta y \approx \left| f'(\tilde{x}) \right| \cdot \Delta x
$$

### 5.2 Propagación Multivariable
Dada una función de varias variables \(y = f(x_1, x_2, \dots, x_n)\), si cada variable contiene un error absoluto \(\Delta x_i\):

$$
\Delta y \approx \sum_{i=1}^{n} \left| \dfrac{\partial f}{\partial x_i} \right| \Delta x_i
$$

### 5.3 Cancelación Catastrófica (Sustracción Destructiva)
Ocurre al restar dos números muy cercanos entre sí. Al eliminar los dígitos más significativos idénticos, los dígitos restantes quedan dominados por el error de redondeo.

> [!WARNING]
> **Ejemplo de Cancelación Catastrófica:**  
> Evaluar \(f(x) = \dfrac{1 - \cos(x)}{x^2}\) cuando \(x \to 0\).  
> Para \(x = 10^{-8}\), en `double` la resta \(1 - \cos(x)\) sufre cancelación catastrófica.  
> **Solución algebraicamente equivalente:** Usar la identidad trigonométrica \(1 - \cos(x) = 2\sin^2(x/2)\), obteniendo:
> $$
> g(x) = \dfrac{2\sin^2(x/2)}{x^2}
> $$

### 5.4 Número de Condición
El **número de condición** de una función cuantifica la sensibilidad del valor de salida ante pequeñas variaciones en la entrada:

$$
K = \left| \dfrac{x \cdot f'(x)}{f(x)} \right|
$$

- Si \(K \approx 1\): Problema bien condicionado.
- Si \(K \gg 1\): Problema mal condicionado (*ill-conditioned*).

---

## 6. Práctica e Implementación en MATLAB

A continuación se presentan los scripts para explorar la representación y el análisis de errores en MATLAB.

### Script 1: Análisis del Épsilon de Máquina y Tipos de Datos

```matlab
% =========================================================================
% Script 1: Demostración de IEEE 754 y Épsilon de Máquina
% =========================================================================
clear; clc; format long;

% 1. Épsilon de máquina
eps_dbl = eps;           % Precisión doble (64 bits)
eps_sgl = eps('single'); % Precisión simple (32 bits)

disp('=== Épsilon de la Máquina ===');
fprintf('Double (64 bits) : %.16e\n', eps_dbl);
fprintf('Single (32 bits) : %.8e\n\n', eps_sgl);

% 2. Demostración práctica de eps
val1 = 1.0 + (eps_dbl / 2);
val2 = 1.0 + eps_dbl;

fprintf('1.0 + (eps/2) == 1.0 ? %d\n', val1 == 1.0); % Devuelve 1 (true)
fprintf('1.0 + eps     == 1.0 ? %d\n\n', val2 == 1.0); % Devuelve 0 (false)
```

### Script 2: Evaluación de Errores y Cancelación Catastrófica

```matlab
% =========================================================================
% Script 2: Error Absoluto, Relativo y Cancelación Catastrófica
% =========================================================================
clear; clc; format long;

% 1. Evaluación de Errores
x_exacto = pi;
x_aprox  = 355 / 113;

err_abs = abs(x_exacto - x_aprox);
err_rel = err_abs / abs(x_exacto);
err_pct = err_rel * 100;

disp('=== Análisis de Error ===');
fprintf('Valor Exacto (pi) : %.15f\n', x_exacto);
fprintf('Aproximación      : %.15f\n', x_aprox);
fprintf('Error Absoluto    : %.16e\n', err_abs);
fprintf('Error Relativo    : %.16e\n', err_rel);
fprintf('Error Porcentual  : %.14f%%\n\n', err_pct);

% 2. Cancelación Catastrófica
x = 1e-8;

f_inestable = (1 - cos(x)) / (x^2);      % Inestable numéricamente
f_estable   = (2 * sin(x/2)^2) / (x^2);  % Reformulada (estable)

disp('=== Cancelación Catastrófica ===');
fprintf('Forma inestable : %.15f\n', f_inestable);
fprintf('Forma estable   : %.15f\n', f_estable);
fprintf('Valor real lim  : 0.500000000000000\n');
```

---

## 7. Referencias Cruzadas a la Bóveda

- **Sílabo:** [[SILABO_CC2104_2026-2.md|Sílabo CC2104]] (Sección 6.1).
- **Burden & Faires:** [[Análisis numérico -- Richard L_ Burden; Annette M_ Burden; Douglas J_ Faires -- 10, 2017 -- Cengage Learning Editores -- isbn13 9786075264110 -- 8b84557e0b5a5c8effd22ce47bc2737f -- Anna’s Archive.md|Capítulo 1: Aritmética de punto flotante y análisis de error]].
- **Chapra & Canale:** [[Métodos Numéricos para Ingenieros -- Steven C_ Chapra; Raymond P_ Canale -- 7ª ed, México, D_F, 2015 -- McGraw-Hill Interamericana; McGraw-Hill -- isbn13 9781456246891 -- e023549a9fdd90a089e96f227b32a114 -- Anna’s Archive.md|Capítulos 3 y 4: Aproximaciones, errores de redondeo y truncamiento]].
- **Mathews & Fink:** [[Numerical Methods Using Matlab -- Mathews, Fink -- 3, 1999 -- Prentice Hall -- 11104fc26c272e4777c4fe6b7c96dbc6 -- Anna’s Archive.md|Chapter 1: Representation of Numbers and Errors]].
