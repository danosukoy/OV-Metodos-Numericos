# Tema 4: Aproximación de Funciones

> [!NOTE]
> **Curso:** CC2104 - Métodos Numéricos  
> **Estado:** Apuntes estructurales / Pendiente de desarrollo detallado  
> **Fuentes de la Bóveda:**  
> - [[SILABO_CC2104_2026-2.md|Sílabo CC2104]] (Sección 6.4)
> - [[Análisis numérico -- Richard L_ Burden; Annette M_ Burden; Douglas J_ Faires -- 10, 2017 -- Cengage Learning Editores -- isbn13 9786075264110 -- 8b84557e0b5a5c8effd22ce47bc2737f -- Anna’s Archive.md|Burden & Faires (Capítulo 3 y 8)]]
> - [[Métodos Numéricos para Ingenieros -- Steven C_ Chapra; Raymond P_ Canale -- 7ª ed, México, D_F, 2015 -- McGraw-Hill Interamericana; McGraw-Hill -- isbn13 9781456246891 -- e023549a9fdd90a089e96f227b32a114 -- Anna’s Archive.md|Chapra & Canale (Capítulos 17 y 18)]]

---

## Contenido del Tema\\

1. **Interpolación Polinomial:**
   - **Polinomios de Lagrange:**
     $$
     P_n(x) = \sum_{i=0}^{n} y_i L_i(x), \quad \text{donde } L_i(x) = \prod_{\substack{j=0 \\ j \neq i}}^{n} \dfrac{x - x_j}{x_i - x_j}
     $$
   - **Diferencias Divididas de Newton:**
     $$
     P_n(x) = f[x_0] + \sum_{k=1}^{n} f[x_0, x_1, \dots, x_k] \prod_{j=0}^{k-1} (x - x_j)
     $$

2. **Cota del Error de Interpolación:**
   - Expresión del error al interpolar una función suave \(f \in C^{n+1}[a, b]\):
     $$
     E_n(x) = f(x) - P_n(x) = \dfrac{f^{(n+1)}(\xi)}{(n+1)!} \prod_{i=0}^{n} (x - x_i), \quad \xi \in [\min(x_i), \max(x_i)]
     $$

3. **Splines Cúbicos:**
   - Evita el **Fenómeno de Runge** observados en interpolación polinomial de grado elevado.
   - Construcción de polinomios cúbicos por tramos \(S_i(x)\) en cada subintervalo \([x_i, x_{i+1}]\), imponiendo continuidad en la función y en sus primeras dos derivadas:
     $$
     S_i(x_i) = y_i, \quad S_i'(x_{i+1}^-) = S_{i+1}'(x_{i+1}^+), \quad S_i''(x_{i+1}^-) = S_{i+1}''(x_{i+1}^+)
     $$

4. **Ajuste por Mínimos Cuadrados:**
   - Encontrar la función \(y = a_0 + a_1 x\) que minimice la suma de los errores al cuadrado:
     $$
     S_r = \sum_{i=1}^{m} \left( y_i - (a_0 + a_1 x_i) \right)^2
     $$
   - Ecuaciones normales del sistema lineal resultante:
     $$
     \begin{bmatrix}
     m & \sum_{i=1}^{m} x_i \\[6pt]
     \sum_{i=1}^{m} x_i & \sum_{i=1}^{m} x_i^2
     \end{bmatrix}
     \begin{bmatrix}
     a_0 \\[6pt]
     a_1
     \end{bmatrix}
     =
     \begin{bmatrix}
     \sum_{i=1}^{m} y_i \\[6pt]
     \sum_{i=1}^{m} x_i y_i
     \end{bmatrix}
     $$

5. **Implementación en MATLAB:**
   - Uso de `polyfit`, `polyval`, `interp1`, `spline` y funciones avanzadas de regresión.
