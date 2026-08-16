# Tema 3: Sistemas de Ecuaciones Lineales

> [!NOTE]
> **Curso:** CC2104 - Métodos Numéricos  
> **Estado:** Apuntes estructurales / Pendiente de desarrollo detallado  
> **Fuentes de la Bóveda:**  
> - [[SILABO_CC2104_2026-2.md|Sílabo CC2104]] (Sección 6.3)
> - [[Análisis numérico -- Richard L_ Burden; Annette M_ Burden; Douglas J_ Faires -- 10, 2017 -- Cengage Learning Editores -- isbn13 9786075264110 -- 8b84557e0b5a5c8effd22ce47bc2737f -- Anna’s Archive.md|Burden & Faires (Capítulo 7)]]
> - [[Métodos Numéricos para Ingenieros -- Steven C_ Chapra; Raymond P_ Canale -- 7ª ed, México, D_F, 2015 -- McGraw-Hill Interamericana; McGraw-Hill -- isbn13 9781456246891 -- e023549a9fdd90a089e96f227b32a114 -- Anna’s Archive.md|Chapra & Canale (Capítulo 11)]]

---

## Contenido del Tema

1. **Métodos Iterativos:**
   - Motivación frente a métodos directos (Eliminación Gaussiana, LU) para matrices dispersas de gran escala (\(A \mathbf{x} = \mathbf{b}\)).

2. **Método de Jacobi:**
   - Descomposición matricial: \(A = D - L - U\), donde \(D\) es la diagonal, \(-L\) la parte triangular inferior estricta y \(-U\) la parte triangular superior estricta.
   - Formulación matricial:
     $$
     \mathbf{x}^{(k+1)} = D^{-1}(L + U)\mathbf{x}^{(k)} + D^{-1}\mathbf{b}
     $$
   - Formulación por componentes:
     $$
     x_i^{(k+1)} = \dfrac{1}{a_{ii}} \left( b_i - \sum_{j \neq i} a_{ij} x_j^{(k)} \right), \quad i = 1, 2, \dots, n
     $$

3. **Método de Gauss-Seidel:**
   - Incorporación inmediata de las componentes recién calculadas en la iteración en curso.
   - Formulación matricial:
     $$
     \mathbf{x}^{(k+1)} = (D - L)^{-1} U \mathbf{x}^{(k)} + (D - L)^{-1} \mathbf{b}
     $$
   - Formulación por componentes:
     $$
     x_i^{(k+1)} = \dfrac{1}{a_{ii}} \left( b_i - \sum_{j < i} a_{ij} x_j^{(k+1)} - \sum_{j > i} a_{ij} x_j^{(k)} \right)
     $$

4. **Análisis de Convergencia:**
   - **Dominancia Diagonal por Filas:** Condición suficiente de convergencia:
     $$
     |a_{ii}| > \sum_{j \neq i} |a_{ij}|, \quad \forall i = 1, 2, \dots, n
     $$
   - **Radio Espectral \(\rho(T)\):** Para una matriz de iteración general \(T\), el método converge para cualquier vector inicial \(\mathbf{x}^{(0)}\) si y solo si:
     $$
     \rho(T) = \max_{1 \le i \le n} |\lambda_i(T)| < 1
     $$

5. **Modelado Físico y Discretización:**
   - Redes eléctricas, estructuras y balances de masa/energía.

6. **Implementación en MATLAB:**
   - Funciones vectorizadas para Jacobi, Gauss-Seidel y evaluación de normas de error.
