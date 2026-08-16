# Tema 5: Diferenciación e Integración Numérica

> [!NOTE]
> **Curso:** CC2104 - Métodos Numéricos  
> **Estado:** Apuntes estructurales / Pendiente de desarrollo detallado  
> **Fuentes de la Bóveda:**  
> - [[SILABO_CC2104_2026-2.md|Sílabo CC2104]] (Sección 6.5)
> - [[Análisis numérico -- Richard L_ Burden; Annette M_ Burden; Douglas J_ Faires -- 10, 2017 -- Cengage Learning Editores -- isbn13 9786075264110 -- 8b84557e0b5a5c8effd22ce47bc2737f -- Anna’s Archive.md|Burden & Faires (Capítulo 4)]]
> - [[Métodos Numéricos para Ingenieros -- Steven C_ Chapra; Raymond P_ Canale -- 7ª ed, México, D_F, 2015 -- McGraw-Hill Interamericana; McGraw-Hill -- isbn13 9781456246891 -- e023549a9fdd90a089e96f227b32a114 -- Anna’s Archive.md|Chapra & Canale (Capítulos 21 y 22)]]

---

## Contenido del Tema

1. **Diferenciación Numérica por Diferencias Finitas:**
   - Aproximaciones basadas en el tamaño de paso \(h = x_{i+1} - x_i\):
     $$
     \begin{aligned}
     \text{Hacia adelante (Forward):} \quad & f'(x_i) = \dfrac{f(x_{i+1}) - f(x_i)}{h} + \mathcal{O}(h) \\[8pt]
     \text{Hacia atrás (Backward):} \quad & f'(x_i) = \dfrac{f(x_i) - f(x_{i-1})}{h} + \mathcal{O}(h) \\[8pt]
     \text{Centrada (Central):} \quad & f'(x_i) = \dfrac{f(x_{i+1}) - f(x_{i-1})}{2h} + \mathcal{O}(h^2)
     \end{aligned}
     $$

2. **Integración Numérica (Reglas Compuestas de Newton-Cotes):**
   - **Regla Compuesta del Trapecio:**
     $$
     \int_{a}^{b} f(x) \, dx = \dfrac{h}{2} \left[ f(x_0) + 2 \sum_{i=1}^{n-1} f(x_i) + f(x_n) \right] - \underbrace{\dfrac{(b - a) h^2}{12} f''(\xi)}_{\text{Término de Error}}
     $$
   - **Regla Compuesta de Simpson 1/3 (\(n\) par):**
     $$
     \int_{a}^{b} f(x) \, dx = \dfrac{h}{3} \left[ f(x_0) + 4 \sum_{\substack{i=1 \\ i \text{ impar}}}^{n-1} f(x_i) + 2 \sum_{\substack{j=2 \\ j \text{ par}}}^{n-2} f(x_j) + f(x_n) \right] - \underbrace{\dfrac{(b - a) h^4}{180} f^{(4)}(\xi)}_{\text{Término de Error}}
     $$

3. **Cuadratura Gaussiana:**
   - Transformación del intervalo \([a, b] \to [-1, 1]\) mediante \(x = \dfrac{b-a}{2} t + \dfrac{a+b}{2}\).
   - Evaluación exacta para polinomios de grado hasta \(2n - 1\) usando \(n\) puntos:
     $$
     \int_{-1}^{1} g(t) \, dt \approx \sum_{i=1}^{n} w_i \, g(t_i)
     $$

4. **Extrapolación de Romberg:**
   - Aceleración de convergencia combinando estimaciones del trapecio \(R_{k, 1}\):
     $$
     R_{k, j} = R_{k, j-1} + \dfrac{R_{k, j-1} - R_{k-1, j-1}}{4^{j-1} - 1}
     $$

5. **Implementación en MATLAB:**
   - Uso de `trapz`, `integral` y algoritmos propios.
