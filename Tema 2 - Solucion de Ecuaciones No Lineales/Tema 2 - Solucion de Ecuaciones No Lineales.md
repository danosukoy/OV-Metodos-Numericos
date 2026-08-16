# Tema 2: Solución de Ecuaciones No Lineales

> [!NOTE]
> **Curso:** CC2104 - Métodos Numéricos  
> **Estado:** Apuntes estructurales / Pendiente de desarrollo detallado  
> **Fuentes de la Bóveda:**  
> - [[SILABO_CC2104_2026-2.md|Sílabo CC2104]] (Sección 6.2)
> - [[Análisis numérico -- Richard L_ Burden; Annette M_ Burden; Douglas J_ Faires -- 10, 2017 -- Cengage Learning Editores -- isbn13 9786075264110 -- 8b84557e0b5a5c8effd22ce47bc2737f -- Anna’s Archive.md|Burden & Faires (Capítulo 2)]]
> - [[Métodos Numéricos para Ingenieros -- Steven C_ Chapra; Raymond P_ Canale -- 7ª ed, México, D_F, 2015 -- McGraw-Hill Interamericana; McGraw-Hill -- isbn13 9781456246891 -- e023549a9fdd90a089e96f227b32a114 -- Anna’s Archive.md|Chapra & Canale (Capítulos 5 y 6)]]

---

## Contenido del Tema

1. **Localización de Raíces:**
   - Métodos gráficos y analíticos (Teorema del Valor Intermedio).

2. **Métodos Cerrados vs. Abiertos:**
   - **Métodos cerrados (encierre):** Bisección y Regula Falsi. Requieren un intervalo \([a, b]\) tal que \(f(a) \cdot f(b) < 0\).
   - **Métodos abiertos:** Newton-Raphson, Secante, Punto Fijo. Requieren uno o dos puntos iniciales y no garantizan encierre.

3. **Método de la Bisección:**
   - Algoritmo de división sucesiva a la mitad.
   - Cota del número de iteraciones necesarias \(n\) para una tolerancia \(\text{TOL}\):
     $$
     n \ge \dfrac{\ln(b - a) - \ln(\text{TOL})}{\ln(2)}
     $$

4. **Método de Newton-Raphson:**
   - Interpretación geométrica mediante la recta tangente.
   - Fórmula iterativa:
     $$
     x_{k+1} = x_k - \dfrac{f(x_k)}{f'(x_k)}
     $$
   - Convergencia cuadrática (\(e_{k+1} \approx C \, e_k^2\)) y casos de fallo (puntos de inflexión, derivados nulos \(f'(x_k) = 0\)).

5. **Iteración de Punto Fijo:**
   - Formulación del problema equivalente: \(x = g(x)\).
   - Condición suficiente de convergencia:
     $$
     \left| g'(x) \right| < 1, \quad \forall x \in [a, b]
     $$

6. **Sistemas de Ecuaciones No Lineales:**
   - Newton-Raphson multivariable para resolver \(F(\mathbf{x}) = \mathbf{0}\) mediante el sistema lineal auxiliar con la Matriz Jacobiana \(\mathbf{J}(\mathbf{x})\):
     $$
     \mathbf{J}(\mathbf{x}_k) \cdot \Delta \mathbf{x}_k = -F(\mathbf{x}_k), \quad \text{con } \mathbf{x}_{k+1} = \mathbf{x}_k + \Delta \mathbf{x}_k
     $$
   - Matriz Jacobiana explicitada:
     $$
     \mathbf{J}(\mathbf{x}) = \begin{bmatrix} 
     \dfrac{\partial f_1}{\partial x_1} & \dfrac{\partial f_1}{\partial x_2} & \dots & \dfrac{\partial f_1}{\partial x_n} \\[8pt]
     \dfrac{\partial f_2}{\partial x_1} & \dfrac{\partial f_2}{\partial x_2} & \dots & \dfrac{\partial f_2}{\partial x_n} \\[8pt]
     \vdots & \vdots & \ddots & \vdots \\[4pt]
     \dfrac{\partial f_n}{\partial x_1} & \dfrac{\partial f_n}{\partial x_2} & \dots & \dfrac{\partial f_n}{\partial x_n} 
     \end{bmatrix}
     $$

7. **Implementación en MATLAB:**
   - Scripts y funciones para solución de ecuaciones escalares y sistemas.
