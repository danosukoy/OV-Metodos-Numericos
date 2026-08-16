# Tema 6: Ecuaciones Diferenciales Ordinarias (EDOs)

> [!NOTE]
> **Curso:** CC2104 - Métodos Numéricos  
> **Estado:** Apuntes estructurales / Pendiente de desarrollo detallado  
> **Fuentes de la Bóveda:**  
> - [[SILABO_CC2104_2026-2.md|Sílabo CC2104]] (Sección 6.6)
> - [[Análisis numérico -- Richard L_ Burden; Annette M_ Burden; Douglas J_ Faires -- 10, 2017 -- Cengage Learning Editores -- isbn13 9786075264110 -- 8b84557e0b5a5c8effd22ce47bc2737f -- Anna’s Archive.md|Burden & Faires (Capítulos 5 y 11)]]
> - [[Métodos Numéricos para Ingenieros -- Steven C_ Chapra; Raymond P_ Canale -- 7ª ed, México, D_F, 2015 -- McGraw-Hill Interamericana; McGraw-Hill -- isbn13 9781456246891 -- e023549a9fdd90a089e96f227b32a114 -- Anna’s Archive.md|Chapra & Canale (Capítulos 25, 26 y 27)]]

---

## Contenido del Temaggg

1. **Problemas de Valor Inicial (PVI):**
   - **Método de Euler:**
     $$
     y_{i+1} = y_i + h \, f(t_i, y_i)
     $$
   - **Método de Runge-Kutta de 4º Orden (RK4):**
     $$
     \begin{aligned}
     k_1 &= f(t_i, y_i) \\[6pt]
     k_2 &= f\left(t_i + \dfrac{h}{2}, y_i + \dfrac{h}{2} k_1\right) \\[6pt]
     k_3 &= f\left(t_i + \dfrac{h}{2}, y_i + \dfrac{h}{2} k_2\right) \\[6pt]
     k_4 &= f(t_i + h, y_i + h k_3) \\[8pt]
     y_{i+1} &= y_i + \dfrac{h}{6} \left( k_1 + 2 k_2 + 2 k_3 + k_4 \right)
     \end{aligned}
     $$

2. **Sistemas de EDOs y EDOs de Orden Superior:**
   - Transformación de una EDO de segundo orden \(y'' = g(t, y, y')\) introduciendo variables de estado:
     $$
     \begin{cases}
     u_1 = y \\[4pt]
     u_2 = y'
     \end{cases}
     \implies
     \begin{cases}
     u_1' = u_2 \\[4pt]
     u_2' = g(t, u_1, u_2)
     \end{cases}
     $$

3. **Problemas de Valor en la Frontera (PVF):**
   - **Método de Disparo (*Shooting Method*):** Convierte el PVF en una secuencia de PVIs buscando la condición inicial desconocida mediante búsqueda de raíces.
   - **Método de Diferencias Finitas:** Reemplaza las derivadas por aproximaciones discretas en la malla:
     $$
     y''(x_i) \approx \dfrac{y_{i+1} - 2y_i + y_{i-1}}{h^2}
     $$
     Generando un sistema matricial tridiagonal \(A \mathbf{y} = \mathbf{b}\).

4. **Análisis de Estabilidad e Implementación en MATLAB:**
   - Métodos explícitos vs. implícitos para ecuaciones rígidas (*stiff equations*).
   - Solvers integrados de MATLAB (`ode45`, `ode23`, `ode15s`, `bvp4c`).
