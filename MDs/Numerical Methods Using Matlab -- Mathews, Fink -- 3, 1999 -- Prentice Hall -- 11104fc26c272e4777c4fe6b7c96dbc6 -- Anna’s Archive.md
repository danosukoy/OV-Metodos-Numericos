## Numerical Methods

## Using MATLAB

Third Edition

John H. Mathews California State University; Fullerior

Kurtis D. Fink

Northwes: Missour Siate University

Høgskoten i Vestfoid Biblioteket - Borre

<!-- image -->

## Contents

Preface vii

|         | Preface vii vii                                                                |
|---------|--------------------------------------------------------------------------------|
| 1       | Preliminaries                                                                  |
| 1.1     | Review of Calculus                                                             |
|         | Binary Numbers                                                                 |
|         | Error Analysis                                                                 |
| 2       | The alution of Nonlinear Equations                                             |
| 2.1     | 41                                                                             |
| 22      | Bracketing Methods for Locating a Root                                         |
| 2.3     | Initial Approximation and Convergence Criteria 62                              |
| 2.4 2.5 | Newion-Raphson and Secant Me-hods Aitken's Process and Steffensen's and        |
| 3 3.1   | The Solution of Linear Systems AX = B Introduction to Vectors and Matrices 101 |

ir CONTENTS

CONTENTS

3.2 3.3 3.4 3.5 3.6 Properies of Vectors and Matrices Upper-triangular Linear Systems Gaussian Elimination and Pivoring 108 120 125 Triangular Factorization 141 Iterative Methods for Linear Systens 150 Iteration for Nonlinear Systems: Seidel and Newton's Methods (Optional) 167 8 8.1 9 9.1 Numerical Optimization Minimization of a Function 400 399 Solution of Differential Equations Introduction to Differential Equations 427 426

## 4 Interpolation and Polynomial 9.4 9.5

## Approximation 186

4.1 4.2 4.3 4.4 4.5 4.6 Taylor Series and Calculation of Functions Introduction to Interpolation 199 Lagrange Approximation 206 Vewior Polynomials 220 Chebyshev Polynomials (Optional) 230 Padé Approximations 243 187 9.7 98 9.9 10 Finite-difference Method 505 Solution of Partial Differential Equations 514

9.2 93 96 Eu er's Method 433 Heun's Method 443 Taylor Series Method 451 Runge-Kutta Methods 458 Predictor-Correcior Methods 474 Systems of Differentia! Equations 487 Boundary Value Problems 497

## 5 Curve Fitting 252 10.1 102 103 Hyperbolic Equations

## 6

5.1 5.2 53 54 Least-squares Lire 253 Curve Fitting 263 interpolation by Spline Functions 279 Fourier Series and Trigonometric Polynomials Numerical Differentiation 310 11 11.1 11.2 11.3 11.4 Eigenvalues and Eigenvectors Homogeneous Systems: The Eigenvalse Problem Power Method 568 555 556 Jacobi's Method 581 Eigenvalues of Symmetric Matrices 594

6.1 6.2 Approximating The Derivative 311 Vumerica: Differentiation Formulas 329

516 Parabolic Equations 526 Elliptic Equations 538

## Appendix: An Introduction to MATLAB 608

## 7 Numerical Integration 342 Some Suggested References for Reports 616

7.1 7.2 7.3 7.4 7.5 Introduction to Quadrature 343 Composite Trapezoidal and Simpson's Rule Recursive Rules and Romberg Integration Acaptive Quadrature 382 Gauss-Legendre Integration (Optional) 389 368 Bibliography and References 619 Answers to Selected Exercises 631 Index 655

## Preface

This book provides a fundamental introduction to numericai analysis suitable for ur: dergraduate students in mathematics, computer science, physical sciences, and engineering. It is assumed that the reader is familiar with calculus and has taken a strucsingle-term course or a year sequence. In short, the book contains enough material so instructors will be able to select topics appropriate to their needs.

Students of various backgrounds should find numerical methods quite interesting and useful, and this is kept in mind throughout the book. Thus. there is a wide variety of examples and problems that help to sharpen one's skill in both the theory and practice of rumerical analysis. Computer calculations are presented in the form of tables and graphs whenever possible so that the resulting numerical approximations are easier to visualize and interpret. MATLAB programs are the vehicle for presenting the underlying numerical algorithms.

Emphasis is placed on understanding why numerical methocs work and their limitations. This is challenging and involves a balance berween theory, error analysis, and readability. An error analysis for cach method is presented in a fashion that is appropriate for the method at hand, yet does nor turn off the reader. A mathematical derivation for each method is given that uses elementary results and buikls the student's understanding of calculus. Computer assignments using MATLAB give students an opportunity to practice their skills at scientific programming.

Shorter numerica! exercises can be carried out with a pocket calculator/compute:, and the longer ones can be done using MATLAB subroutines. Il is left for the instruc. tor to guide the students regarding the pedagogical use of numerical computatiors Each instructor can make assignmeris that are appropriate to the available comput

ing resources. Experimentation with the MATLAB subroutine libraries is encouraged. These materials can be used to assist students in the completion of the numercal analysis component of computer laboratory exercises.

## Acknowledgments

Reviewers who made uscful recommendations for the first edition are Walter M. Patterson, II. Lander College: Cieorge B. Miller. Central Connecticut State Univerof Alaska. Fairbanks; and Kencern P. Bube. U'niversity of California. Los Angeles. For he second edition, 4e thank Richard Bumby, Rutgers University: Roben L. Cum J.S. Army: Bruce Edwards, University of Florida; and David R. Hit. Temple Unive

We would like to express my grantude to all the people whose efforts contributed t0 he various editions of this book. I (John Mathews) thank the students at California Statue University: Fullerton. I thank my colleagues Stephen Goode. Mathew Koshy, Edward Sabotka. Harris Schultz. and Soo Tang Tan for : heir support in the first edition; add:tionally, I thank Russel: Egbert, William Ciearhat. Ronald Miller, and Cireg Pierce for their suggestiens for the second edition. I also thank James Friel. Chairman of the Mathematics Department at C'SUF, for his encouragement.

For this third edition we wish to thank Tim Sauer, George Mason University; Ger ald M. Pitstick, U'niversity of Oklahora: Victor De Brunner. University of Oklahorna George Trapa, West Virginia University; Tad Jarik, University of Alabama, Huntsville leffrey S. Scroggs, North Carolina State University; Kurt Georg, Colorado State Un: ersity: and James N. Craddock, Southern Illinois University at Carbondale uggestions for improvements and additions to the book are always welcome an can be made by corresponding directly with the authors.

Jobn H. Mathews Mathematics Department Califomia State University Fullerton, CA 92634 n.athews@fullerton.edu

Kurtis D. Fink Department of Mathematics Northwest Missouri Stare University Maryville. MO 64468 kfink@tail.nwmssouri.edu

<!-- image -->

## Preliminaries

Consider the function f(x) = cos(x). Its derivative f'(x) = - sin(x). and its antiderivative F(x) = sin(x) + C. These formulas were studied in calculus. The former is used to determine the slope m = J'(x) of the curve y = f(..) at a point (xy. f(xo)). and the latter is used to compute the area under the curve for a 5 x 5 b

The slope at the point (7 /2, 0) is m = f'(T/2) = - I and can be used to find the langent line at this point (see Figure 1. 1(a)):

Figure 1.1 (a) The tangent line to the curve i = cos(x) at the poin (т/2.0).

<!-- image -->

Figure 1.1 (h) The area under the curve y - cosit) over the interval 10. 7/2).

<!-- image -->

The area under the curve for 0 ≤ * ≤ T/2 is computed using an integral (see Figure 1.1(b)):

These are some of the results that we will need to use from calculus.

## Review of Calculus

It is assumed that the reader is tamiliar with the notation and subject matter covered in he undergraduate calculus sequence. This should have included the topics of limits continuity, differentiation, integration, sequences, and series. Throughout the book wi refer to the following results.

## Limits and Continuity

Definition 1.1. Assume that f(x) is defined on a set S of real numbers. Then f is said to have the limit L at t = xo, and we write

<!-- formula-not-decoded -->

if. given any € » 0, there exists a 8 &gt; 0 such that, whenever x e S, 0 &lt; Ix - xol &lt; 8 implies that If (x) - L| « f. When the h-increment notation * - xo + h is used, equation (1) becomes

<!-- formula-not-decoded -->

Definition 1.2. Assume that f(x) is defined on a set S of real numbers and let xo e S. Then f is said to be continuous al x = xp if

<!-- formula-not-decoded -->

The function f is said tu be continuous on S if it is continuous at each point x e 5. The notation C" (S) stands for the set of all functions S such that f and its first n derivatives are continuous on S. When S is an interval, say [a, b], then the notation C"la. b) is used. As an example, consider the function f(x) = x4:3 on the interare continuous on - | 1] whil

Definition 1.3. Suppose that (In)E, is an infinite sequence. Then the sequence i said to have the limit L. and we write

<!-- formula-not-decoded -->

if. given any € » O, there exists a positive integer N = N(e) such that a » N implies that Its - L| &lt;: €.

When a sequence has a limit, we say that it is a convergent sequence. Another commonly used notation is "xn » L asr → 0." Equation (4) is equivalent to

<!-- formula-not-decoded -->

Thus we can view the sequence (cn)"*l = (in - I.).\_, as an error sequence. The following theorem relates the concepts of continuity and convergent sequence.

Theorem 1.1. Assume that f(x) is defined on the set S and to E S. The following statements are equivalent:

<!-- formula-not-decoded -->

Theorem 1.2 (Intermediate Value Theorem), Assume that / € Cla, b] and L is any number hetween f(a) and f(b). Then there exists a number c, with c e (a, b). such that f(c) = L.

Example 1.1. The function f(x) = cos(x - 1) is continuous over f0, 1), and the constant I - 0.8 E (cos(0), cos(1)). The solution to f(x) = 0.8 over [O. 1] is c1 = 0.356499. Similarly, J (x) is continuous over [I, 2.5], and L = 0.8 € (cos(2.5), cos(I)). The solution to f(x) = 0.8 over |1, 2.5] is c2 - 1.643502. These rwo oases are shown in Figure 1.2. ·

y

Theorem 1.3 (Extreme Value Theorem for a Continuous Function). Assume that § e C[a, b]. Then there exists a lower bound M1, an upper bound M2, and two numbers x1, x2 € [a, b] such that

<!-- image -->

<!-- formula-not-decoded -->

We sometimes express this by writing

<!-- formula-not-decoded -->

## Differentiable Functions

Definition 1.4. Assume that f(x) is defined on an open interval containing ro. Then / is said to be differentiable at xo if

<!-- formula-not-decoded -->

exists. When this limit exists, it is denoted by f'(x) and is called the derivative of f at xo. An equivalent way to express this lumic is to use the h-increment notation:

<!-- formula-not-decoded -->

A function that has a derivative at each point in a sc: S is said to be differentiable on S. Note that, the number m = f'(xg) is the slope of the tar-gent lune to the graph of the function y = f(x) at the point (x0. f (*0)).

Theorem 1.4. If f(x) is differentiable at x = ro. then f(x) is continuous at t = xp.

It follows from Theorem 1.3 that, if a function f is differentiable on a closed interval la, b], then its extreme values occur at the end points of the interval or at the critical points (solutions of f'(x) = 0) in the open interval (a, b).

Example 1.2, The function /(r) = 15x3-66.5x° +59.5x + 35 is differentiable on 10, 31. The solutions to f'(x) = 45x? - 123x + 59.5 = 0 are x1 = 0.54955 and x2 = 2.40601. The maximum and minimum values of f on (O. 3] are:

min| f(0). f(3), f(x1), f(x2)) = min(35. 20.50.10438, 2.11850) = 2.11850

and max! f(0). 13)f(x)/(x)|= max(35.20.50.10438, 2.11850: =50.10438. =

Theorem 1.5 (Rolle's Theorem). Assume that f E C{a, b) and that f'(x) exists fos all i € (a, b). Il fia) = f(b) = O, then there exists a number c, wich e c (a. b), such that f'(c) = 0.

Theorem 1.6 (Mean Value Theorem). Assume that I e Cla, bl and that f'(x) exists for all x € (a, b). Then there exists a number c, with e € (a. b), such that

<!-- formula-not-decoded -->

Geometrically, the Mean Value Theorem says that there is at least one number € (a. b) such that the slope of the tangent line to the graph of y = f(x) at the pour , f(c)) equals the slope of the secant line through the points (a. f(a)) and (b. f(b)

cample 1.3. The function f(r) = sin(x) is continuous on the closed interval 10.1. 2.1 nd differentiable on the open interval (0.1. 2.1). Thus, by the Mean Value Theorem, che is a number c such that

<!-- formula-not-decoded -->

The solution to f'(c) = cos(r) = 0.381688 in the interval (0.1. 2.D) is c = 1.179174. "he graphs of fix), the secant line y = 0.381688x + 0.099833, and the tangent line : = 0.381688x + 0.474215 are shown in Figure 1.4.

Figure 1.4 The mean value theorem applied to f(x) = sin(x) over the interval ([0.1, 2.1]

<!-- image -->

Theorem 1.7 (Generalized Rolle's Theorem). Assume that f € Cla, bl and that J'(x). J"(x),..., f(")(x) exist over (a, b) and xo, x1,..., xn € |a, b]. If f(x) = 0 for j = 0, n, then there exists a number c, with c € (a, b), such that f(" (c) = 0.

## Integrals

Theorem 1.8 (First Fundamental Theorem). If f is continuous over [a, b] and F is any antiderivative of fon [a, b), then

<!-- formula-not-decoded -->

Theorem 1.9 (Second Fundamental Theorem). If f is continuous over [a, b] and * € (a, b), then

<!-- formula-not-decoded -->

Example 1.4. The function f(x) = cos(x) satisfies the hypotheses of Theorem 1.9 over the interval [0, / 2], thus by the chain rule

<!-- formula-not-decoded -->

Theorem 1.10 (Mean Value Theorem for Integrals). Assume that { e C{a, bJ. Then there exists a number c, with c € (a, b), such that

<!-- formula-not-decoded -->

The value f (c) is the average value of f over the interval [a, b].

Example 1.5. The function f(x) = sin(x) + } sin(3x) satisfies the hypotheses of Theorem 1.10 over the interval [0, 2.5]. An antiderivative of f(x) is F(x) = - cos(x) $, cos(3x). The average value of the function f(x) over the interval [0, 2.5] is:

<!-- image -->

<!-- formula-not-decoded -->

There are three solutions to the equation f(c) = 0.749496 over the interval [0, 2.5]: C1 = 0.440566, cz = 1.268010, and c3 = 1.873583. The area of the rectangle with base b - a = 2.5 and height f(cj) = 0.749496 is f(c;)(b - a) = 1.873740. The area of the rectangle has the same numerical value as the integral of f(x) taken over the interval [0, 2.5]. A comparison of the area under the curve y = f(x) and that of the rectangle can be seen in Figure 1.5.

Theorem 1.11 (Weighted Integral Mean Value Theorem). Assume that f.8 € C[a, b] and g(x) ≥ 0 for x € [a, b]. Then there exists a number c, with c € (a, b), such that

<!-- formula-not-decoded -->

Example 1.6. The functions f(x) = sin(x) and g(x) = * satisfy the hypotheses of Theorem 1.11 over the interval [0, J/2]. Thus there exists a number c such that

<!-- formula-not-decoded -->

or c = sin-' (0.883631) = 1.08356.

## Series

Definition 1.5. Lel landi=, he a sequence. Then Ens, n is an infinite series. The nth partial sum is Sn = Eka, ak. The infinite scries converges if and only if the sequence (S.)2=, converges to a limit S, that is.

<!-- formula-not-decoded -->

If a series does not converge, we say that it diverges.

<!-- formula-not-decoded -->

Therefore, the sum of the infinite series is

<!-- formula-not-decoded -->

Theorem 1.12 (Taylor's Theorem). Assume that ! € C"t' [a, b] and let xo e a. b]. Then, for every × € (a. b), there exists a number c = cíx) (the value of depends on the value of x) that lies between an and t such that

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Example 1.8. The function f(x) = sin(x) satisfies the hypotheses of Theorem 1.12. Hit Taylor polynomial Pr (r) of degrce n = 9 cxpanded about to = 0 is obtained by evaluati..

Figure 1.6 The graph of f(x) = sin(x) and the Taylor polynomial P(x) - * - x /3! + ×º/5! - x/7! + x°/9:

<!-- image -->

the following derivatives at x = D and suhstituting the numerical values into formula (17:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

A graph of both / and Po over the interval [O. 2st] is shown in Figure 1.6.

Corollary 1.1. If P, (x) is the Taylor polynomial of degree n given in Theorem 1.12. then

<!-- formula-not-decoded -->

## Evaluation of a Polynomial

Let the polynomial P(x) of degree n have the form

<!-- formula-not-decoded -->

Horner's method or synthetic division is a technique for evaluating polynomiałs. It can be thought of as nested multiplication. For example, a fifth-degree polynomial can be written in the nested multiplication form

<!-- formula-not-decoded -->

Theorem 1.13 (Horner's Method for Polynomial Evaluation). Assume that P(x) is the polynomial given in equation (20) and x = c is a number for which P(c) is to be evaluated.

Se: b,, = an and compute

<!-- formula-not-decoded -->

then bo == P(c). Moreover, if

<!-- formula-not-decoded -->

then

<!-- formula-not-decoded -->

where Qo(x) is the quotient polynomial of degreen - 1 and Ro = bo = P(c) is the remainder.

Proof. Substituting the right side of equation (22) for lo(x) and bo for Ro in equation (23) yields

<!-- formula-not-decoded -->

The numbers by are deterinined by comparing the coefficients of. * in equations (20) and (24), as shown in Table 1.1.

The value P(c) = ho is easily obtained by substituting * = c into equation (22) and using the fact that Ro = bo:

<!-- formula-not-decoded -->

The recursive formula for be given in (21) is easy to implement with a computer. A simple algorithm is

<!-- formula-not-decoded -->

Table 1.J Coefficients by for Horner's Method

|        | Comparing (20) and (24)                    | Solving for be                                   |
|--------|--------------------------------------------|--------------------------------------------------|
| pr-1 : | an =br ap-1=by-1-cbm ak=bx-cbk+1 ag=bo-cbr | Dr =an bul-1=ap-1+ cbm. bx=ax + cbx+1 bn=ao+chi_ |

Table 1,2 Homer's Table for the Synthetic Division Process

<!-- formula-not-decoded -->

When Horner's method is performed by hand, it is easier to write the coefficients of P(x) on a line and perform the calculation be = ax + cbx+1 below ax in a columa. The format for this procedure is illustrated in Table 1.2.

Example 1.9. Use synthetic division (Homer's method) to find P(3) for the polynomial

<!-- formula-not-decoded -->

<!-- image -->

Therefore, P(3) = 17

•

## Exercises for Review of Calculus

1. (a) Find L= lim, +x.(in + 1)/(2n - Then Then determine (trI= IL xn) and find
2. (b) Find L=Imn→o(2n'-6n.1)/(4n?+2n1+1). Then determine (in) = (L- xr) and find limn→x En.
2. Let (r)", be a sequence such that limn+00 *n = 2
4. (a) Find lime x sin(in).
5. (b) Find bm.-*x In(x).
3. Find the number(s) c referred to in the intermediate value theorem for each function over the indicated interval and for the given value of L..
7. (a) f(x)= -x? + 2x + 3 over |-1, 0] using L = 2
8. (b) /(x) = VxT= 5x.. 2 over [6, 8] using L = 3
4. Find the upper and lower bunds referred to in the extreme value theorem for cach function over the indicated interval.
10. (a) f(x) =x=- 3x + lover|-1, 2]
11. (b) f(x) = cos'(r) - sin(x) over [0, 27]
5. Find the numbers; c referred to in Rolle's theorem for each function over the indicated interval,
13. (a) f(x) =**- Ax= over|-2,21
14. (b) f(x) = sin(x) + sin(2x) over |0, 27]
6. Find the number(s) c referred to in the mean value theorem for each function over the indicated interval.
16. (a) j(x) = /x over (0,41
17. (b) f(x) = * = over 10. 1]
7. Apply the generalized Rolle's theorem to f(x) = x(x - 1) (x - 3) over 10, 3].
8. Apply the irst fundamental theorem of calculus to each function over the indicated interval.
20. (a) f(x) = xe over (0.2]

<!-- formula-not-decoded -->

9. Apply the second fundamental theorem of calculus to each function.
2. (a) / 12 cost) de

10. Find the numbers) e referred in in the mean valle theorem for integrals for each function, over the indicated interval.
2. (a) f(x) = 6x% ove=|-3.4
3. (b) f(x) = x cos(a) over |0. 3л/2|
11. Find the sum of each sequence or series.
5. (a)
6. (c)
7. (b) 31"
8. (d) · 412 - 1
12. Find the Taylor polynomial of degree n =. 4 lor each function expanded about i!! given value of xB.
- 1) 1(x) =**+422+3*+1,x0=0
- (2) J (x) = Nx, x0 = 1
- (0) f(x) = cos(x), x0 = 0
13. Given thatf(x)= sin(x) and P(x)=x- x3/3!+x/5!-x/7! +x/91. Show t): : p(k) (0) = f(x)(0) fork = 1,2,....9.
14. Use synthetic division (Horner's method) to find P(c).
15. (b) P(x) = 2x"+*°+19-284-1+23,0=-1
16. (a) P(x)=x +x- 13x2-x-12,c=3
15. Find the average area of all circles centered al the origin with radii between 1 and 3.
16. Assumes has aples one el ro in te read rol lan the interval (a. bl. Show tha
17. Assume that f, f'. and f" are defined on the interval [a. b); f(a) = f(6) = O; aric f(c) &gt; 0 for c € (a, b). Show that there is a number d € (a, b) such that f"(d) &lt; 1)

## 1.2 Binary Numbers

Human beings do arithmetic using the decimal (base 10) number system. Most com puters do arithmetic using the binary (base 2) number system. It may seem otherwise since communication with the computer (input/outpat) is in base 10 numbers. Thi: transparency does not mean that the computer uses base 10. In fact, it converts inpat.

<!-- formula-not-decoded -->

Here the intent was to add the number to repeatedly 100, 000 times. The mathematica answer is exactly 10. 000. One goal is to understand the reason for the computer's ap parently flawed calculation. At the end of this section, it will be shown how somethin; is iost when the computer translates the decimal fraction i into a binary number.

## Binary Numbers

Base 10 numbers are used for most mathematical purposes. For illustration, the number 1563 is expressible in expanded form as

<!-- formula-not-decoded -->

In general, let N denote a positive integer; then the digits a0. ül...., ak exist so that N has the base 10 expansion

<!-- formula-not-decoded -->

where the digits ax are chosen from (0, 1,., 8. 9}. Thus N is expressed in decimal notation as

<!-- formula-not-decoded -->

If it is understood that 10 is the base, then (2) is written as

<!-- formula-not-decoded -->

For example, we understand that 1563 = 1563ter.-

Using powers of 2, the number 1563 can be written

<!-- formula-not-decoded -->

This can be verified by performing the calculation

<!-- formula-not-decoded -->

In general. let N denote a positive integer; the digits bo, b1, .... by exist so that N has the base 2 expansion

<!-- formula-not-decoded -->

where each digit b, is cither a 0 or 1. Thus N is expressed in binary notation as

<!-- formula-not-decoded -->

Lising the notatior: (5) and the result in (3) yields

<!-- formula-not-decoded -->

It is usually the case that the binary representation for N will require more digits than the decimal representation. This is due to the fact that powers of 2 grow much more slowly than do powers of 10.

An efficient algorithm for finding the base 2 representation of the integer N can be derived from equation (4). Dividing both sides of (4) by 2 yields

<!-- formula-not-decoded -->

Hence the remainder, upon dividing N by 2, is the digit ba. Now determire hy. 11:6! is written as N/2 = Op+ bo/2, then

<!-- formula-not-decoded -->

Now divide both sides of (7) by 2 to get

<!-- formula-not-decoded -->

obey the followirg formulas:

<!-- formula-not-decoded -->

Example 1.10. Show how to oblain 1563 = 11000011011wo-

"Quations i = 1963 and construct the quotients and remainders according to the

<!-- formula-not-decoded -->

Thus the binary representation for 1563 is

<!-- formula-not-decoded -->

## Sequences and Series

When rational numbers are expressed ir decimal form, it is often the case tha: infinitely many digits are required. A familiar example is

<!-- formula-not-decoded -->

Here the symbol 3 means that the digit 3 is repealed forever to form an intinite repeating decimal. It is understood that 10 is the base in (9). Moreover, it is the mathematical intent that (9) is the shorthand notation for the infinite series

<!-- formula-not-decoded -->

If only a finite number of digits is displayed, then an approximation to 1/3 is obtained. For example, 1/3 = 0.333 = 333/1000. The error in this approximation is 1/3000. Using (10), the reader can verify that 1/3 = 0.333 - 1/3000.

It is important to understand the expansion in (10). A naive approach is to multiply both sides by 10 and then subtract.

<!-- formula-not-decoded -->

Therefore, S = 3/9 = 1/3. The theorems necessary to justify taking the difference berween two infinite series car be found in most calculus books. A review of a few of the concepts follows, and the reader may wart to refer to a standard text on calculus 10 fll un all the details.

Definition 1.6 (Geometric Series). The infinite series

<!-- formula-not-decoded -->

where c # 0 and r # 0, is called a geometric series with ratio r.

Theorem I.14 (Geometric Series). Ine geometric series has the following proper-

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Proof. The summation formula for a finite geometric series is

<!-- formula-not-decoded -->

To establish (12), observe that

<!-- formula-not-decoded -->

Taking the timit as n → oo, use (14) and (15) to get

By equation (15) of Section 1.1, the limit above establishes (12).

When rl 2 1. the sequence ir"-! ) does not converge. Hence the sequence (Sn. in (14) does noi tend to a limit. Therefore, (13) is established

Equation (12) in Theorem 1.14 represents an efficient way to convert an infinite repeating decimal into a fraction.

## Example 1.11.

<!-- formula-not-decoded -->

## Binary Fractions

Binary (base 2) fractions can be expressed as sums involving negative powers of 2. Is R is a real number that lies in the range O .. R &lt; 1, there exist digits d1, dz. ..... dn.... so that

<!-- formula-not-decoded -->

where d; € (0, 1). We usually express the quantity on the right side of (16) in the binary fraction notation

<!-- formula-not-decoded -->

There are many real numbers whose binary representation requires infinitely many digies. The fraction 7/10 can be expressed as 0.7 in base 10, yet its base 2 representation requires infinitely many digits:

<!-- formula-not-decoded -->

The binary fraction in (18) is a repeating fraction where the group of four digits 0110 is repeated forever.

An efficient algorithm for finding base 2 representations can now be developed. IT both sides of (16) are multiplied by 2, the resuit is

<!-- formula-not-decoded -->

The quantity in parentheses on the right side of (19) is a positive number and is less than 1. Therefore dy is the integer part of 2R, denoted d/ = in (2R). To continue the process, take the fractional part of (19) and write

<!-- formula-not-decoded -->

where frac(2 R) is the fractional part of the rea! number 2R. Multiplication of both sides of (20) by 2 results in

<!-- formula-not-decoded -->

Now take the integer part of (21) and obtain dz = int(2F1).

The process is continued, possibly ad infinitum (if R has an infinite nonrepcating base 2 representation), and two sequences (dx | and {Ex) are recursively generated:

<!-- formula-not-decoded -->

where d, = int(2R) and Fi = frac(2R). The binary decimal representacion of R is then given by the convergent geometric series

<!-- formula-not-decoded -->

Example 1.12. The binary decimal representation of 7/10 given in ( 18) was found using the formulas in (22). Let R = 7/10 = 0.7; then

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Geometric series can be used to find the base 10 rational number thai a binar lumber represents xample 1.13. Find the base 10 rational nunber that the binary number 0.01 wc ерк ents. In expanded form

<!-- formula-not-decoded -->

## Binary Shifting

Il a rational number that is equivalent to an infinite repeating binary expansion is to be bund. then a shift in the digits can be helpful. For example, let 5 be given by

<!-- formula-not-decoded -->

Muitiplying both sides of (23) by 2° will shift the binary point five places to the right. and 32S has the forn

<!-- formula-not-decoded -->

Similarly. multiplying both sides of (23) by 2'C will shift the binary point ten places to the right and 1024S has the form

<!-- formula-not-decoded -->

The resul of naively raking the differences berween the left- and right-hand sides of (24) and (25) is 9925 = 11000to Or 9925 = 24, since 11000wo = 24. Therefore. $ - 8/33.

## Scientific Notation

· sandard way to present a real number, called scientific notation, is obtained t hulung tie decimal point and supplying an appropriate power of 10. For example

<!-- formula-not-decoded -->

In chemistry, an important constant is Avogadro's number, which is 6.02252 × 1023, I1 is the number of atoms in the gram atomic weight of an element. In computer science. IK -. 1.024 × 103.

Table 1.3 Decimal Equivalents for a Set of Binary Numbers with 4 Bit Mantissa and Exponent of n = - 3, -2,...,3, 4

|                                                                                    | Exponent:                                                                | Exponent:                                                        | Exponent:                                                | Exponent:                          | Exponent:                                                | Exponent:                   | Exponent:       | Exponent:           |
|------------------------------------------------------------------------------------|--------------------------------------------------------------------------|------------------------------------------------------------------|----------------------------------------------------------|------------------------------------|----------------------------------------------------------|-----------------------------|-----------------|---------------------|
| Mantissa                                                                           | n = -3                                                                   | n= -2                                                            | n=-1                                                     | 1 = 0                              | • = 1                                                    |                             | 11 = 3          | n=4                 |
| 0.1000two 0.1001 ewo 0. 1010hwo 0.1011 wo 0.1100two 0.1101 wo 0.1110ewo 0.1111 two | 0.0625 0.0703125 0.078125 0.0859375 0.09375 0.1015625 0.109375 0.1171875 | 0.125 0.140625 0.15625 0.171875 0.1875 0.203125 0.21875 0.234375 | 0.25 0.28125 0.3125 0.34375 0.375 0.40625 0.4375 0.46875 | 0.5 0.5625 0.625 0.75 0.8125 0.875 | 1.125 1.25 0.6875 1.375 1.5 1.625 1.75 0.9375&#124;1.875 | 2.25 2.5 2.75 3.25 3.5 3.75 | 5 5.5 6.5 7 7.5 | 8 10 11 12 13 14 15 |

## Machine Numbers

Computers use a normalized floating-point binary representation for real numbers. This means that the mathematical quantity x is not actually stored in the computer. Instead, the computer stores a binary approximation to x:

<!-- formula-not-decoded -->

The number q is the mantissa and it is a finite binary expression satisfying the inequality 1/2 ≤ q &lt; 1. The integer n is called the exponent.

In a computer, only a small subset of the real number system is used. Typically, this subset contains only a portion of the binary numbers suggested by (26). The number of binary digits is restricted in both the numbers q and n. For example, consider the set of all positive real numbers of the form

<!-- formula-not-decoded -->

where d1 = 1 and d2, d3, and d4 are either 0 or 1, and n € {-3, —2, - I, 0, 1, 2, 3, 4). There are eight choices for the mantissa and eight choices for the exponent in (27), and this produces a set of 64 numbers:

<!-- formula-not-decoded -->

The decimal forms of these 64 numbers are given in Table 1.3. It is important to learn that when the mantissa and exponent in (27) are restricted the computer has a limited number of values it chooses from to store as an approximation to the real number x.

What would happen if a computer had only a 4-bit mantissa and was restricted to perform the computation († + }) + 4? Assume that the computer rounds all real numbers to the closest binary number in Table I.3. At each step the reader can look at the table to see that the best approximation is being used.

<!-- formula-not-decoded -->

The computer must decide how to store the number 0.00111two × 2-2. Assume that il is rounded to 0.1010two x 2-1. The next step is

<!-- formula-not-decoded -->

The computer must decide how to store the number 0.11111rwo × 2-!. Since rounding is assumed to take place, it stores 0.10000wa × 2°. Therefore, the computer's solution to the addition problem is

<!-- formula-not-decoded -->

The error in the computer's calculation is

<!-- formula-not-decoded -->

Expressed as a percentage of 7/15, this amounts to 7.14%.

## Computer Accuracy

To store numbers accurately, computers must have floating point binary numbers places. If a 32-bit mantissa is used, numbers with nine decimal places can be stored. Now, again, consider the difficulty encountered in (1) at the beginning of the section, when a computer added 1/10 repeatedly.

Suppose that the mantissa q in (26) contains 32 binary bits. The condition 1/2 ≤ q implies that the first digit is di = 1. Hence q has the form

<!-- formula-not-decoded -->

When fractions are represented in binary form, it is often the case that infinitely many digits are required. An example is

<!-- formula-not-decoded -->

When the 32-bit mantissa is used, truncation occurs and the computer uses the internal approximation

<!-- formula-not-decoded -->

The error in the approximation in (35), the difference between (34) and (35) is

<!-- formula-not-decoded -->

Because of (36), the computer must be in error when it sums the 100,000 addends of 1/10 in (1). The error must be greater than (100,000) (2.328306437 × 10-11) = 2.328306437 × 10-ú. Indeed, there is a much larger error. Occasionally, the partial sum could be rounded up or down. Also, as the sum grows, the latter addends of 1/10 are small compared to the current size of the sum, and their contribution is truncated more severely. The compounding effect of these errors actually produced the error 10,000 - 9999.99447 = 5.53 x 10-3

## Computer Floating-point Numbers

Computers have both an integer mode and a floating-point mode for representing numbers. The integer mode is used for performing calculations that are known to be integer valued and has limited usage for numerical analysis. Floating-point numbers are used for scientific and engineering applications. It must be understood that any computer implementation of equation (26) places restrictions on the number of digits used in the mantissa q, and that the range of possible exponents n must be limited.

Computers that use 32 bits to represent single-precision real numbers use 8 bits for the exponent and 24 bits for the mantissa. They can represent real numbers with magnitudes in the range

<!-- formula-not-decoded -->

110-72 128 to 2127, with six decimal digits of numerical precision (c 81 2-23 = 1,2x

Computers that use 48 bits to represent single-precision real numbers might use 8 bits for the exponent and 40 bits for the mantissa. They can represent real numbers in the range

<!-- formula-not-decoded -->

10: 2-128 10 2127, with 1l decimal digits of numerical precision (e.B, 2-39 = 1.8%

If the computer has 64-bit double-precision real numbers, it might use 11 bits for the exponent and 53 bits for the mantissa. They can represent real numbers in the range

<!-- formula-not-decoded -->

(i.e., 2-1024 to 21023) with about 16 decimal digits of numerical precision (e.g., 2-52 = 2.2 × 10-16).

## Exercises for Binary Numbers

1. Use a computer to accumulate the following sums. The intent is to have the computer do repeated subtractions. Do not use the multiplication shortcut.
2. (a) 10,000 - 2K=.000.1
3. (b) 10,000 - [8=1000.125
2. Use equations (4) and (5) to convert the following binary numbers to decimal (base 10) form.
5. (a) 10101two
6. (b) 111000Ywo
7. (c) 11111110,wn
8. (d) 100000011lewo
3. Use equations (16) and (17) to convert the following binary fractions to decimal (base 10) form.
10. (a) 0.11011 wo
11. (b) 0.10101twa
12. (c) 0.101010l:wo
13. (d) 0.110110110wn
4. Convert the following binary numbers to decimal (base 10) form.
15. (a) 1.0110101(w
16. (b) 11001001000 two
5. The numbers in Exercise 4 are approximately V2 and r. Find the error in thes approximations, that is, find
6. Follow Example 1.10 and convert the following to binary numbers.
19. (a) 23
20. (b) 87
21. (c) 378
22. (d) 2388
7. Follow Example 1.12 and convert the following to a binary fraction of the form 0.dyd2...dniwo-
24. (a) 7/16
25. (b) 13/16
26. (c) 23/32
27. (d) 75/128
8. Follow Example 1.12 and convert the following to an infinite repeating binary frac-
29. (a) 1/10
30. (b) 1/3
31. (c) 1/7
9. For the following seven-digit binary approximations, find the error in the approximation R-O.did2d3dadsd647 wo.
33. (a) 1/10=0.0001100twa
34. (b) 1/7 = 0.0010010 wo
10. Show that the binary expansion 1/7 = 0.00ltwo is equivalent to ; = § + * + sin + .... Use Theorem 1.14 to establish this expansion.
11. Show that the binary expansion 1/5 = 0.001 Itwo is equivalent 10 5 = 16 + 256 + 3 t... Use Theorem 1.14 to establish this expansion.
12. Prove that any number 2-N, where N is a positive integer, can be represented as a decimal number that has N digits, that is, 2-N = O.did2d3... dv. Hint. 1/2 = 0.5, 1/4 = 0.25,....

- (8) V2-1.0110101:wo (Use V2 = 1.41421356237309...)

- (b) 1-11.001001000|wa

- (Use 7 = 3.14159265358979...)

13. Lise Table 1.3 to determine what happens when a computer with a 4-bit mantissa performs the following calculations.

- (a) (5+3) +6
- (c) (17+$) + 4 (1) (70+3) +4
- (6) (to+3) +5

14. Show that when 2 is replaced by 3 in all the formulas in (8) the result is a method for finding the base 3 expansion of a positive integer. Express the following integers in

- (c) 421
- (d) 1784

15. Show that when 2 is replaced by 3 in (22) the result is a method for finding the base 3 expansion of a positive number R that lies in the interval O &lt; R &lt; 1. Express the following numbers in base 3.

- (a) 1/3
- (b) 1/2
- (c) 1/10
- (d) 11/27

16. Show that when 2 is replaced by 5 in all the formulas in (8) the result is a method for finding the base 5 expansion of a positive integer. Express the following integers in

- (d) 734

17. Show that when 2 is replaced by 5 in (22) the result is a method for finding the base 5 expansion of a positive number R that lies in the interval O &lt; R &lt; 1. Express the following numbers in base 5.

- (a) 1/3

## 1.3 Error Analysis

practitioner in the proper implementation and/or development of numerical algorithms.

Definition 1.7. Suppose thai p is an approximation to p. The absolute error is Ep = IP -Pl, and the relative error is Rp = Ip - PI/Ipl, provided that p # 0.

The error is simply the difference between the true value and the approximate value, whereas the relative error is a portion of the true value.

Example 1.14. Find the error and relative error in the following three cases. Let x = 3.141592 and f = 3.14: then the error is

<!-- formula-not-decoded -->

and the relative error is

- (b) 1/2
- (c) 1/10
- (d) 154/625

<!-- formula-not-decoded -->

Let y = 1,000,000 and = 999,996; then the error is

<!-- formula-not-decoded -->

and the relative error is

<!-- formula-not-decoded -->

Let z = 0.000012 and 2 = 0.000009; then the error is

<!-- formula-not-decoded -->

and the relative error is

<!-- formula-not-decoded -->

In case (la), there is not too much difference between Ex and Ry, and either could be used to determine the accuracy of f. In case (Ib), the value of y is of magnitude 10°. the ertor Ey is large, and the relative error R, is small. In this case, y would probably be considered a good approximation to y. In case (1C), z is of magnitude 10-° and the error E, is the smallest of all three cases, but the relative error R, is the largest In terms of percentage, it amounts to 25%, and thus 2 is a bad approximation to z.

Definition 1.8. The number pi is said to approximate p to d significant digits if d is the largest positive integer for which

<!-- formula-not-decoded -->

Example 1.15. Determine the number of significant digits for the approximations in Example 1.14.

- (3a) If x = 3.141592 and f = 3.14, then |x - T1/|x| = 0.000507 &lt; 10-2/2. Therefore, Î approximates x to two significant digits.
- (3b) If y = 1,000,000 and y = 999,996, then ly - Sl/lyi = 0.000004 &lt; 10~5/2 Therefore, V approximates y to five significant digits
- (3c) If z = 0.000012 and 2 = 0.000009, then |2 - 21/12) = 0.25 &lt; 10-0/2. Therefore, = approximates z to no significant digits.

<!-- image -->

## Truncation Error

The nution of truncation error usnally refers to crrors introduced when a more com plicated mathematical expression is "replaced" with a more elememary formula. This terminology originares from the technique of replacing a complicated function with a truncated Taylor serics. For exampie, the infinite Taylor series

<!-- formula-not-decoded -->

night be replaced with just the first live terms 1 + + $ + $ + H. This might be done when approximating an integral numerically.

Example 1.16. Given that (/2 * dx = 0.544987104184 = p, determine the accuracy of the approximation obrained by replacing the integrand f(x) = ef with the truncated Taylor series P81x) - 1+*+$+$+#

<!-- formula-not-decoded -->

Since 10-5/2 &gt; |p- pl/|p| = 7.03442x10-' &gt; 10-0/2, the appruximation pagrees with the true answer p= 0.544987104184 to five significant digits. The graphs of (x) - pr and y = Pa(x) and the area under the curve for 0 ≤ x ≤ 1/2 are shown in Figure 1.7

Term-by-term integration produces

## Round-Off Error

A computer's representation of real numbers is limited in the lixed precision of the mantissa. True values are sometimes not stored exactly by a computer s represcnThis is called round-off error. In the preceding section the real number 1:10 · 0.0001 1wo was truncated when it was stored in a compules. The actual numner that is stored in the computer may undergo chopping or rounding of the last digir. Therefore, since the computer hardware works with only a limited number of digits ir machine bunkers, rounding errors are introduced and propagated in successive com

## Chopping off Versus Rounding Of

Conser any real number p that is expressed in a normalized decimal form:

<!-- formula-not-decoded -->

where | ≤ dI ≤ 9 and 0 5 d; ≤ 9 forj » 1. Suppose that k is the maximum number «i decimal digits carried in the floating-point computations of a computer: then the real number pis represented by flencp(p). which is given by

<!-- formula-not-decoded -->

"her i sit: ≤ 9and0 = dj 59for 1 &lt; j 5 k. The number fichopip) is callec the chopped floating-point representation of p. In this case the kth digi; of f'chop (P) agrees with the kth digit of p. An alternative k-digit representation is the rounded frating point representation froud (p), whichis given by

<!-- formula-not-decoded -->

where | 5 d1 ≤ 9 and 0 ≤ d, ≤ 4 for 1 &lt; j a k and the last digit. ra. is obtained by rounding the number dada dll-2... 1o the nearest integer. for example, the real nunher

<!-- formula-not-decoded -->

has the followirg six digit representations:

<!-- formula-not-decoded -->

Lur common purposes the chopping and rounding would be written as 3.14285 and 3.14286. respectively. The reader should note that essentially all computers use some form of the rounded floating point representation: method.

## Loss of Significance

Consider the two numbers p = 3.1415926536 and q = 3.1415957341, which are nearly equal and both carry I decimal digits of precision. Suppose that their differ. ence is formed: p - q = -0.0000030805. Since the first six digits of p and q are the same, their difference p - q contains only five decimal digits of precision. This phenomenon is called loss of significance or subtractive cancellation. This reductior in the precision of the final computed answer can creep in when it is not suspected

Example 1.17. Compare the results of calculating f(500) and g (500) using six digits and rounding. The functions are f(x) =x (Vx+1- VT) and g(x) = Jx+I+ Ji. For the first function,

<!-- formula-not-decoded -->

For g(x),

<!-- formula-not-decoded -->

The second function, g(x), is algebraically equivalent to f(x), as shown by the computa-

<!-- formula-not-decoded -->

rounding the true answer 11.174755300747198.... to six digits. The answer 8(300) = 11.1748, involves less error and is the same as that obtained Dy

The reader is encouraged to study Exercise 12 on how to avoid loss of significance in the quadratic formula. The next example shows that a truncated Taylor series will sometimes help avoid the loss of significance error.

And rounding Compare the results of calculating / (001) and P(0.01) using six digits

<!-- formula-not-decoded -->

The function P(x) is the Taylor polynomial of degree n = 2 for f(x) expanded about x = 0.

For the first function

<!-- formula-not-decoded -->

For the second function

<!-- formula-not-decoded -->

The answer P(0.01) = 0.501671 contains less error and is the same as that obtained by rounding the true answer 0.50167084168057542 ... to six digits.

For polynomial evaluation, the rearrangement of terms into nested multiplication form will sometimes produce a better result.

Example 1.19. Let P(x) = x3 - 3x2 + 3x - I and O(x) = ((x- 3)x +3)x - 1. Ise three-digit rounding arithmetic to compute approximations to P(2.19) and Q(2.19 ompare them with the true values, P(2.19) = Q(2.19) = 1.68515

<!-- formula-not-decoded -->

The errors are 0.015159 and -0.004841, respectively. Thus the approximation ((2.19) = 1.69 has less error. Exercise 6 explores the situation near the root of this polynomial. ·

## O(h") Order of Approximation

are both converging to zero. In addition, it second sequence. In the coming chapters some special terminology and notation will he used to describe how rapidly a sequence is converging

Definition 1.9. The function f(h) is said to be big Oh of g(h), denored f(h) = 0 (g(h)), if there exist constants C and c such that

<!-- formula-not-decoded -->

Example 1.20. Consider the functions f(x) = x° + 1 and g(x) = x3. Since x? ≤ x3 and | ≤ x? for x ≥ 1, it follows that *? + 1 ≤ 2x3 for x ≥ 1. Therefore, f(x) = O(g(x)). ·

The big Oh notation provides a useful way of describing the rate of growth of a function in terms of well known elementary functions (x" *''", a*, l0g, *, etc.).

The rate of convergence of sequences can be described in a similar manner.

Definition 1.10. Let (In)n=, and (yn)n= Dad to be of order bit on of (sand enored be wo segs. is me seguences an is and such that

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Often a function f(h) is approximated by a function p(h) and the error hound is known to be MIh"|. This leads to the following definition.

Definition 1.11. Assume that f(h) is approximated by the function p(h) and that there exist a real constant M = 0 and a positive integer n so that

<!-- formula-not-decoded -->

We say that p(h) approximates / (h) with order of approximation D(h") and write

<!-- formula-not-decoded -->

When relation (9) is rewritten in the form |f (h) - p(h)i ≤ MIh"|, we see that the notation O(h") stands in place of the error bound Min"|. The following results show how to apply the definition to simple combinations of two functions.

Theorem 1.15. Assume that f(h) = p(h) + 0(h"), g(h) = 4(k) + 0(h"), and r = min(m. n). Then

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

1o zero with the same rapidity that h"' converges to zero as h approaches zero, as expressed in the relationship

<!-- formula-not-decoded -->

for sufficiently small h. Hence the notation O(h*+) stands in place of the quantiry Mir t', where M is a constant or "hehaves like a constant."

Theorem 1.16 (Taylor's Thenrem). Assume that f € C"+ la, bl. If both xo and i: ip + / lie in |a, b], then

<!-- formula-not-decoded -->

The following example illustrates the above theorems. The computations use the addition properties (i) O (hP) + O(hP) = 0(hP), (ii) O(hP) + 0(49) = 0(1), where r - min(p. 9), and the multiplicative property (iii) O(hP) 0(h9) = 0(h). wheres =p ta.

Example 1.22. Consider the Taylor polynomial expansions

<!-- formula-not-decoded -->

Detcrmine the order of approximation for their sum and product.

For the sum we have

<!-- formula-not-decoded -->

Since 0(h) + 3r = 0(h9) and O(ht) + 0(4°) = 01ht), this reduces to

end he re perim in is 016.

<!-- formula-not-decoded -->

Since 0(4)0(1) = 0(110, and

<!-- formula-not-decoded -->

the preceding equation is simplified to yield

<!-- formula-not-decoded -->

and the order of approximation is O(h4).

## Order of Convergence of a Sequence

Numerical approximations are often arrived at by computing a sequence of approximations that get closer and closer to the desired answer. The definition of big Oh for sequences was given in Definition 1.10, and the definition of order of convergence for a sequence is analogous to that given for functions in Definition 1.11.

Definition 1.12. Suppose that limn-ao Xer

<!-- formula-not-decoded -->

This is indicated by writing x, = * + O(rn), or xn → * with order of convergence O(rn).

Example 1.23. Let x, = cos(n)/n? and ix = 1/n?; then limp→ooin = 0 with a rate of convergence O(1/n?). This follows immediately from the relation

<!-- formula-not-decoded -->

## Propagation of Error

Let us investigate how error might be propagated in successive computations, Con-der the addition of two numbers p and q (the true values) with the approximate values and q, which contain errors fy and ey, respectively. Starting with p= f+€ and a = a + €. the sum is

<!-- formula-not-decoded -->

Hence, for addition, the error in the sum is the sum of the errors in the addends.

The propagation of error in multiplication is more complicated. The produc: is

<!-- formula-not-decoded -->

Hence. if pand @ are larger than 1 in absolute value, terms fe, and qfp show that there is a possibility of magnification of the original errors €p and ‹q. Insights are gained if we look al the relative error. Rearrange the terms in (17) to get

<!-- formula-not-decoded -->

Suppose that p # 0 and 4 # O; then we can divide (18) by pa to obtain the relative error in the product pa:

<!-- formula-not-decoded -->

Furthermore, suppose chat p and are good approximations for pand q: then P/p*1,919=1,and RpRq= (€p/P)(€q/9) =O (Rp and Ro are the relative errors in he pt examinions and 4). Then making these substitutions into (19) yield in

<!-- formula-not-decoded -->

This shows that the relative error in the product pa is approximately the sum of the that is desirable for any numerical process is that a small error in the initial conditions will produce snell changes in the final result. An algorithm with this feature is called stabie; otherwise. it is called unstable. Whenever possible we shall choose methods that are stable. The following definition is used to describe the propagation of error.

Definition 1.13. Suppose that e represents an initial error and e(n) represents the growth of the enor after n steps. If le (n); * ne, the growth of error is said to be linear. If lin)! EK"e. the growth of error is called exponential. If K » 1, the exponential error erows without bound as n → do. and if 0 &lt; K = 1. the exponential error

The next two examples show how an initial error can propagate in either a stable ar an unstable fashion. In the first example, three algorithms are introduced. Each Igorithm recursively generales the same sequence. Then, in the second example, sma hanges will be made to the initial conditions and the propagation of error will h analyzed.

Table 1.4 The Sequence (In) = (1/3") and the Approximations (rn). (Pr} and (qn)

|                       |          'n |          P'n |          4n |
|-----------------------|-------------|--------------|-------------|
| 1 = 1.0000000000      | 0.99996     |  1           |  1          |
| $=0.3333333333        | 0.33332     |  0.33332     |  0.33332    |
| $=0.1111111111        | 0.111107    |  0.111093    |  0.111067   |
| #=0.0370370370        | 0.0370356   |  0.0370178   |  0.0369022  |
| đ =0.0123456790       | 0.0123452   |  0.0123259   |  0.0119407  |
| 283=0.0041152263      | 0.00411506  |  0.00409531  |  0.00290025 |
| 729=0.0013717421      | 0.00137169  |  0.00135177  | -0.00227325 |
| 2T8y = 0.0004572474   | 0.000457229 |  0.000437257 | -0.0104778  |
| 6561 = 0.0001524158   | 0.00015241  |  0.000132419 | -0.0326526  |
| 19,683 = 0.0000508053 | 5.08032e-05 |  3.08063e-05 | -0.0983642  |
| 30.045=0.0000169351   | 1.69344e-05 | -3.0646e-06  | -0.295228   |

Example 1.24. Show that the following three schemes can be used with infinite-precision arithmetic to recursively generate the terms in the sequence (1/3"10=0.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Formula (21a) is obvious. In (2ib) the difference equation has the general solution p. = A (1/3") + B. This can be verified by direct substitution:

<!-- formula-not-decoded -->

Setting A = 1 and B = 0 will generate the desired sequence. In (21c) the difference

Table 1.5 The Error Sequences (Xn - In), (X, - Pn), and (In - qn)

| "   |    Xin - In |     Xn - Pr |     In - qn |
|-----|-------------|-------------|-------------|
|     | 4e-05       | 0           | 0           |
|     | 1.33333e-05 | 1.33333e-05 | 1.3333e-06  |
| 2   | 4.4444e-06  | 1.77778e-05 | 4.44444e-05 |
|     | 1.4815e-06  | 1.92593e-05 | 0.000134815 |
| 4   | 4.938e-07   | 1.97531e-05 | 0.000404938 |
|     | 1.646e-07   | 1.99177e-05 | 0.00121498  |
|     | 5.49e-08    | 1.99726e-05 | 0.00364499  |
|     | 1.83e-08    | 1.99909e-05 | 0.010935    |
| 8   | 6.1e-09     | 1.9997e-05  | 0.032805    |
|     | 2e-09       | 1.9999e-05  | 0.098415    |
| 10  | 7e-10       | 1.99997e-05 | 0.295245    |

equation has the general solution qn = A(1/3") + B3". This too is verified by substitution:

<!-- formula-not-decoded -->

Setting A = 1 and B = 0 generates the required sequence.

•

Example 1.25. Generate approximations to the sequence {*n) = (1/3") using the schemes

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

In (22a) the initial error in ro is 0.00004, and in (22b) and (22c) the initial errors in pl and qi are 0.000013. Investigate the propagation of error for each scheme

Table 1.4 gives the first ten numerical approximations for each sequence, and Table 1.5 gives the error in each formula. The error for (rn) is stable and decreases in an exponential manner. The error for (Pu) is stable. The error for (9n) is unstable and grows at an exponential rate. Although the error for (Pn) is stable, the terms pr → O as n → 0o, so that the error eventually dominates and the terms past p8 have no significant digits. Figures 1.8, 1.9, and 1.10 show the errors in (rn), (Pn), and (qn), respectively.

<!-- image -->

Figure 1.8 ; A stable decreasing error sequence (xn - rnl.

<!-- image -->

## Uncertainty in Data

Data from real-world problems contain uncertainty or error. This type of error is referred to as noise. It will affect the accuracy of any numerical computation that is based on the data. An improvement of precision is not accomplished by performing successive computations using noisy data. Hence, if you start with data with d significant digits of accuracy, then the result of a computation should be reported in d significant digits of accuracy. For example, suppose that the data p1 = 4.152 and p2 = 0.07931 both have four significant digits of accuracy. Then it is tempting to report all the digits that appear on your calculator (i.e., p1 † p2 = 4.23131). This is an oversight, because

Figure 1.10 An unstable increasing error sequence (Jp - q).

<!-- image -->

you should not report conclusions from noisy data that have more significant digits than the original data. The proper answer in this situation is pl + p2 = 4.231.

## Exercises for Error Analysis

1. Find the error Es and relative error Rx. Also determine the number of significant digits in the approximation.
2. y = 98,350, J= 98,000
3. (a)x = 2.71828182,7 = 2.7182
4. (c) z= 0.000068,2 = 0.00006
2. Complete the following computation

<!-- formula-not-decoded -->

State what type of error is present in this situation. Compare your answer with the true value p = 0.2553074606.

3. (a) Consider the data pr = 1.414 and p2 = 0.09125, which have four significant digits of accuracy. Determine the proper answer for the sum pi + pz and the product pi p2.
2. (b) Consider the data pr = 31.415 and p2 = 0.027182, which have five significant digits of accuracy. Determine the proper answer for the sum pi + p2 and the product pipz.
4. Complete the following computation and state what type of error is present in this situation.
4. (b)

<!-- formula-not-decoded -->

5. Sometimes the loss of significance error can be avoided by rearranging terms in the function using a known identity from trigonometry or algebra. Find an equivalent formula for the following functions that avoids a loss of significance.
2. (b) x2 + 1 - x for large x
3. (a) In(x + 1) - In(x) for large x
4. (c) cos (x) - sin (x) for x = 1/4

<!-- formula-not-decoded -->

6. Polynomial Evaluation. Let P(x) = x3 - 3x' + 3x - 1, O(x) = ((x-3)x+3)x - 1, and R(x) = (x - 1)3
2. Use four-digit rounding arithmetic and compute P(2.72), Q(2.72), and R(2.72). In the computation of P(x), assume that (2.72)3 = 20.12 and (2.72)' = 7.398.

- (b) Use four-digit rounding arithmetic and compute P(0.975), Q(0.975), and 8(0.975). In the computation of P(x), assume that (0.975)3 = 0.9268 and (0.975)2 = 0.9506.
7. Use three-digit rounding arithmetic to compute the following sums (sum in the given order):

<!-- formula-not-decoded -->

8. Discuss the propagation of error for the following:
2. (a) The sum of three numbers:

<!-- formula-not-decoded -->

- (b) The quotient of two numbers: L = PtER.

- (c) The product of three numbers:

<!-- formula-not-decoded -->

9. Given the Taylor polynomial expansions

and

<!-- formula-not-decoded -->

Determine the order of approximation for their sum and product. 10. Given the Taylor polynomial expansions

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Determine the order of approximation for their sum and product. 11. Given the Taylor polynomial expansions

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Determine the order of approximation for their sum and product.

- . Improving the Quadratic Formula. Assume that a # 0 and b'…4ac &gt; 0 and consid e equation ax-+bx +c = 0. The roots can be combuted with the quadratic formul

<!-- formula-not-decoded -->

Show that these roos can be calculaced with the equivalent formula

<!-- formula-not-decoded -->

Hint. Rationalize the numerators in (i). Remark. In the cases when |b| = Vb2 - 4ac,

13. Use the appropriate formula for x, and tz mentioned in Exercise 12 to find the roots of the following quadratic equations.

- (a) x'- 1,000.001x+1=0

- (b) x'- 10,000.0001x+1=0

- (c) x2-100,000.00001x+1=0

- (d) *2 - 1.000,000.000001x+1=0

## Algorithms and Programs

- PO = 1, p1 = 0.497, and pn = 3 Pn-1-Pn-2, forn = 2,3,...
- 90=1.91=0.497, and 9n= 59n-1- 9n-2, forn = 2,4,..

<!-- image -->

## The Solution of Nonlinear Equations f(x) = 0

Consider the physical problem that involves a spherical ball of radius r that is submerged to a depth d in water (see Figure 2.1). Assume that the ball is constructed from a variety of longleaf pine that has a density of p = 0.638 and that its radius measures = The mas Me of wat elbal ed When piece is hered a in pild is

and the mass of the ball is Mo = 4rr3p/3. Applying Archimedes' law Mw = Mb. produces the following equation that must be solved:

<!-- formula-not-decoded -->

Figure 2.2 The cubic y = 2552 - 30d2 + d3.

<!-- image -->

<!-- image -->

In our case (with r = 10 and p = 0.638) this equation becomes

<!-- formula-not-decoded -->

The graph of the cubic polynomial y = 2552 - 30d? + d3 is shown in Figure 2.: from it one can see that the solution lies near the value d = 12.

The goal of this chapter is to develop a variety of methods for finding nume approximations for the roots of an equation. For example, the bisection method ‹ be applied to obtain the three roots di = -8.17607212, dz = 11.86150151 d3 = 26.31457061. The first root dy is not a feasible solution for this problem, ber d cannot be negative. The third root d3 is larger than the diameter of the sphere : is not the desired solution. The root d2 = 11.86150151 lies in the interval 10, 20 is the proper solution. Its magnitude is reasonable because a little more than one

## 2.1 Iteration for Solving * = g(x)

4 fundamental principle in computer science is iteration. As the name sugg process is repeated until an answer is achieved. Iterative techniques are used roots of equations, solutions of linear and nonlinear systems of equations, and soll of differential equations. In this section we study the process of iteration using rer

A rule or function g(x) for computing successive terms is needed, together ' starting value po. Then a sequence of values (pil is obtained using the iterativ

Px+1 = g(Pk). The sequence has the pattern

<!-- formula-not-decoded -->

What can we learn from an unending sequence of numbers? If the numbers lend 1o a limit, we feel that something has been achieved. But what if the numbers diverge or are periodic? The next example addresses this situation.

Example 2.1. The icerative rule po = 1 and px+1 = 1 001 px fork = 0, I.... produces a divergent sequence. The first 100 terms look as follows:

<!-- formula-not-decoded -->

The proces can be one ted indentely a pi is a sily she sha in the literenia! equaton y' = 0.001y. The solution is known to be y(x) = e0.00ix. Indeed, if we compare she 100th term in the sequence with y (100), we see that p100 = 1.105|16 = 1.105171 = €0.1 = y(100).

In this section we are concerned with the types of functions g(x) that produce convergent sequences ( p*).

## Finding Fixed Points

Definition 2.1 (Fixed Pointi. A fixed point of a function g(x) is a real number P such that P = g(P).

Geometrically, the fixed points of a functior, y = g(x) are the points of intersection ofj= g(x) and j= x.

Definition 2.2 (Fixed-point Iteration). The iteration Pn+l = g(p,) for n = 0, I... is cailed fixed-point iteration.

Theorem 2.1. Assume that &amp; is a continuous function and that (prInt, is a sequence generated by fixed-point iteration. If limn →x Pr = P. then P is a tixed point of grr).

Proof. I! limax Pr = P, then limn-x Pat) = P. It follows from this result, the continuit! of g, and the relation pat 1 = 8 (Pn) that

<!-- formula-not-decoded -->

Therefore, P is a fixed point of g(x).

Example 22, Consider the convergent iteration

<!-- formula-not-decoded -->

The first 10 terms are obtained by the calculations

<!-- formula-not-decoded -->

The sequence is converging, and further calculations revea: that

<!-- formula-not-decoded -->

Thus we have found an approximation for the fixed point of the function y=e-%.

•

The following Iwo theorems establish conditions for the existence of a fixed poin nd the convergence of the fixed-point iteration process to a fixed poin

Theorem 2.2. Assume that g € Cla, b].

- (3) If the range of che mapping y = g(x) satisfies y € la. A! for all r e la. b). der g has a fixed point in la, bi.
- (4) Furthérmore, suppose that g' (x) is defined over (a, b) and that a positive constant A &lt; 1 exists with |g' (x)| ≤ K &lt; 1 for all x e (a, b), then g has a urique fixed print P in ia. b].

Proof of (3). It g(a) = aor g(b) = b, the assertion is true. Otherwise, the values of g(a) and g(b) must satisfy g(a) € (a, b] and g(b) € la, b). The function f(x) = x - g(x) has the property that

<!-- formula-not-decoded -->

Now apply Theorem 1.2, the Intermediate Value Theorem, to f(x), with the constant L = 0, and conclude that there exists a number P with P € (a, b) so that f(P) = 0. Therefore, P = g(P) and P is the desired fixed point of g(x).

Proof of (4). Now we must show that this solution is unique. By way of contradiction, let us make the additional assumption that there exist two fixed points Pr and P2. Now apply Theorem 1.6, the Mean Value Theorem, and conclude that there exists a number d € (a, b) so that

<!-- formula-not-decoded -->

Next, use the facts that g(PI) = Pr and g(P2) = P2 to simplify the right side of equation (5) and obtain

<!-- formula-not-decoded -->

But this contradicts the hypothesis in (4) that |g'(x)| &lt; 1 over (a, b), so it is not possible for two fixed points to exist. Therefore, 8(x) has a unique fixed point P in [a, b] under the conditions given in (4). ·

Example 2.3. Apply Theorem 2.2 to rigorously show that g(x) = cos(x) has a unique fixed point in [0, 1].

Clearly, g € C[O, I]. Secondly, g(x) = cos(x) is a decreasing function on [O, 1], thus its range on [0, 1] is [cos(1), I] S [0, 1]. Thus condition (3) of Theorem 2.2 is satisfied and g has a fixed point in [O, 1]. Finally, if x € (0, I), then |8'(x)| = | - sin(x)| = sin(x) ≤ sin(1) &lt; 0.8415 &lt; 1. Thus K = sin(I) &lt; 1, condition (4) of Theorem 2.2 is satisfied, and g has a unique fixed point in [O, 1].

We can now state a theorem that can be used to determine whether the fixed-point iteration process given in (1) will produce a convergent or divergent sequence.

Theorem 2.3 (Fixed-point Theorem). Assume that (i) g, g' € C[a, b), (ii) K is a positive constant, (iii) po € (a, b), and (iv) g(x) € [a, b] for all * € [a, b).

- (6) If |g'(x)| ≤ K &lt; 1 for all x e la, b], then the iteration pr = g(Pn-l) will converge to the unique fixed point P e [a, b]. In this case, P is said to be an attractive fixed point.
- (7) If |g'(x)| &gt; 1 for all x e [a, b], then the iteration pn = g(pn-l) will not converge to P. In this case, P is said to be a repelling fixed point and the iteration exhibits local divergence.

<!-- formula-not-decoded -->

and re 23 The relaionship among P. po. Ps. IP - pol. and IP - pil.

Remark 1. It is assumed that po # P in statement (7).

apply Theorem 1.6, the Mean Value Theorem. There exists a value co E (a, b) so that

Remark 2. Because g is continuous on an interval containing P, it is permissible to use the simpler criterion |g' (P)! ≤ K &lt; 1 and |g'(P)| &gt; 1 in (6) and (7), respectively. Proof. We first show that the points (P)k=o all lie in (a, b). Starting with po, we

<!-- formula-not-decoded -->

Therefore, pl is no further from P than po was, and it follows that pi € (a, b) (see Figure 2.3). In general, suppose that Pn-1 € (a, b); then

<!-- formula-not-decoded -->

Therefore, Pr € (a, b) and hence, by induction, all the points (Pn)"=, lie in (a. b). To complete the proof of (6), we will show that

<!-- formula-not-decoded -->

First, a proof by induction will establish the inequality

<!-- formula-not-decoded -->

The case n = 1 follows from the details in relation (8). Using the induction hypothesis IP - Pa-y| &lt; Kr-l P - pol and the ideas in (9), we obtain

<!-- formula-not-decoded -->

Thus, by induction, inequality (11) holds for all n. Since O &lt; K &lt; 1, the term K* goes to zero as n goes to infinity. Hence

<!-- formula-not-decoded -->

The limit of | P - Pu| is squeezed between zero on the left and zero on the right, so we can conclude that lim,→∞o |P - Pul = 0. Thus lim,→∞o D, = P and. by Theorem 2.J. the iteration pn = g(pn-1) converges to the fixed point P. Therefore, statement (6) of Theorem 2.3 is proved. We leave statement (7) for the reader to investigate.

Figure 2.4 (a) Monotone convergence when 0 &lt; g' (P) &lt; 1.

<!-- image -->

Figure 2.4 (b) Oscillating convergence when - | &lt; g' (P) &lt; O.

<!-- image -->

Corollary 2.1. Assume that g satisfies the hypothesis given in (6) of Theorem 2.3. Bounds for the error involved when using pa to approximate Pare given by

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

<!-- image -->

<!-- image -->

## Graphical Interpretation of Fixed-point Iteration

Since we seek a fixed point P to g(x), it is necessary that the graph of the curve y = g(x) and the line y = x intersect at the point (P. P). Two simple types of convergent iteration, monotone and oscillating, are illustrated in Figure 2.4(a) and (b), respectively.

To visualize the process, start at po on the x-axis and move vertically to the point (Po, PI) = (Po, g(po)) on the curve y = g(x). Then move horizontally from (Po, pi. to the point (pl, P1) on the line y = x. Finally, move vertically downward to pi or the x-axis. The recursion pn+1 = g(pn) is used to construct the point (Pn, Pn+1) on the graph, then a horizontal motion locates (Pn+1, Pn+ 1) on the line y = x, and then a vertical movement ends up at Pn +1 on the x-axis. The situation is shown in Figure 2.4.

If |g' (P)| &gt; 1, then the iteration Pa+1 = 8(Pr) produces a sequence that diverges away from P. The two simple types of divergent iteration, monotone and oscillating, are illustrated in Figure 2.5(a) and (b), respectively.

- Example 2.4. Consider the iteration Pn+1 = g(pr) when the function g(x) = 1tx-x2/4 is used. The fixed points can be found by solving the equation x = g(x). The two solutions (fixed points of g) are x = - 2 and x = 2. The derivative of the function is g'(x) = 1-x/2, and there are only two cases to consider.
- Theorem 2.3 does not state what will happen when g'(P) = 1. The next example has been specially constructed so that the sequence (Pn) converges whenever po &gt; P and it diverges if we choose po &lt; P.

```
Case (i): P= -2 Start with PO= - 2.05 then get P1 = - 2.100625 P2= - 2.20378135 P3 = - 2.41794441 110. Pn= - 00. Since Ig (x)I > 3 on 1-3, - Il, by Theorem 2.3, the sequence will not converge to P= -2.
```

```
Case (ii): Start with then get P=2 PO =1.6 P! = 1.96 P2=1.9996 P3=1.99999996 2400 Pr=2. Since Ig'(x)I < I on [1, 3], by Theo rem 2.3, the sequence will converge to P= 2.
```

```
Case (i): Start with po = 25, then get P1=2.44948974 P2=2.40789513 p3 = 2.37309514 P4 = 2.34358284 This sequence is converging too slowly
```

to the value P = 2; indeed, P1000 =

```
Case (i): Start with po = 15, then get P1=1.41421356 P2 = 1.28718851 P3=1.07179943 P4=0.53590832 PS=2(-0.46409168)1/2, Sus, perm scie to opie of 2.00398714.
```

## Absolute and Relative Error Considerations

In Example 2.5, case (i), the sequence converges slowly, and after 1000 iterations the three consecutive terms are

```
P1000=2.00398714, P1001 = 2.00398317, and P1002 = 2.00397921.
```

This should not be disturbing; after all, we could compute a few thousand more terms and find a better approximation! But what about a criterion for stopping the iteration? Notice that if we use the difference between consecutive terms,

```
1P1001 - P10021 = 12.00398317-2.00397921|= 0.00000396. Yet the absolute error in the approximation p1000 is known to be IP - P1000|=12.00000000 - 2.00398714| = 0.00398714.
```

This is about 1000 times larger than |P1001 - P1002| and it shows that closeness of consecutive terms does not guarantee that accuracy has been achieved. But it is usually the only criterion available and is often used to terminate an iterative procedure.

Program 2.1 (Fixed-Point Iteration). To approximate a solution to the equation x = g(x) starting with the initial guess po and iterating Pn+1 = g(pn).

```
functlon [k,p, err, P]=fixpt (g.pO, to1, max 1) % Input - g is the iteration function input as a string 'g' - pO 1s the initial guess for the fixed point % - tol is the tolerance % - max1 is the maximum number of iterations Output - * is the number of iterations that were carried out % - pis the approximation to the fixed point % - err is the error in the approximation % - P contains the sequence (pn) P(1) = po; for k=2:max1 P(k)=feval (g,P(k-1)); erI=abs(P(k)-P(k-1)); Telerr=eTI/(abs(P(k))teps) ; p=P (k) ; if (erI<tol) | (relerr<tol), break; end end if k == max1 disp('maximum number of iterations exceeded') end P=p';
```

Remark. When using the user-defined function fixpt, it is necessary to input the M-file g.m as a string: 'g' (see MATLAB Appendix).

## Exercises for Iteration for Solving x = g(x)

1. Determine rigorously if each function has a unique fixed point on the given interval (follow Example 2.3).
2. (a) 8(x) = 1-x/4 on [0,1]
3. (b) g(x) = 2-* on [0, 1]
4. (c) g(x) = 1/x on [0.5, 5.2]
2. Investigate the nature of the fixed-point iteration when

<!-- formula-not-decoded -->

- Solve g(x) = x and show that P = 2 and P = 4 are fixed points.
- Use the starting value Po = 1.9 and compute pi, P2, and p3.
- Use the starting value po = 3.8 and compute pi. p2. and p3.
- Find the errors Ex and relative errors R. for the values px in parts (b) and (c).
- What conclusions can be drawn from Theorem 2.3?
3. Graph g(x), the line y = x, and the given fixed point P on the same coordinate ystem. Using the given starting value po, compute pi and p2. Construct figure similar to Figures 2.4 and 2.5. Based on your graph, determine geometrically if fixed point iteration converges.
- (a) 8(x)=(6+x)1/2, P= 3, and po = 7
- g(x) = 1+2/x, P = 2, and po = 4
- g(x) = x2/3, P = 3, and po = 3.5
- 8(x)=-*'+2x+2,P=2, and po = 2.5
4. Let g(x) = x? + x - 4. Can fixed-point iteration be used to find the solution(s) to the equation x = g(x)? Why?
5. Lel g(x) = x cos(x). Solve x = g(x) and find all the fixed points of g (there are in initely many). Can fixed-point iteration be used to find the solution(s) to the equation * = g(x)? Why?
- i. Suppose that g (x) and g' (x) are defined and continuous on (a, b); Po, P1, P2 € (a, b): and pı = g(po) and p2 = g(PI). Also, assume that there exists a constant K such that |g' (x)| &lt; K. Show that |p2 - pll &lt; K|pi - pol. Hint. Use the Mean Value
7. Suppose that g(x) and g' (x) are continuous on (a, b) and that |e' (x)| &gt; 1 on this interval. If the fixed point P and the initial approximations po and pi lie in the interval (a, b), then show that pr = g(po) implies that |E1| = |P- pil&gt; IP - pol=|Eol. Hence statement (7) of Theorem 2.3 is established (local divergence).
8. Let g(x) = -0.0001x? + x and po = 1, and consider fixed-point iteration.
- (a) Show that po&gt; p1&gt;...&gt; pr &gt; Dutt&gt;....
- (b) Show that Pn &gt; 0 for all n.
- (C) Since the sequence (Pn) is decreasing and bounded below, it has a limit. What is the limit?
9. Let g(x) = 0.5x + 1.5 and po = 4, and consider fixed-point iteration.
- (b) Show that |P - pnl = |P - Pn-il/2 forn = 1,2,3,...
- (a) Show that the fixed point is P = 3.
- (c) Show that |P - Prl = |P - pol/2" for n = 1,2,3,....

10. Let g(x) = x/2, and consider fixed-point iteration.

- (a) Find the quantity |Pk+1 - Pкl/|px+1l.
- (b) Discuss what will happen if only the relative error stopping criterion were usec in Program 2.1.
11. For fixed-point iteration, discuss why it is an advantage to have g'(P) = O.

## Algorithms and Programs

1. Use Program 2.1 to approximate the fixed points (if any) of each function. Answers should be accurate to 12 decimal places. Produce a graph of cach function and the line y = x that clearly shows any fixed points.
2. (b) g(x) = cos(sin(x))
3. (d) 8(x) = x*-cos(x)
4. (c) 8(x) = x? - sin(x + 0.15)

## 22 Bracketing Methods for Locating a Root

Consider a familiar topic of interest. Suppose that you save money by making regular monthly deposits P and the annual interest rate is I; then the total amount A after N deposits is

<!-- formula-not-decoded -->

The first term on the right side of equation (1) is the last payment. Then the next-to-last payment, which has earned one period of interest, contributes P (1 + J). The secondfrom-last payment has earned two periods of interest and contributes P (1 + 1), and POn Faly; che as payment, which has eated nes for 1 periods contriates toward the total. Recall that the formula for the sum of the N terms of a geometric series is

<!-- formula-not-decoded -->

We can write (1) in the form

and use the substitution r = (1 + I/12) in (2) to obtain

<!-- formula-not-decoded -->

This can be simplified to obtain the annuity-due equation,

<!-- formula-not-decoded -->

The following example uses the annuity-due equation and requires a sequence of repeated calculations to find an answer.

Example 2.6. You save $250 per month for 20 years and desire that the total value of all payments and interest is $250, 000 at the end of the 20 years. What interest rate I is needed to achieve your goal? If we hold N = 240 fixed, then A is a function of / alone; that is A = A(1). We will start with two guesses, lo = 0.12 and /1 = 0.13, and perform a sequence of calculations to narrow down the final answer. Starting with 1o = 0.12 yields

<!-- formula-not-decoded -->

Since this value is a little short of the goal, we next try /1 = 0.13:

<!-- formula-not-decoded -->

This is a little high, so we try the value in the middle 12 = 0.125:

<!-- formula-not-decoded -->

This is again high and we conclude that the desired rate lies in the interval [0.12, 0.125). The next guess is the midpoint /3 = 0.1225:

<!-- formula-not-decoded -->

This is high and the interval is now narrowed to [0.12, 0.1225]. Our last calculation uses the midpoint approximation 14 = 0.12125:

<!-- formula-not-decoded -->

Figure 2.6 The decision process for the bisection process.

<!-- image -->

Further iterations can be done to obtain as many significant digits as required. The purpose of this example was to find the value of / that produced a specified level L of the function value, that is to find a solution to A(1) = L. It is standard practice to place the

Definition 2.3 (Root of an Equation, Zero of a Function). Assume that f(x) is a continuous function. Any number r for which f (r) = 0 is called a root of the equation J (x) = 0. Also, we say r is a zero of the function f(x).

has two real zeros, ry = 0.5 and rz = - 3.

## The Bisection Method of Bolzano

In this section we develop our first bracketing method for finding a zero of a continuous function. We must start with an initial interval [a, b], where f(a) and f(b) have opposite signs. Since the graph y = f(x) of a continuous function is unbroken, it will cross the x-axis at a zero x = r that lies somewhere in the interval (see Figure 2.6). The bisection method systematically moves the end points of the interval closer and closer together until we obtain an interval of arbitrarily small width that brackets the zero. The decision step for this process of interval halving is first to choose the midpoint

c = (a + b) /2 and then to analyze the three possibilitics that might arise:

- (4) If f(a) and f(c) have opposite signs, a zero lies in (a. c].
- (5) If f(c) and f(b) have opposite signs, a zero lies in Ic, b].
- (6) If f(r) = 0, then the zero is c.

If either case (4) or (5) occurs, we have found an interval haif as wide as the original interval that contains the roo!. and we are "squeezing down on it" (see Figure 2.6). To continue the process, relabel the new smaller interval la, b] and repeat the process until the interval is as small as desired. Since the bisection process involves sequences of nested intervals and their midpoints. we will use the following notation to keep track of the details in the process:

iao, bol is the starting interval and co = 2-bu is the midpoin.

17)

!a1. bi] is the second interval, which brackets the zero r, and cy is its midpoint; he interval [a1. bil is talf as wide as (ap, bol.

After arriving at the rth interval [an. bn], which brackets r and has midpoint Cr. the interval [an+1. butil is constructed, which also brackers r and is half as wide as [an, bn].

It is left as an exercise for the reader to show that the sequence of left end points is increasing and the sequence of right end points is decreasing; that is,

<!-- formula-not-decoded -->

where = Bu-ba, and if f(ap-l) f(bn+1) &lt; 0, then

<!-- formula-not-decoded -->

Theorem 2.4 (Bisection Theorem). Assume tha: / € Cla, b] and that there exists a number i € la. b| such that f(r) = 0. If f(a) and f(b) have opposite signs, and (Crin= represents the sequence of midpoints generated by the bisection process of (8) and (9), then

<!-- formula-not-decoded -->

and therefore the sequence (in)2°0 converges to the zero x = r; that Is,

<!-- formula-not-decoded -->

Proof. Since both the zero r and the midpoint on lie in the interval [an, br], the dislance between on and r cannot be greater than half the width of this interval (see Figure 2.7). Thus

<!-- formula-not-decoded -->

Figure 27 The root r and midpoint in of Lan, bal for the bisection method.

<!-- image -->

Observe that the successive interval widths form the patter

<!-- formula-not-decoded -->

It is left as an exercise for the reader to use mathematical induction and show that

<!-- formula-not-decoded -->

Combining (12) and (13) results in

<!-- formula-not-decoded -->

Now an argument similar to the one given in Theorem 2.3 can be used to show that (14) implies that the sequence (in)nE, converges to r and the proof of the theorem is

Example 2.7. The function h(x) = * sin(x) occurs in the study of undamped forced ascillations. Find the value of x that lies in the interval [0, 2], where the furiction takes on the value i (x) = 1 (the function sın(r) is evaluated in radians).

We use the bisection method 1o find a zero of the fanction f(x) = x sin(x). 1. Startir: vith ao = 0 and by = 2, we comput

<!-- formula-not-decoded -->

so a root ol f(x) = 0 lies in the interval [0. 2). At the midpoint co = 1, we find tha f = -0.158529. Hence the function changes sign on Ico. bo] = (1. 2)

To continue, we squeeze from the left and set al = co and bi = bo. The micpoint is (1 = 1.5 and f(ci) = 0.496242. Now, f(1) = -0.158529 and f(1.5) = 0.496242 imply that the root lies in the interval [a1. Cil = [1.0, 1.5]. The next decision is to squeeze irom the right and set a2 = a1 and b2 = cy. In this manner we obtain a sequence (cx) tha onverges to r = 1.114157141. A sample calculation is given in Table 2 1

Table 2.1 Bisection Method Solution of x sin(x) - 1 = 0

|         | Left end point, at                                | Midpoint, ck                                                   | Right end point, be                                     | Function value, J(ck)                                                                   |
|---------|---------------------------------------------------|----------------------------------------------------------------|---------------------------------------------------------|-----------------------------------------------------------------------------------------|
| 0 - N 5 | 1.00 1.0000 1.06250 1.093750 1.1093750 1.10937500 | 1. 1.5 1.25 1.125 1.0625 1.09375 1.109375 1.1171875 1.11328125 | 1.50 1.250 1.1250 1.12500 1.125000 1.1250000 1.11718750 | -0.158529 0.496242 0.186231 0.015051 -0.071827 -0.028362 -0.006643 0.004208 -0.001216 : |

A virtue of the bisection method is that formula (10) provides a predetermined estimate for the accuracy of the computed solution. In Example 2.7 the width of the starting interval was bi - a1 = 2. Suppose that Table 2.1 were continued to the thirty-first iterate: then, by (10), the error bound would be: E31 5 12-01/232= 1.656613 × 10-iD. Hence czi would be an approximation 1o r with nine decimal piaces of accuracy. The number N of repeated bisections needed to guarantee that the Nth midpoint cy is an approximation to a zero and has an error less than the preassigned

<!-- formula-not-decoded -->

## The proof of this formula is left as an exercise.

Another popular algorithm is the method of false position or the regula falsi write down iwo versions of the slope m of the line L:

<!-- formula-not-decoded -->

where the points ia, f(a)) and (b. f(b)) are used, and

<!-- formula-not-decoded -->

Figure 2.8 The decision process for the false positior. metox).

<!-- image -->

where the points (c. O) and (b. f(b)) are used. Equating the slopes in (16) and (17), we have

<!-- formula-not-decoded -->

which is easily solved for c to get

<!-- formula-not-decoded -->

The three possibilities are the same as before:

- (19) If / (a) and f (c) have opposite signs, a zero lies in [a. el.
- (21) If /(r) = O, then the zero is r.
- (20) If / (c) and f(b) have opposite signs, a zero lies in ic, bi.

## Convergence of the False Position Method

The decision process implied by (19) and (20) along with (18) is used to construci a sequence of intervais (Lar, ba]) cact. of which brackets the zero. At each step the approximation of the zero r is

<!-- formula-not-decoded -->

Figure 2.9 The stationary endpoint for the false pasition metbod,

<!-- image -->

and it can be proved that the sequence (ni will converge to r. But beware; although. the interval width by: — On is gerting smaller, it is possible that it may not go to zero. If the graph oï y = f(x) is concave near (r, O), one of the end points becomes fixed and the other one marches into the solution (see Figure 2.9).

Now we rework the solution 1o x sin(x) - 1 = 0 using the method of false position and observe that it converges faster than the bisection method. Also, notice that 1bp. -an)n=o does not go to zero.

Example 2,8. Lise the false position method to find the root of x sin(x) - 1 = 0 that is localed in the interval [0. 2] (the function sin(x) is evaluated in radians).

Starting with ao = 0 and bo = 2, we have f(0) = -1.00000000 and f(2) = 0.81859485, so a root lies in the interval [O, 2). Using formula (22), we get

<!-- formula-not-decoded -->

The function changes sign on the interval [co, bo] = [1.09975017, 2), so we squeeze from the left and set a, = co and by = bo. Formula (22) produces the next approximation:

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Next f(x) changes sign on (a1, cil = [1.09975017, 1.12124074]. and the next decision is to squeeze from the right and set a? = al and ba = c!. A summary of the calculations is given in Table 2.2.

The termination criterion used in the bisection method is not useful for the false osition method and may result in an infinite loop. The closeness of consecutive ite es and the size of | f(Cn) are both used in the termination criterion for Proaram 2. In section 2.3 we discuss the reasons for this chuice.

Table 22 False Position Merhod Solution of x sin(x) - 1 = 0

|    | Left end poini, at                           | Midpoint, ck                                | Right end point, bx                         | Function value, f(ck)                         |
|----|----------------------------------------------|---------------------------------------------|---------------------------------------------|-----------------------------------------------|
|  3 | 0.00000000 1.09975017. 1.09975017 1.09975017 | 1.09975017 1.12124074 1.11416120 1.11415714 | 2.00000000 2.00000000 1.12124074 1.11416120 | - 0.02001921 0.00983461 0.00000563 0.00000000 |

| Program 2.2 (Bisection Method). To approximate a root of the equation f(x) = 0 i in the interval la, b]. Proceed with the method only if f(x) is continuous and f(a)! and f(b) have opposite signs.

```
function [carI, yc]-bisect(f,a,b, delta) %Input - I is the function input as a string 'f' - a and b are the left and right end points % - delta is the toleraace %Cutput - c is the zero % - yc=f (c) - er= is the error estimate for ya=feval (f, a); yb=feval (f,b) ; if yatyb>0, break, end max1=1tround((1og(b-a)-1og(delta))/log(2)); for k=1 :max1 i c=(atb) /2; yc=feval (f, c) ; if yc==0 a=c; b=c; elseif yb*yc>0 b=c; yb=yc; else a=c: ya=yc; end if b-a ‹ delta, break, end end c=(a+b) /2; err=abs (b-a) ; yc=feval (f,c),
```

Program 2.3 (False Position or Regula Falsi Method). To approximate a root of the equation f(x) = 0 in the interval [a, b]. Proceed with the method only if f(x) is continuous and f(a) and f (b) have opposite signs.

## function [c,err, yc]=regula(f,a,b,delta, epsilon, nax1)

```
%Input - f is the function input as a string 'f' % % - a and b are the left and right end points - delta is the tolerance for the zero % % - epsilon is the tolerance for the value of f at the zero - maxi is the maximum number of iterations %Output - c is the zero - yc=f (c) - eII is the error estimate for c ya=feval (f,a) ; yb=feval (f,b) ; if yatyb>0 disp('Note: I (a)*f (b)>0'), break, end for k=1: max1 dx=yb* (b-a)/ (yb-ya) ; c=b-dx; acac-a; yc=feval (f, c) ; if yc-=0, break; elseif yb*yc>0 b=c; yb=yc; else a=c; ya=yc; end dx=min (abs (dx), ac) ; if abs (dx)<delta, break, end if abs (yc)<epsilon, break, end end c; err=abs (b-a) /2; yc=feval (f,c) ;
```

## Exercises for Bracketing Methods

In Exercises 1 and 2, find an approximation for the interest rate / that will yield the total annuity value A if 240 monthly payments P are made. Use the two starting values for I and compute the next three approximations using the bisection method.

1. P =$275, A =$250, 000, 1o = 0.11, /1 = 0.12

2. P=$325, A =$400, 000, 1o = 0.13, /1 = 0.14

3. For each function, find an interval [a, b] so that f(a) and f(b) have opposite signs.
2. (a) f(x) =e*- 2-x
3. (b) f(x)= cos(x) +1-x
4. (c)f(x)=1n(x)-5+x
5. (d) f(x)= x2- 10x + 23

In Exercises 4 through 7 start with [ao, bo] and use the false position method to compute co, c1, c2, and c3.

<!-- formula-not-decoded -->

8. Denote the intervals that arise in the bisection method by [ao, bol, [a1, bi),.... [an, bn].
2. (a) Show that ao ≤ al ≤ ... ≤ an ≤... and that... ≤bn ≤... =bi ≤ bo.
3. (b) Show that bn- an = (bo-an)/2"
4. (c) Let the midpoint of each interval be cn = (an + br) /2. Show that

Hint. Review convergence of monotone sequences in your calculus book.

9. What will happen if the bisection method is used with the function f(x) = 1/(x-2) and
2. (a) the interval is [3, 7]?
3. (b) the interval is [1, 7]?
10. What will happen if the bisection method is used with the function f(x) = tan(x) and
5. (a) the interval is [3, 4]?
6. (b) the interval is [1, 3]?
11. Suppose that the bisection method is used to find a zero of f(x) in the interval [2, 7). How many times must this interval be bisected to guarantee that the approximation on has an accuracy of 5 × 10-9?
12. Show that formula (22) for the false position method is algebraically equivalent to

<!-- formula-not-decoded -->

13. Establish formula (15) for determining the number of iterations required in the bisection method. Hint. Use |b - al/2"+| &lt; d and take logarithms.
14. The polynomial f(x) = (x- 1)'(x-2)(x - 3) has three zeros: x = 1 of multiplicity 3 and t = 2 and x = 3, each of multiplicity 1. If ao and bo are any two real numbers such that ao &lt; 1 and bo » 3, then f (ao) f(bo) &lt; O. Thus, on the interval (ao, bo] the bisection method will converge to one of the three zeros. If ao &lt; 1 and bo &gt; 3 are selected such that Cn = "ntin is not equal to 1, or or for for any n≥ 1, then the bisection method will never converge to which zero(s)? Why?
15. If a polynomial, f(x), has an odd number of real zeros in the interval [ao, bol, and each of the zeros is of odd multiplicity, then f(ao)f(bo) &lt; 0, and the bisection method will converge to one of the zeros. If a &lt; 1 and bo &gt; 3 are selected such that cn = antin is not equal to any of the zeros of f(x) for any n ≥ 1, then the bisection method will never converge to which zero(s)? Why?

## Algorithms and Programs

1. Find an approximation (accurate to 10 decimal places) for the interest rate / that will yield a total annuity value of $500, 000 if 240 monthly payments of $300 are made.
2. Consider a spherical ball of radius r = 15 cm that is constructed from a variety of white oak that has a density of p = 0.710. How much of the ball (accurate to 8 decimal places) will be submerged when it is placed in water?
3. Modify Programs 2.2 and 2.3 to output a matrix analogous to Tables 2.1 and 2,2, respectively (i.e., the first row of the matrix would be [0 ao co bo f (co)]).
4. Use your programs from Problem 3 to approximate the three smallest positive roots of x = tan(x) (accurate to 8 decimal places).
5. A unit sphere is cut into two segments by a plane. One segment has three times the volume of the other. Determine the distance x of the plane from the center of the sphere (accurate to 10 decimal places).

## .3 Initial Approximation and Convergence Criteria

The bracketing methods depend on finding an interval [a, b] so that f (a) and f(b) have opposite signs. Once the interval has been found, no matter how large, the iterations will proceed until a root is found. Hence these methods are called globally convergent. However, if f(x) = 0 has several roots in [a, b], then a different starting interval must be used to find each root. It is not easy to locate these smaller intervals on which f(x) changes sign.

In Section 2.4 we develop the Newton-Raphson method and the secant method for solving f(x) = 0. Both of these methods require that a close approximation to the rool be given to guarantee convergence. Hence these methods are called locally convergert. They usually converge more rapidly than do global ones. Some hybrid algorithms start with a globally convergent method and switch to a locally convergent method when the iteration gets close to a root.

If the computation of roots is one part of a larger project, then a leisurely pace is suggested and the first thing to do is graph the function. We can view the graph y = f(x) and make decisions based on what it looks like (concavity, slope, oscillatory behavior, local extrema, inflection points, etc.). But more important, if the coordinates of points on the graph are available, they can be analyzed and the approximate location of roots determined. These approximations can then be used as starting values in our root-finding algorithms.

We must proceed carefully. Computer software packages use graphics software of varying sophistication. Suppose that a computer is used to graph y = f(x) on [a, b]. Typically, the interval is partitioned into N + 1 equally spaced points: a = x0 *1 &lt;... &lt; KN = b and the function values yk = f(x) computed. Then either a line segment or a "fitted curve" are plotted between consecutive points (Xk-1, Yk-1) and (k, yk) for k = 1, 2, .... N. There must be enough points so that we do not miss a root in a portion of the curve where the function is changing rapidly. If f(x) is continuous and two adjacent points (Xx-l, Yk-|) and (X}. y/) le on opposite sides of the x-axis, then the Intermediate Value Theorem implies that at least one root lies in the interval [xk-1, X*]. But if there is a root, or even several closely spaced roots, in the interval [xk-1, Xx] and the two adjacent points (Xk-1, Yk-1) and (xk, Yk) lie on the same side of the x-axis, then the computer-generated graph would not indicate a situation where the Intermediate Value Theorem is applicable. The graph produced by the computer will not be a true representation of the actual graph of the function f It is not unusual for functions to have "closely" spaced roots; that is, roots where the graph touches but does not cross the x-axis, or roots "close" to a vertical asymptote. Such characteristics of a function need to be considered when applying any numerical root-finding algorithm.

Finally, near two closely spaced roots or near a double root, the computer-generated curve between (xk-|, Уk-1) and (xx, jk) may fail to cross or touch the x-axis. If (xx)! is smaller than a preassigned value € (i.e.,f (x) = 0), then xx is a tentative approximate root. But the graph may be close to zero over a wide range of values near *½, and thus k may not be close to an actual root. Hence we add the requirement that the slope change sign near (x. k); that is, m.= 4-X-1 and mx = yx+1-* must have opposite signs. Since X* - X*-1 &gt; 0 and xk+1 - X* &gt; 0, it is not necessary to use the difference quotients, and it will suffice to check to see if the differences yk - уk-1 and yk+y - y change sign. In this case, xx is the approximate root. Unfortunately, we cannot guarantee that this starting value will produce a convergent sequence. If the graph of y = f(x) has a local minimum (or maximum) that is extremely close to zero, then it is possible that i will be reported as an approximate root when f(x) = 0, although xt may not be close to a root.

Table 2.3 Finding Approximate Locations for Roots

|      | Function values   | Function values   | Differences in y   | Differences in y   |                                      |
|------|-------------------|-------------------|--------------------|--------------------|--------------------------------------|
|      | Уk-1              |                   | У* - Уk-1          | Уk+1 - У*          | Significant changes in f(x) or f'(x) |
| -1.2 | -3.125            | -0.968            | 2320               | 1.329              |                                      |
| -0.9 | -0.968            | 0.361             |                    | 0.663              | ¿ changes sign in [xk-1. x*]         |
| -0.6 | 0.361             | 1.024             | 0.663              | 0.159              |                                      |
| -0.3 | 1.024             | 1.183             | 0.159              | -0.183             | S' changes sign near *k              |
| 0.0  | 1.183             | 1.000             | -0.183             | -0.363             |                                      |
| 0.3  | 1.000             | 0.637             | -0,363             | -0.381             |                                      |
| 0.6  | 0.637             | 0,256             | -0.381             | -0.237             |                                      |
| 0.9  | 0.256             | 0.019             | -0.237             | 0.069              | S' changes sign near x*              |
| 1.2  | 0.019             | 0,088             | 0.069              | 0.537              |                                      |

Figure 2.10. The graph of the cubic polynomial y = t

<!-- image -->

Example 2.9. Find the approximate location of the roots of x3 - x2 - x + 1 = 0 on the interval [-1.2, 1.2]. For illustration, choose N = 8 and look at Table 2.3.

The three abscissas for consideration are - 1.05, -0.3, and 0.9. Because f(x) changes sign on the interval [-1.2, -0.9], the value -1.05 is an approximate root: indeed. f(-1.05) = -0.210.

Ithough the slope changes sign near -0.3, we find that f(-0.3) = 1.183; henc - a3 is por meata rot sea ly the 2 pe changes sign near 0.9 and (0.9) = 0.019, 500.

Figure 2.11 (a) The horizontal convergence band for locating a solution to /(x) = 0.

<!-- image -->

Figure 2.11 (b) The vertical convergence band for locating a solution to f(x) = 0.

<!-- image -->

## Checking for Convergence

A graph can be used to see the approximate location of a root, but an algorithm must be used to compute a value Pn that is an acceptable computer solution. Iteration is often used to produce a sequence (P) that converges to a root p, and a termination criterion or strategy must be designed ahead of time so that the computer will stop when an accurate approximation is reached. Since the goal is to solve f(x) = O, the final value Py should have the property that |f (pn)| &lt; €.

The user can supply a tolerance value e for the size of |f (p)| and then an iterative process produces points Px. = (Pk, J (pk)) until the last point Pn lies in the horizonta band bounded by the lines y = te and y = -€, as shown in Figure 2.11(a). This criterion is useful if the user is trying to solve h(x) = L by applying a root-finding

algorithm to the function f(x) = h(x) - L.

Another termination criterion involves the abscissas, and we can try to determine 1f the sequence (Pk) is converging. If we draw the vertical lines x = pts and. =p-d on each side of * = p, we could decide to stop the iteration when the paint Pr lies between these two vertical lines, as shown in Figure 2.11(b).

The latter criterion is often desired, but it is difficult to implement because it involves the unknown solution p. We adapt this idea and terminate further calculations when the consecutive iterates pn-1 and pn are sufficiently close or if they agree within M significant digits.

Sometimes the user of an algorithm will be satisfied if pn Pr-l and other times = 0. Correct logical reasoning is required to understand the consequences. If we require that |Pr - p! &lt; 8 and If (p")| &lt; e, the point Pn will be: located in the rectangular region about the solution (P, O), as shown in Figure 2.12(a). If we stipulate that |Pn - pl &lt; 8 or If (Pr)| &lt; e, the point Pn could be located anywhere in the region formed by the union of the horizontal and vertical stripes, as shown in Figure 2.12(b). The size of the tolerances &amp; and e are crucial. If the toierances are chosen too small, iteration may continue forever. They should be chosen about 100 times larger than 10-M, where M is the number of decimal digits in the computer's floating-point numbers. The closeness of the abscissas is checked with ore of the criteria

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

The closeness of the ordinate is usually checked by If (pn)| &lt; €.

## Troublesome Functions

A computer solution to f(x) = 0 will almost always be in error due to roundeft and/or instability in the calculations. If the graph y = f(x) is steep near the roos (p, 0), then the root-finding problem is well conditioned (i.e., a solution with severa] significant digits is easy to obtain). If the graph y =: f(x) is shallow near (p, O), ther the root-finding problem is ill conditioned (i.e., the computed root may have only a feu significant digits). This occurs when f(x) has a multiple root at p. This is discussed! further in the next section.

Figure 2.12 (a) The rectangular region defined by |* - pl &lt; 8 AND /y/ &lt; €.

<!-- image -->

Figure 2.12 (b) The unbounded region defined by |* - pl &lt; 8 OR |y| &lt; €.

<!-- image -->

Program 2.4 (Approximate Location of Roots). To roughly estimate the locations of the roots of the equation f(x) = O over the interval [a, b], by using the equally spaced sample points (xx, f(x)) and the following criteria:

```
(і) (Ук--1) (Ук) < О, ог (ii) |yk| < є and (У- уk-1)(Уk+1- ук) < 0.
```

That is, either f(*k-1) and f(xx) have opposite signs or |f (x)| is small and the slope of the curve y = f(x) changes sign near (k, f (k)).

## function R * approot (X, epsilon)

```
% Input - I is the object function saved as an M-file named I.m % - X is the vector of abscissas % - epsilon is the tolerance % Dutput - R is the vector of approximate roots Y=f(X); yrange = max (Y)-min(Y) ; epsilon2 = yrange*epsilon; n=length (X) ; m=0; X (n+1)=X (n) ; Y (n+1) =Y (1) ; for k=2:n, if Y(k-1)*Y (k) <=0, m=m+1; R (m) = (X(k-1)+X(k)) /2; end s= (Y(k)-Y(k-1))*(Y(k+1)-Y(k)); if (abs(Y(k)) < epsilon2) & (s<=0), m=m+1; R (m) = X (k) ; end end
```

Example 2.10. Use approot to find approximate locations for the roots of f(x) = sinícos(x 3)) in the interval [-2, 2]. First save f as an M-file named f.m. Since the results will be used as initial approximations for a root-finding algorithm, we will construct X so that the approximations will be accurate to 4 decimal places.

```
>>X=-2: 001:2; ›>approot (X,0.00001) ans= -1.9875 -1.6765 -1.1625 1.1625 1.6765 1.9875
```

Comparing the results with the graph of f, we now have good initial approximations for one of our root-finding algorithms. ·

## Exercises for Initial Approximation

```
1. f(x) = x2-e*for-2 ≤x≤2 2. f(x) =X-COS(x) fox -2≤x ≤2 3. f(x) = sin(X) - 2 cos(x) for - 2 ≤ x =2 4. f(x) = COS(x) + (I+ x2)-'for-2 ≤x=2 5. f(x) = (x-2)2- in(x) for 0.5 ≤ x ≤ 4.5 o. f(x) = 2x - tan(x) for - 1.4 ≤ x ≤ 1.4
```

## Algorithms and Programs

In Problems 1 and 2 use a computer or graphics calculator and Program 2.4 to approximate the real roots, to 4 decimal places, of each function over the given interval. Then use Program 2.2 or Program 2.3 to approximate each root to 12 decimal places.

```
1. f(x)=1,000,000x3-111,000x2+1110x- 1 for -2 ≤ x ≤ 2 2.f(x)=5x1_38x9+ 21x8-5718-3785-522+82-3101-15=X=15.
```

3. A computer program that plots the graph of y = f(x) over the interval [a, b] using the points (x0, yo), (X1, YI),..., and (XN. YN) usually scales the vertical height of the graph, and a procedure must be written to determine the minimum and maximum values of f over the interval.
2. (a) Construct an algorithm that will find the values Ymax = maxk(Yk} and Ymin = mink {yk).
3. (b) Write a MATLAB program that will find the approximate location and value of the extreme values of f(x) on the interval [a, b].
4. Use your program from part (b) to find the approximate location and value , extreme values of the functions in Problems I and 2. Compare vour appro imations with the actual values.

## 2.4 Newton-Raphson and Secant Methods

## Slope Methods for Finding Roots

If f(x), f(x), and f"(x) are continuous near a root p. then this extra information regarding the nature of f(x) can be used lo develop algorithms that will produce sequences ( Px} that converge faster to p than either the bisection or false position method. The Newton-Raphson (or simply Newton's) method is one of the most useful and best known algorithms that reles on the continuity of J'(x) and f"(x). We shall introduce it graphically and then give a more rigorous treatment based on the Taylor polynomial.

Assume that the initial approximation po is near the root p. Then the graph of i = f(x) intersects the x-axis at the point (p, O). and the point (Po. f (Po)) lies on the curve near the point (p. O) (see Figure 2.13). Define pr to be the point of intersection of the x-axis and the line tangent to the curve at the point (po. f(po)). Then Figure 2.13 shows that pi will be closer to p than po in this case. An equation relating pi and po can he found if we write down two versions for the slope of the tangent line L:

<!-- formula-not-decoded -->

which is the slope of the line through (P1. 0) and ( po, J (po)), and

<!-- formula-not-decoded -->

which is the slope at the point (po. J (po)). Equating the values of the slope m in equations (1) and (2) and solving for pi results in

<!-- formula-not-decoded -->

Figure 2.13 The geometric construction of pr and pa fo he Newton Raphson metho

<!-- image -->

The process above can be repeated to obtain a sequence ( Px} that converges to p. We row make these ideas more precise.

Theorem 2.5 (Newton-Raphson Theorem). Assume that fe Chia. b) and there exists a number p € la, b], where f(p) = 0. If f'(p) # 0, then there exists a 8 &gt; 0 such that the sequence PrifE, defined by the itcration

<!-- formula-not-decoded -->

will converge to p for any initial approximation po € [p - 8. p + 8l. Remark. The function g(x) defined by formula

<!-- formula-not-decoded -->

is called the Newton-Raphson iteration function. Since f(p) = 0, it is easy to see that g(p) = p. Thus the Newton-Raphson iteration for finding the root of the equation f(x) = 0) is accomplished by finding a fixed point of the function g(x).

Proof. The geometric construction of pi shown in Figure 2.13 does not help in un Jerstanding why po needs to be close to p or why the continuity of f"(x) is essentia Our analysis starts with the Taylor polynomial of degree n = 1 and its remainder term:

<!-- formula-not-decoded -->

here c lies somewhere between po and x. Substituting * = p into equation (6) an sing the fact that f(p) = O produce:

<!-- formula-not-decoded -->

pares to choe sim of the fire the arms. Hence cigh negle 2) and ve emale the approximation

<!-- formula-not-decoded -->

Soiving for p in equation (8), we get p = po - f(po)/f'(po). This is used to defin the rexy approximation pi to the root

<!-- formula-not-decoded -->

When pa; is used in place of po in equation (9), the general rule (4) is established. For most applications this is all that needs to be understood. However, to fully comprehend.

what is happening, we need to consider the fixed-point iteration function and apply Theorem 2.2 in our situation. The key is in the analysis of g' (x):

<!-- formula-not-decoded -->

By hypothesis, f(P) = 0; thus g (p) = 0. Since g'(p) = 0 and g(x) is continuous, it is possible to find a &amp; &gt; O so that the hypothesis |g' (x)| &lt; 1 of Theorem 2.2 is satisfied on (p - 8, p + 8). Therefore, a sufficient condition for po to initialize a convergent sequence (p)iEo, which converges to a root of f(x) = O, is that po € (p - 8, p+ 8) and that 8 be chosen so that

<!-- formula-not-decoded -->

Corollary 2.2 (Newton's Iteration for Finding Square Roots). Assume that A = 0 is a real number and let po » 0 be an initial approximation to NÃ. Define the sequence (phle using the recursive rule

<!-- formula-not-decoded -->

Then the sequence (Pk/2-0 converges to VA; that is, lim,...o Pk= VA.

Outline of Proof. Start with the function f(x) = x? - A, and notice that the roots of the equation x? — A = 0 are IN A. Now use f(x) and the derivative f'(x) in formula (5) and write down the Newton-Raphson iteration formula

<!-- formula-not-decoded -->

This formula can be simplified to obtain

<!-- formula-not-decoded -->

When g(x) in (13) is used to define the recursive iteration in (4), the result is formula (11). It can be proved that the sequence that is generated in (11) will converge for an! starting value po &gt; O. The details are left for the exercises.

An important point of Corollary 2.2 is the fact that the iteration function g(x) involved only the arithmetic operations +, -, x, and /. If g(x) had involved the cal culation of a square root, we would be caught in the circular reasoning that being able to calculate the square root would permit you to recursively define a sequence that will converge to VÃ. For this reason, f(x) = x? - A was chosen, because it involved only the arithmetic operations.

## Example 2.11. Use Newton's square-root algorithm to find v5. Starting with po = 2 and using formula (11), we compute

<!-- formula-not-decoded -->

Further iterations produce Pr &amp; 2.236067978 for k &gt; 4, so we see that convergence accurate to nine decimal places has been achieved.

Now let us turn to a familiar problem from elementary physics and see why determining the location of a root is an important task. Suppose that a projectile is fired from the origin with an angle of elevation bo and initial velocity vo. In elementary courses, air resistance is neglected and we learn that the height y = y(t) and the distance traveled * = x (1), measured in feet, obey the rules

<!-- formula-not-decoded -->

where the horizontal and vertical components of the initial velocity are Ux = vo cos(bo) = vo sin(bo), respectively. The mathematical model expressed by the rules in (14) is easy to work with, but tends to give too high an altitude and too long a range for the projectile's path. If we make the additional assumption that the air resistance is proportional to the velocity, the equations of motion become

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

where C = m/k and k is the coefficient of air resistance and m is the mass of the projectile. A larger value of C will result in a higher maximum altitude and a longer range for the projectile. The graph of a flight path of a projectile when air resistance is

<!-- image -->

with air resistance considered.

Table 2.4 Finding the Time When the Height f(1) Is Zero

|     | Time, pk                                               | PR+1 - PR                                                 | Height, S(Px)                                              |
|-----|--------------------------------------------------------|-----------------------------------------------------------|------------------------------------------------------------|
| 1 2 | 8.00000000 8.79773101 8.74242941 8.74217467 8.74217466 | 0.79773101 -0.05530160 -0.00025475 -0.00000001 0.00000000 | 83.22097200 -6.68369700 -0.03050700 -0.00000100 0.00000000 |

Example 2.12. A projectile is fired with an angle of elevation bo = 45°, Uy = Ux = 160 ft/sec, and C = 10. Find the elapsed time until impact and find the range.

Using formulas (15) and (16), the equations of motion are y = f(1) = 4800(1 é '/10y- 320t and x = r(t) = 1600(1 - e-1/10). Since f(8) = 83.220972 and f(9) = -31.534367, we will use the initial guess po = 8. The derivative is f'(2) = 480c-1/10 320, and its value f'(po) = f'(8) = - 104.3220972 is used in formula (4) to get

<!-- formula-not-decoded -->

A summary of the calculation is given in Table 2.4.

The value pa has eight decimal places of accuracy, and the time until impact is 1 = 8.74217466 seconds. The range can now be computed using r (t), and we get

<!-- formula-not-decoded -->

## The Division-by-Zero Error

One obvious pitfall of the Newton-Raphson method is the possibility of division by zero in formula (4), which would occur if f'(Pk- 1) = 0. Program 2.5 has a procedure to check for this situation, but what use is the last calculated approximation pk-l in this case? It is quite possible that f(px-l) is sufficiently close to zero and that pa-l is an acceptable approximation to the root. We now investigate this situation and will uncover an interesting fact, that is, how fast the iteration converges.

Definition 2.4 (Order of a Root). Assume that f(x) and its derivatives f'(r), * M as a rot roden a = pland my alabour x = p. Wic say that

<!-- formula-not-decoded -->

A root of order M = 1 is often called a simple root, and if M &gt; I, it is called a multiple root. A root of order M... 2 is sometimes called a double root, and so on. The next result will illuminate these concepts.

Lemma 2.1. If the equation f(x) = 0 has a root of order M at * = p, then there exists a continuous function h(x) so that f(x) can be expressed as the product

<!-- formula-not-decoded -->

Example 2.13. The function f(x) = x° - 3x + 2 has a simple root at p = -2 and a double root at p = 1. This can be verified by considering the derivatives f'(x) = 3x? - 3 and f"(x) = 6x. At the value p = -2, we have f(-2) = 0 and f'(-2) = 9, so M = 1 in Definition 2.4; hence p = -2 is a simple root. For the value p = 1, we have f (1) = 0, f'(1) = 0, and f"(1) = 6, so M = 2 in Definition 2.4; hence p = 1 is a double root. Also, notice that f(x) has the factorization f(x) = (x + 2)(x - 1)'

## Speed of Convergence

The distinguishing property we seek is the following. If p is a simple root of f(x) = 0. Newton's method will converge rapidly, and the number of accurate decimal places (roughly) doubles with each iteration. On the other hand, if p is a multiple root, the error in each successive approximation is a fraction of the previous error. To make this precise, we define the order of convergence. This is a measure of how rapidly a sequence converges.

Definitión 2.5 (Order of Convergence). Assume that (PnIn\_, converges to p and set En = p- Pn torn ≥ 0. If two positive constants A # 0 and R &gt; O exist, and

<!-- formula-not-decoded -->

Table 2.5 Newton's Method Converges Quadratically at a Simple Root

|    | PK                                                                 | Pk+1 - PK                                                   | Ex =p- Pk                                                   |                                     |
|----|--------------------------------------------------------------------|-------------------------------------------------------------|-------------------------------------------------------------|-------------------------------------|
|  4 | -2,400000000 -2.076190476 -2.003596011 - 2.000008589 - 2.000000000 | 0.323809524 0.072594465 0.003587422 0.000008589 0.000000000 | 0.400000000 0.076190476 0.003596011 0.000008589 0.000000000 | 0.476190475 0.619469086 0.664202613 |

then the sequence is said to converge to p with order of convergence R. The number A is called the asymptotic error constant. The cases R = 1, 2 are given special consideration.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

If R is large, the sequence {p) converges rapidly to p; that is, relation (19) implies that for large values of n we have the approximation |En+I| ~ ALE,IR. For example, suppose that R = 2 and |En| = 10-2; then we would expect that |En+ 1| = A x 10-4

Some sequences converge at a rate that is not an integer, and we will see that the order of convergence of the secant method is R = (1 + V5)/2 = 1.618033989.

cample 2.14 (Quadratic Convergence at a Simple Root). Start with po = -2 and use Newton-Raphson iteration to find the root p = -2 of the polynomial f(x) - 3x + 2. The iteration formula for computing { Px} is

<!-- formula-not-decoded -->

Using formula (21) to check for quadratic convergence, we get the values in Table 2.5. =

\ detailed look at the rate of convergence in Example 2.14 will reveal that the erro in each successive iteration is proportional to the square of the error in the previous iteration. That is,

<!-- formula-not-decoded -->

where A ~ 2/3. To check this, we use

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Table 2.6 Newton's Method Converges Linearly at a Double Root

| Pi                                                                     | PX+1-PX                                                                         | Ex =p-PK                                                                        | (Ek+1l LERl                                                             |
|------------------------------------------------------------------------|---------------------------------------------------------------------------------|---------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| 1.200000000 1.103030303 1.052356420 I.026400811 .01325773 . 00664341 : | -0.096969697 -0.050673883 -0.025955609 -0.013143081 -0.006614311 -0.003318055 : | -0.200000000 -0.103030303 -0.052356420 -0.026400811 -0.013257730 -0.006643419 : | 0.515151515 0.508165253 0.496751115 0.509753688 0.501097775 0.500550093 |

Example 2.15 (Linear Convergence at a Double Root). Start with po = 1.2 and use Newton-Raphson iteration to find the double root p = 1 of the polynomial f(x) = x3 -

Using formula (20) to check for linear convergence, we get the values in Table 2.6. -

Notice that the Newton-Raphson method is converging to the double root, but at a slow rate. The values of f(p) in Example 2.15 go to zero faster than the values of f'(Pk), so the quotient f (Pk)/f' (px) in formula (4) is defined when pk # p. The sequence is converging linearly, and the error is decreasing by a factor of approximately 1/2 with each successive iteration. The following theorem summarizes the performance of Newton's method on simple and double roots.

Theorem 2.6 (Convergence Rate for Newton-Raphson Iteration). Assume that Vewton-Raphson iteration produces a sequence (P),=, that converges to the root ! f the function f(x). If p is a simple root, convergence is quadratic anc

<!-- formula-not-decoded -->

If p is a multiple root of order M, convergence is linear and

<!-- formula-not-decoded -->

## Pitfalls

The diyision-by-zero error was easy to anticipate, but there are other difficulties that are not so easy to spot. Suppose that the function is f(x) = x? - 4x + 5; then the sequence (pt of real numbers generated by formula (4) will wander back and forth from left to right and not converge. A simple analysis of the situation reveals that f(x) &gt; 0 and has no real roots.

x

Figure 2.15 (a) Newton-Raphson iteration for f(x) = xe " can produce a divergent sequence.

<!-- image -->

Sometimes the initial approximation po is too far away from the desired root and the sequence (Pk) converges to some other root. This usually happens when the stope f'(po) is small and the tangent line to the curve y = f(x) is nearly horizontal. For example, if f(x) = cos(x) and we seek the root p = 1/2 and start with po = 3, calculation reveals that pl = -4.01525255, p2 = -4.85265757,..., and (pi) will converge to a different root -3/2 ~ -4.71238898.

Suppose that f(x) is positive and monotone decreasing on the unbounded interval [a, 00) and po » a; then the sequence (Pk) might diverge to too. For example, if f(x) = xe-* and po = 2.0, then

<!-- formula-not-decoded -->

and (Pk) diverges slowly to too (see Figure 2.15(a)). This particular function has another surprising problem. The value of f(x) goes to zero rapidly as x gets large, for example, f(P1s) = 0.0000000536, and it is possible that pis could be mistaken for a root. For this reason we designed stopping criterion in Program 2.5 to involve the relative error 2|Pk+1 - Pkl/(Ipk|+10-6), and when k = 15, this value is 0.106817, so the tolerance &amp; = 10-6 will help guard against reporting a false root.

Another phenomenon, cycling, occurs when the terms in the sequence (P) tend to repeat or almost repeat. For example, if f(x) = x3-x - 3 and the initial approximation is po = 0, then the sequence is

<!-- formula-not-decoded -->

and we are stuck in a cycle where px+4 = pk for k = 0, 1, ... (see Figure 2.15(b)). But if the starting value po is sufficiently close to the root p = 1.671699881, then (pr!

Figure 2,15 (b) Newton-Raphson iteration for f(x) = *3 - x - 3 can produce a cyclic sequence.

<!-- image -->

Figure 2.15 (c) Newton-Raphson iteration for f(x) = arctan(x) can produce a divergent oscillating sequence.

<!-- image -->

converges. If po = 2, the sequence converges: P1 = 1.72727272, p2 = 1.67369173 03 = 1.671702570, and pa = 1.671699881

<!-- formula-not-decoded -->

etc. (see Figure 2.15(c)). But if the starting value is sufficiently close to the root p = 0,

Figure 2.16 The geometric construction of pa for the secant method.

<!-- image -->

a convergent sequence results. If po = 0.5, then

<!-- formula-not-decoded -->

The situations above point to the fact that we must be honest in reporting an answer. Sometimes the sequence does not converge. It is not always the case that after N iterations a solution is found. The user of a root-finding algorithm needs to be warned of the situation when a root is not found. If there is other information concerning the context of the problem, then it is less likely that an erroneous root will be found. metimes f(x) has a definite interval in which a root is meaningful. If knowled of the behavior of the function or an "accurate" raph is available, then it is easier choose po.

## The Secant Method

The Newton-Raphson algorithm requires the evaluation of two functions per iteration, f(Px-1) and f' (Pk-1). Traditionally, the calculation of derivatives of elementary func ions could involve considerable effort. But, with modern computer algebra softwar packages, this has become less of an issue. Still many functions have nonelementary forms (integrals, sums, etc.), and it is desirable to have a method that converges almost as fast as Newton's method yet involves only evaluations of f(x) and not of f'(x). The secant method will require only one evaluation of f(x) per step and at a simple root has an order of convergence R = 1.618033989. It is almost as fast as Newton's method, which has order 2.

The formula involved in the secant method is the same one that was used in the regula falsi method, except that the logical decisions regarding how to define each succeeding term are different. Two initial points (Po, f (Po)) and (p1, f(pı)) near the point (p, O) are needed, as shown in Figure 2.16. Define pz to be the abscissa

Table 2.7 Convergence of the Secant Method at a Simple Roor

| PK                                                                                                         | PK+1 - PR                                                                                       | Ex=P - Pk                                                                                        | ¡Ex+1! LEx11.618                                                        |
|------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
| - 2.600000000 -2.400000000 - 2.106598985 -2.022641412 -2.001511098 --2.000022537 -2.000000022 -2.000000000 | 0.200000000 0.293401015 0.083957573 0.021130314 0.001488561 0.000022515 0.000000022 0.000000000 | 0.600000000 0.400000000 0. 106598985 0.022641412 0.001511098 0.000022537 0.000000022 0.000000000 | 0.914152831 0.469497765 0.847290012 0.693608922 0.825841116 0.727100987 |

of the point of intersection of the line through these two points and the x-axis; then Figure 2.16 shows that pr will be closer to p than to either po or pi. The equation relating p2, Pl, and po is found by considering the slape

<!-- formula-not-decoded -->

The values of m in (25) are the slope of the secant line through the first two approximations and the slope of the line through (pl, f(pi)) and (p2, O), respectively. Set the right-hand sides equal in (25) and solve for p2 = 8(P1, po) and get

<!-- formula-not-decoded -->

The general term is given by the two-point iteration formula

<!-- formula-not-decoded -->

Example 2.16 (Secant Method at a Simple Root). Start with po = -2.6 and PY=-2.4 and use the secant method to find the root p= - 2 of the polynomial function f(x) = x3 - 3x +2.

In this case the iteration formula (27) is

<!-- formula-not-decoded -->

This can be algebraically manipulated to obtain

<!-- formula-not-decoded -->

The sequence of iterates is given in Table 2.7.

There is a relationship between the secant method and Newton's method. For a polynomial function f(x), the secant method two-point formula Pk+1 = g (Pk, Pk-1) will reduce to Newton's one-point formula pk+1 = g(pk) if px is replaced by pk-1. Indeed, if we replace pk by Pk-l in (29), then the right side becomes the same as the right side of (22) in Example 2.14.

exis on isati al ates. Let urs eic at ecar neid aie e reli draco d

<!-- formula-not-decoded -->

where the order of convergence is R = (1 + N5)/2 ~ 1.618 and the relation in (30) is valid only at simple roots.

o check his, we make use of Example 2.16 and the specific value:

<!-- formula-not-decoded -->

Combine hese and it is easy to see that

<!-- formula-not-decoded -->

## Accelerated Convergence

We could hope that there are root-finding techniques that converge faster than linearly when p is a root of order M. Our final result shows that a modification can be made to Newton's method so that convergence becomes quadratic at a multiple root.

Theorem 2.7 (Acceleration of Newton-Raphson Iteration). Suppose that the Newton-Raphson algorithm produces a sequence that converges linearly to the root * = p of order M &gt; 1. Then the Newton-Raphson iteration formula

<!-- formula-not-decoded -->

will produce a sequence (Pk)2=o that converges quadratically to p.

Table 2.8 Acceleration of Convergence at a Double Roor

| PK                                              | PK+1-PK                                            | Ex = P - PK                                        | IEx+1l TERI?            |
|-------------------------------------------------|----------------------------------------------------|----------------------------------------------------|-------------------------|
| 1.200000000 1.006060606 1.000006087 1.000000000 | -0.193939394 -0.006054519 -0.000006087 0.000000000 | -0.200000000 -0.006060606 -0.000006087 0.000000000 | 0.151515150 0.165718578 |

Table 2,9 Comparison of the Speed of Convergence

| Method                                                                                                      | Special considerations                                            | Relation between successive error terms                                                      |
|-------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| Bisection Regula falsi Secant method Newton-Raphson Secant method Newton-Raphson Accelerated Newton-Raphson | Multiple root Multiple root Simple roor Simple root Multiple root | Ex+1 ž}IEk! Ex+1 = ALEXI EK+1 =ALEK1 Ex+1 * ALERI EK+1 = ALEx11.618 Ex+1 čAlEx( Ex+1 = AlEx? |

Exaraple 2.17 (Acceleration of Convergence at a Double Root). Start with po = 1.2 end use accelerated Newton-Raphson iteration to find the double root p = 1 of f(x) = *°-3x +2.

Since M = 2, the acceleration formula (31) becomes

<!-- formula-not-decoded -->

and we obtain the values in Table 2.8.

Table 2.9 compares the speed of convergence of the various root-finding methods that we have studied so far. The value of the constant A is different for each method.

```
Program 2.5 (Newton-Raphson Iteration). To approximate a root of f(x) = 0 1 given one initial approximation po and using the iteration f (Pk-1) Pk=Px-1-. for k = 1, 2,.... f' (Pk-1)
```

```
function [po, err, k, y]=newton (f, df, po, delta, epsilon, max 1)
```

<!-- formula-not-decoded -->

```
%Input - I is the object function input as a string 'f' % - df is the derivative of f input as a string 'df' % - po is the initial approximation to a zero of f % - delta is the tolerance for po % - epsilon is the tolerance for the function values y % - maxI is the maximum number of iterations %Output - po is the Newton-Raphson approximation to the zero % - err is the error estimate for po for xiation to the zoxo % - k is the number of iterations % - y is the function value f(po) for }=1:max1 p1-po-feval(f,p0)/feval(df,p0); err=abs (p1-p0) ; reletr=2*erI/(abs(p1)+delta); po=p1; y=feval (f,p0); if (err<delta) | (relerr<delta)| (abs (y)<epail.on), break, end
```

```
function [pl, err, k,y]=secant (f, pO, pl, delta, epsilon, max 1) %Input -I is the object function input as a string 'f' - delta is the tolerance for p1 % - epsilon is the tolerance for the function values y % - maxi is the maximum number of iterations %Output - p1 is the secant method approxination to the zero I taraos to the zero % - err is the error estimate for pl % - k is the number of iterations - y is the function value I (p1) for k=1: max1
```

```
p2=p1-feval(1,p1)*(p1-pO)/(Ieval(I,p1)-feval(I,pO)) ; ery=abs(p2-p1); relerr=2*err/(abs(p2)+delta); pO=p1; p1=p2; y=feval (f,p1); if (err<delta)|(relerr<delta)|(abs(y)<epsilon), break, end end
```

## Exercises for Newton-Raphson and Secant Methods

For problems involving calculations, you can use either a calculator or computer.

1. Let f(x) = x? - x +2.
2. (b) Start with po=-1.5 and find pl. p2, and p3.
3. (a) Find the Newton-Raphson formula px = g(pk-1).
2. Let f(x) = x2-x - 3.
5. (a) Find the Newton-Raphson formula pk = 8(Px-1).
6. (b) Start with po = 1.6 and find pi, p2, and p3.
7. (c) Start with po = 0.0 and find Pl, p2, P3, and p4. What do you conjecture about this sequence?
3. Let f(x) = (x - 2)4.
9. (a) Find the Newton-Raphson formula Px = g(Pk-l).
10. (b) Start with po = 2.1 and find pl, p2, P3, and pa.
11. (c) Is the sequence converging quadratically or linearly?
4. Let f(x) = x3 - 3x - 2.
13. (a) Find the Newton-Raphson formula px = g(Pk-1).
14. (b) Start with po = 2.1 and find p1, P2, p3, and p4.
15. (c) Is the sequence converging quadratically or linearly?
5. Consider the function f(x) = cos(x).
17. (a) Find the Newton-Raphson formula px = g(px-1).
18. (b) We want to find the root p = 37/2. Can we use po = 3? Why?
19. (E) We want to find the root p = 3J/2. Can we use po = 5? Why?
6. Consider the function f(x) = arctan(x).
21. (a) Find the Newton-Raphson formula px = g(px-l).
22. (b) If po = 1.0, then find pJ, p2, p3, and p4. What is limpoo Px?
23. (c) If po = 2.0, then find pl. p2, p3, and pa. What is limp+∞o Px?

7. Consider the function f(x) = xe-*.
2. (a) Find the Newton-Raphson formula px = g(Px-]).
3. (b) If po = 0.2, then find pl, P2, p3, and pa. What is lim, →∞ Px?
4. If po = 20, then find pl, p2. p3, and pa. What is lim, →∞ Px?
5. (d) What is the value of f (P4) in part (c)?

In Exercises 8 through 10, use the secant method and formula (27) and compute the nes! two iterates p2 and p3.

8. Let f(x) = x2 - 2x - 1. Start with po = 2.6 and pi = 2.5.
9. Let f(x) = x2 - x - 3. Start with po = 1.7 and p1 = 1.67.
10. Let f(x) = x3 - x + 2. Start with po = -1.5 and pl = -1.52.
11. Cube-root algorithm. Start with f(x) = x3 - A, where A is any real number, and derive the recursive formula

<!-- formula-not-decoded -->

12. Consider f(x) = xN - A, where N is a positive integer.
2. (a) What real values are the solution to f(x) = 0 for the various choices of N and
3. (b) Derive the recursive formula

for finding the Nth root of A.

13. Can Newton-Raphson iteration be used to solve f(x) = 0 if f(x) = x? - 14x + 50? Why?
14. Can Newion-Raphson iteration be used to solve f(x) = 0 if f(x) = x1/3? Why?
15. Can Newton-Raphson iteration be used to solve f(x) = 0if f(x) = (x-3)1/2 and the starting value is po = 4? Why?
16. Establish the limit of the sequence in (1 1).
17. Prove that the sequence (Px) in equation (4) of Theorem 2.5 converges to p. Use the following steps.
6. (a) Show that if p is a fixed point of g(x) in equation (5) then p is a zero of f(x).
- b) If p is a zero of f(x) and f'(p) ‡ 0, show that g' (p) = 0. Use part (b) an Theorem 2.3 to show that the sequence (P) in equation (4) converges to p
18. Prove equation (23) of Theorem 2.6. Use the following steps. By Theorem 1.11, we can expand f(x) about * = px to get

<!-- formula-not-decoded -->

Since p is a zero of f(x), we set x = pand obtain

- (a) Now assume that f'(x) # O for all x near the root p. Use the facts given above and f'(Pk) # 0 to show that

<!-- formula-not-decoded -->

- (b) Assume that f'(x) and f"(x) do not change too rapidly so that we can use the approximations f'(P) = f'(p) and f"(ck) = f"(p). Now use part (a) to get

<!-- formula-not-decoded -->

19. Suppose that A is a positive real number.
2. (a) Show that A has the representation A = q × 22m, where 1/4 ≤ q &lt; 1 and m is
3. (b) Use part (a) to show that the square root is A'/2 = q'/2 × 2'. Remark. Let po = (29 + 1) /3, where 1/4 ≤ q &lt; 1, and use Newton's formula (11). After three iterations, p3 will be an approximation to ql/2 with a precision of 24 binary digits. This is the algorithm that is often used in the computer's hardware to compute square roots.
20. (a) Show that formula (27) for the secant method is algebraically equivalent to

<!-- formula-not-decoded -->

- (b) Explain why loss of significance in subtraction makes this formula inferior for computational purposes to the one given in formula (27).
21. Suppose that p is a root of order M = 2 for f(x) = O. Prove that the accelerate Vewton-Raphson iteratior

<!-- formula-not-decoded -->

converges quadratically (see Exercise 18).

22. Halley's method is another way to speed up convergence of Newton's method. The Halley iteration formula is

<!-- formula-not-decoded -->

The term in brackets is the modification of the Newton-Raphson formula. Halley's method will yield cubic convergence (R = 3) at simple zeros of f(x).

- (a) Start with f(x) = x? - A and find Halley's iteration formula g(x) for finding VA. Use po = 2 to approximate V5 and compute pi. p2, and p3.

- (b) Start with f(x) = x3 - 3x + 2 and find Halley's iteration formula g(x). Use po = -2.4 and compute p1, P2, and p3.
23. A modified Newton-Raphson method for multiple roots. If p is a root of multiplicity M, then f(x) = (x - p)"q(x), where q (p) # 0.
- (a) Show that h(x) = f(x)/J (x) has a simple root at p.
- (5) Show that when the Newton-Raphson method is applied to finding the simple root p of h(x) we get g(x) = x - h (x)/h' (x), which becomes

<!-- formula-not-decoded -->

- (c) The iteration using &amp; (x) in part (b) converges quadratically to p. Explain why this happens.
- (d) Zero is a root of multiplicity 3 for the function f(x) = sin(x). Start wit o = 1 and compute pl, P2, and p3 using the modified Newton-Raphsor method.
24. Suppose that an iterative method for solving f(x) = 0 produces the following four consecutive error terms (see Example 2.11): Eo = 0.400000, E1 = 0.043797, Ez = 0.000062, and E3 = 0.000000. Estimate the asymptotic error constant A and the order of convergence R of the sequence generated by the iterative method.

## Algorithms and Programs

1. Modify Programs 2.5 and 2.6 to display an appropriate error message when (i) division by zero occurs in (4) or (27), respectively, or (i) the maximum number of iterations, max1, is exceeded.
2. is he serend ive to hop tayle 4, Mindle prograce 3e and 2 by 4) play sequences generated by (4) and (27), respectively.
3. Modify Program 2.5 to use Newton's square-root algorithm to approximate each vi the following square roots to 10 decimal places.
4. (a) Start with po = 3 and approximate v8.
5. (b) Start with po = 10 and approximate v91.
6. (c) Start with po = - 3 and approximate - v8.
4. Modify Program 2.5 to use the cube-root algorithm in Exercise 11 to approximute each of the following cube roots to 10 decimal places.
8. (a) Start with po = 2 and approximate 71/3.
9. (b) Start with po = 6 and approximate 2001/3.
10. (c) Start with po = - 2 and approximate (-7)1/3.
5. Modify Program 2.5 to use the accelerated Newton-Raphson algorithm in Theo rem 2.7 to find the root p of order M of each of the following functions
12. (a) f(x) = (x - 2)S, M= 5, p = 2; start with po = 1.
13. (b) f(x) = sin(r3), M = 3, p = 0; start with po = 1.
14. (e) f(x) = (x - 1) In(x), M = 2, p = 1; start with po = 2.
6. Modify Program 2.5 to use Halley's method in Exercise 22 to find the simple zero of f(x) = x3 - 3x + 2. using PO=-2.4.
7. Suppose that the equations of motion for a projectile are

<!-- formula-not-decoded -->

- (a) Find the elapsed time until impact accurate to 10 decimal places.
- (b) Find the range accurate to 10 decimal places.
8. (a) Find the point on the parabola y = *' that is closest to the point (3, I) accurate to IO decimal places."
- (b) Find the point on the graph of y = sin(x - sin(x)) that is closest to the point (2.1, 0.5) accurate to 10 decimal places.
- (c) Find the value of x at which the minimum vertical distance berween the graphs of f(x) = x° + 2 and g(x) = (x/5) - sin(x) occurs accurate to 10 decimal places.
9. An open-top box is constructed from a rectangular piece of sheet metal measuring 10 by 16 inches. Squares of what size (accurate to 0.00000000 1 inch) should be cut fron he corners if the volume of the box is to be 100 cubic inches
- I. A catenary is the curve formed by a hanging cable. Assume that the lowest point 0, 0); then the formula for the catenary is y = C cosh(x/C) - C. To determine th Catenary that goes through (ta, b) we must solve the equation b = Ccoshla/C) -C
- (a) Show that the catenary through (#10, 6) is y = 9.1889 cosh(x/9.1889) 9.1889.
- (b) Find the catenary that passes through (+12, 5).

## 2.5 Aitken's Process and Steffensen's and Muller's Methods (Optional)

In Section 2.4 we saw that Newton's method converged slowly at a multiple root and the sequence of iterates (pk| exhibited linear convergence. Theorem 2.7 showed how to speed up convergence, but it depends on knowing the order of the root in advance.

## Aitken's Process

A technique called Aitken's 4ª process can be used to speed up convergence of any sequence that is linearly convergent. In order to proceed, we will need a definition.

Definition 2.6. Given the sequence (Pn)"2o, define the forward difference Apn by

<!-- formula-not-decoded -->

Higher powers 4* pn are defined recursively by

<!-- formula-not-decoded -->

Theorem 2.8 (Aitken's Acceleration). Assume that the sequence (pa)no converges linearly to the limit p and that p - Pr # 0 for all n ≥ O. If there exists a real number A with Al &lt; 1 such that

<!-- formula-not-decoded -->

then the sequence (gn!"= defined by

<!-- formula-not-decoded -->

converges to p faster than (PrIn=o, in the sense that

<!-- formula-not-decoded -->

Proof. We will show how to derive formula (4) and will leave the proof of (5) as an exercise. Since the terms in (3) are approaching a limit, we can write

<!-- formula-not-decoded -->

The relations in (6) imply that

<!-- formula-not-decoded -->

Table 2.10 Linearly Convergent Sequence (P)

|       Pr |   En = Pr-p |   En An - En=1 |
|----------|-------------|----------------|
| 0.606531 |  0.0393874  |      -0.586617 |
| 0.545239 | -0.0219041  |      -0.556119 |
| 0.579703 |  0.0125598  |      -0.5734   |
| 0.560065 | -0.00707866 |      -0.563597 |
| 0.571172 |  0.00402886 |      -0.569155 |
| 0.564863 | -0.00228034 |      -0.566002 |

Table 2.11 Derived Sequence (9n) Using Aitken's Process

|    |          |      9n - p |
|----|----------|-------------|
|  1 | 0.567299 | 0.000155699 |
|  2 | 0.567193 | 4.9852e-05  |
|  3 | 0.567159 | 1.6074e-05  |
|  4 | 0.567148 | 5.163e-06   |
|  5 | 0.567145 | 1.662e-06   |
|  6 | 0.567144 | 5.34e-07    |

When both sides of (7) are expanded and the terms p? are canceled, the result is

<!-- formula-not-decoded -->

The formula in (8) is used to define the term 9n. It can be rearranged algebraically to obtain formula (4), which has less error propagation when computer calculations are made.

e* and starting with po = 0.5. After convergence has been achieved, the limit is P = 0.567143290. The values n and An are given in Tables 2.10 and 2.11. For illustration, the value of a is given by the calculation

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Figure 2.17 The starting approximations po, Pl, and Pa for Muller's method, and the differences ho and hi.

<!-- image -->

Although the sequence (9n) in Table 2.11 converges linearly, it converges faster than (Pn) in the sense of Theorem 2.8, and usually Aitken's method gives a better improvement than this. When Aitken's process is combined with fixed-point iteration. the result is called Steffensen's acceleration. The details are given in Program 2.7 and in the exercises.

## Muller's Method

Muller's method is a generalization of the secant method, in the sense that it doenot require the derivative of the function. It is an iterative method that requires thre: starting points (po, f(po)), (P1, f(PI)), and (P2. f(p2)). A parabola is constructeri that passes through the three points; then the quadratic formula is used to find a roc of the quadratic for the next approximation. It has been proved that near a simpl root Muller's method converges faster than the secant method and almost as fast a Newton's method. The method can be used to find real or complex zeros of a functio!! and can be programmed to use complex arithmetic.

Without loss of generality, we assume that p2 is the best approximation to th root and consider the parabola through the three starting values, shown in Figure 2.17 Make the change of variable

<!-- formula-not-decoded -->

and use the difference

<!-- formula-not-decoded -->

Consider the quadratic polynomial involving the variable t:

<!-- formula-not-decoded -->

Each point is used to obtain an equation involving a, b, and c:

<!-- formula-not-decoded -->

From the third equation in (12), we see that

<!-- formula-not-decoded -->

Substituting (13) into the first two equations in (12) and using the definition eo = fo-c and el = f1 - c results in the linear system

<!-- formula-not-decoded -->

Solving the linear system for a and b results in

<!-- formula-not-decoded -->

The quadratic formula is used to find the roots t = 21, 22 of (11):

<!-- formula-not-decoded -->

Formula (16) is equivalent to the standard formula for the roots of a quadratic and is better in this case because we know that c = f2.

To ensure stability of the method, we choose the root in (16) that has the smallest absolute value. If b &gt; O, use the positive sign with the square root, and if b &lt; O, use the negative sign. Then p3 is shown in Figure 2.17 and is given by

<!-- formula-not-decoded -->

To update the iterates, choose po and pi to be the two values selected from among (Po. Pl, P3} that lie closest to p3 (i.e., throw out the one that is farthest away). Then replace phiwith ps. Although a lot of auxiliary calculations are done in Muller's method, only requires one function evaluation per iteratio f Muller's method is used to find the real roots of f(x) = O. it is possible th one may encounter complex approximations, because the roots of the quadratic in (16) might be complex (nonzero imaginary components). In these cases the imaginary components will have a small magnitude and can be set equal to zero so that the calculations proceed with real numbers.

Table 2.12 Comparison of Convergences near a Simple Root

|              | Secant method                                                                                            | Muller's method                                                                             | Newton's method                                                  | Steffensen with Newton                                                                                   |
|--------------|----------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| N -O 4 5 6 7 | -2.600000000 -2.400000000 -2.106598985 -2.022641412 -2.001511098 - 2.000022537 -2.000000022 -2.000000000 | -2.600000000 -2.500000000 -2,400000000 - 1.985275287 -2.000334062 -2.000000218 -2.000000000 | -2.400000000 -2.076190476 -2.003596011 -2.000008589 -2.000000000 | -2.400000000 -2.076190476 -2.003596011 -1.982618143 - 2.000204982 -2.000000028 -2.000002389 -2.000000000 |

## Comparison of Methods

Steffensen's method can be used together with the Newton-Raphson fixed-point function g(x) = x - f(x)/f'(x). In the next two examples we look at the roots of the polynomial f(x) = * - 3x + 2. The Newton-Raphson function is g(x) = (2x"- 2)/(3x2-3). When this function is used in Program 2.7, we get the calculations under the heading Steffensen with Newton in Tables 2.12 and 2.13. For example, starting with po = -2.4, we would compute

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Then Aitken's improvement will give p3 = - 1.982618143.

Example 2.19 (Convergence near a Simple Root). This is a comparison of methods for the function f(x) = x3 - 3x + 2 near the simple root p = - 2.

Newton's method and the secant method for this function were given in Examples 2.1+ and 2.16, respectively. Table 2.12 provides a summary of calculations for the methods. ·

Example 2.20 (Convergence near a Double Root). This is a comparison of the methoc!» for the function f(x) = x3 - 3x + 2 near the double root p = 1. Table 2.13 provides il summary of calculations.

Newton's method is the best choice for finding a simple root (see Table 2.12). AT .: double root, either Muller's method or Steffensen's method with the Newton-Raphson formula is a good choice (see Table 2.13). Note in the Aitken's acceleration formula (4 that division by zero can occur as the sequence (Pk} converges. In this case, the last calculated approximation to zero should be used as the approximation to the zero of J.

Table 2.13 Compatison of Convergence Near a Double Root

| Secant method                                                                                                           | Muller' nethod                                                                                              | Newton's method                                                                                                           | Steffensen                                                                                                                          |
|-------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| 1.400000000 1.200000000 1.138461538 1.083873738 1.053093854 1.032853156 1.020429426 1.012648627 1.007832124 1.004844757 | 1.400000000 1.300000000 1.200000000 1.003076923 1.003838922 1.000027140 0.999997914 0.999999747 1.000000000 | 1.200000000 1.103030303 1.052356417 1.026400814 1.013257734 1.006643418 1.003325375 1.001663607 1.000832034 1.000416075 : | with Newton 1.200000000 1.103030303 1.052356417 0.996890433 0.998446023 0.999223213 0.999999193 0.999999597 0.999999798 0.999999999 |

In the following program the sequence [Pk), generated by Steffensen's method with the Newton-Raphson formula, is stored in a matrix &amp; that has max1 rows and three columns. The first column of &amp; contains the initial approximation to the root, Po, and the terms p3, P6, ..., P3x,... generated by Aitken's acceleration method (4). The second and third columns of Q contain the terms generated by Newton's method. The stopping criteria in the program are based on the difference between consecutive terms from the first column of 0.

Program 2.7 (Steffensen's Acceleration). To quickly find a solution of the fixedpoint equation * = 8(x) given an initial approximation po; where it is assumed that both g(x) and g'(x) are continuous, |g' (x); &lt; 1, and that ordinary fixed-point iteration converges slowly (linearly) to p.

function [p, Q]=steff(f, df, pO, delta, epsilon, max1)

Input - I is the object function input as a string 'f'

%

- df is the derivative of f input as a string 'df'

%

- po is the initial approximation to a zero of f

- delta is the tolerance for po

%

%

- epsilon is the tolerance for the function values y

- maxi is the maximum number of iterations

%Output - p is the Steffensen approximațion to the zero

- Q is the matrix containing the Steffensen sequence

'Initialize the matrix R

R=zeros (max1, 3) :

R (1,1) =pO;

```
for k=1:max1 for j=2:3 %Denominator in Newton-Raphson method is calculated ardenon-feval (df, R(k, j-1)); %Calculate Newton-Raphson approxinations if nIdenom=-0 'division by zero in Newton-Raphson method' break else R(k, j)=A(k,j-1)-feval (I,R(k,j-1))/nrdenom; end Denominator in Aitken's Acceleration process calculate aadenon=R (k, 3)-2*R (k, 2) +R(k, 1) ; %Calculate Aitken's Acceleration approximations if aadenom==0 'division by zero in Aitken's Acceleration' break else R(k+1, 1)-R (k, 1) - (R(k, 2)-R(k, 1)) ^2/aadenom; end end %End program if division by zero occurred =f (urdencm= =0) | (aadenom==0) break end %Stopping criteria are evaluated err*abs(R(k, 1)-R(k+1, 1)) ; relerr=eII/(abs(R(k+1,1))+delta) ; y=feval (f, R(kti, 1):; if (err<delta)|(Ielery<delta)|(y<epsilon) % p and the matrix 2 are determined p=A (k+1,1) ; Q=A(:: x+1,::; break end end
```

Program 2.8 (Muller's Method). To find a root of the equation f(x) = 0 given three distinct initial approximations po. pr, and pz.

```
function [p,y, err]-muller (f,pO, p1, p2, delta apsilon, max1) 'Input - I is the object function input as a string 'f' % - po, pl, and p2 are the initial approximations % - delta is the tolerance for po, pi, and p2 % - epsilon the the tolerance for the function values y maxi is the maximum number of iterations %Dutput - p is the Muller approximation to the zero of f - y is the, function value y = f(p) - err is the error in the approximation of p. WInitialize the matrices P and Y p=[po p1 p2] ; Y*feval (1,P) ; %Calculate a and b in formula (15) for k=1: max1 20=P(1)-P(3); 41=P(2) -P(3); 0MY (1) -Y (3); 81-Y(2)-Y(3); C=Y (3); denom=h1+20~2-20*h1*2; = (00*21-e1*h0)/denom =(e1*20~2-60*21 2)/denon %Suppress any complex roots if b°2-4*a*c > 0 disceggrt (b^2-4*a*c) ; else disc*0; end %Fund the smallest root of (17) if b < 0 disca-disc: end 2=-2#c/ (b+disc); p=P (3) +z; %Sort the entries of P to find the two closest to p if abs (p-P (2)) <abs (p-P(1)) Q+1P (2) P(1) P(3)] ; P=Q: Y= feval (f.,P) ; 18 abs (p-P(3)) <abs (p-p(2)) R=[P(1) P(3) P(2)): P=R;
```

```
Y=feval (I,P) ; end %Replace the entry of P that was farthest from p with p P(3) =p; y 3) Taval (4, P(3)) ; Determine stopping criteria eir=abs(z) ; relerr=err/(abs(p)+delta); if (err<delta)| (reler<delta) | (abs(y) ‹epsilon) break end end
```

## Exercises for Aitken's, Steffensen's, and Muller's Methods

1. Find Apn. where
2. (a) Pn = 5
3. (b) Pr = 6n + 2
2. Let pn = 2n? + 1. Find A* pr, where
5. (a) k=2
6. (b) k = 3
7. (c) Pn = n(n+1)
8. (c) k = 4

3. Let Pr = 1/2". Show that an = O for all n, where &amp;n is given by formula (4).

4. Let Pn = 1/n. Show that an = 1/(2n + 2) for all n; hence there is little acceleration of convergence. Does (Pr) converge to 0 linearly? Why?
5. Let pn = 1/(2" - 1). Show that qn = 1/ (4"+1 - 1) for all n.
6. The sequence pr = 1/(4" + 4-"') converges linearly to O. Use Aitken's formula (4) to find a1, 92, and 93, and hence speed up the convergence.
4. . The sequence (Pn) generated by fixed-point iteration starting with po = 2.5 and usin: he function g(x) = (6 + x)|/2 converges linearly to p = 3. Use Aitken's formul (4) to find q1, 92, and q3, and hence speed up the convergence.
8. The sequence (Pn) generated by fixed-point iteration, starting with po = 3.14, and using the function g(x) = In(x) + 2 converges linearly to p ~ 3.1419322. Use Aitken's formula (4) to find q1, 92, and q3, and hence speed up the convergence
9. For the equation cos(x) - 1 = 0, the Newton-Raphson function is g(x) = x - (1 cos(x)) / sin(x) = x - tan(x/2). Use Steffensen's algorithm with g(x) and start wit o = 0.5, and find pl, p2, and p3; then find pa, Ps, and p
10. Convergence of series. Aitken's method can be used to speed up the convergence of a series. If the nth partial sum of the series is

|    |         Pn |             |
|----|------------|-------------|
|    | 0.5        | -0.26437542 |
|    | 0.235294   |             |
|    | 0.0622568  |             |
|    | 0.0156212  |             |
|    | 0.00390619 |             |
| 5  | 0.00097656 |             |

<!-- formula-not-decoded -->

show that the derived series using Aitken's method is

<!-- formula-not-decoded -->

In Exercises 11 through 14, apply Aitken's method and the results of Exercise 10 to speed up the convergence of the series.

11. Sn = Ik= (0.99)k

<!-- formula-not-decoded -->

14. Sn = [1=I7E
15. Use Muller's method to find the root of f(x) = x3 - x - 2. Start with po = 1.0, P1 = 1.2, and p2 = 1.4 and find p3, pa, and ps.
16. Use Muller's method to find the root of f(x) = 4x2 - ex. Start wish po = 4.0. P1 = 4.1, and p2 = 4.2 and find p3, pa, and ps.
17. Let (Pn) and (qn) be any two sequences of real numbers. Show that
5. (a) A(pn+qn) = Apn + Agn
18. Start with formula (8), add the terms pn+2 and - Pn+2 to the right side, and show that an equivalent formula is

<!-- formula-not-decoded -->

19. Assume that the error in an iteration process satisfies the relation En+1 = KEn for some constant Kand |K| &lt;1.
2. (a) Find an expression for E, that involves Eo, K, and n.
3. (b) Find an expression for the smallest integer N so that | EN| &lt; 10-8.

## Algorithms and Programs

1. Use Steffensen's method with the initial approximation po = 0.5 to approximate the zero of f (x) = x - sin(x) accurate to 10 decimal places.
2. Use Steffensen's method with the initial approximation po = 0.5 to approximate the zero of f(x) = sin(x3) closest to 0.5 accurate to 10 decimal places.
3. Us Muller s m ero oi (h) = i + 2 -xina) acc patc to 12 decimal plac, and

Use this modification of Program 2.8 with the initial approximations po = 2.4, pl = 2.3, and pz = 2.2 to find a zero of f(x) = 3 cos(x) + 2 sin(x) accurate to 8 decimal places.

<!-- image -->

## The Solution of Linear Systems AX = B

hree planes form the boundary of a solid in the first octant, which is shown in Fig re 3.1. Suppose that the equations for these planes ar

<!-- formula-not-decoded -->

What are the coordinates of the point of intersection of the three planes? Gaussian elimination can be used to find the solution of the linear system

<!-- formula-not-decoded -->

In this chapter we develop numerical methods for solving systems of linear equations.

## 3.1 Introduction to Vectors and Matrices

rie i die cortina eor X is an ordered set of N real numbers and is usually

<!-- formula-not-decoded -->

Sicin go al v-dimensional vend is ale idim crotot apace. Whe a eter ns

•

Figure 3.1 The intersection of three planes

<!-- image -->

used to denote a movement between two points in space, it is called a displacement vector.

Let another vector be Y = (Y1, y2,.... YN). The two vectors X and Y are said to be equal if and only if each corresponding coordinate is the same; that is,

<!-- formula-not-decoded -->

The sum of the vectors X and Y is computed component by component, using the definition

<!-- formula-not-decoded -->

The negative of the vector X is obtained by replacing each coordinate with its negative:

<!-- formula-not-decoded -->

The difference Y - X is formed by taking the difference in each coordinate:

<!-- formula-not-decoded -->

Vectors in N-dimensional space obey the algebraic property

<!-- formula-not-decoded -->

If c is a real number (scalar), we define scalar multiplication c X as follows:

<!-- formula-not-decoded -->

If c and d aré scalars, then the weighted sum c X + dY is called a linear combination of X and Y, and we write

<!-- formula-not-decoded -->

The dot product of the two vectors X and Y is a scalar quantity (real number) defined by the equation

<!-- formula-not-decoded -->

The norm (or length) of the vector X is defined by

<!-- formula-not-decoded -->

Equation (10) is referred to as the Euclidean norm (or length) of the vector X. Scalar multiplication cX stretches the vector X when cl &gt; 1 and shrinks the vector when lol &lt; 1. This is shown by using equation (10):

<!-- formula-not-decoded -->

An important relationship exists between the dot product and norm of a vector. If both sides of equation (10) are squared and equation (9) is used, with Y being replaced with X, we have

<!-- formula-not-decoded -->

If X and Y are position vectors that locate the two points (X1, X2,..., xN) and (yr. yz.... YN) in N-dimensional space, then the displacement vector from X to Y is siven by the difference

<!-- formula-not-decoded -->

Notice that if a particle starts at the position X and moves through the displacement y -- X, its new position is Y. This can be obtained by the following vector sum:

<!-- formula-not-decoded -->

Using equations (10) and (13), we can write down the formula for the distance between two points in N-space.

<!-- formula-not-decoded -->

When the distance between points is computed using formula (15), we say that the points lie in N-dimensional Euclidean space.

Example 3.1. Let X = (2, -3, 5, - 1) and Y = (6, 1, 2, -4). The concepts mentioned above are now illustrated for vectors in 4-space.

| Sum                      | X + Y = (8,-2,7, -5)                     |
|--------------------------|------------------------------------------|
| Difference               | X - Y = (-4, -4,3,3)                     |
| Scalar multiple          | 3X = (6, -9, 15, - 3)                    |
| Length                   | &#124;X&#124;&#124;= (4+9+25+111/2=39112 |
| Dot product              | X• Y = 12 - 3 + 10 + 4 = 23              |
| Displacement from X to Y | Y - X = (4,4.-3, -3)                     |
| Distance from X to Y     | &#124;X-X&#124;1= (16+16+9+9112=50112    |

It is sometimes useful to write vectors as columns instead of rows. For example,

<!-- formula-not-decoded -->

Then the linear combination cX + dY is

<!-- formula-not-decoded -->

By choosing c and d appropriately in equation (17), we have the sum 1X + 1Y he difference IX - 1Y, and the scalar multiple c X + OY. We use the superscript ".. for transpose to indicate that a row vector should be converted to a column vector, and vice versa.

<!-- formula-not-decoded -->

The set of vectors has a zero element 0, which is defined by

<!-- formula-not-decoded -->

Theorem 3.1 (Vector Algebra). Suppose that X. Y, and Z are N-dimensional vectors and a and b are scalars (real numbers). The following properties of vector addition and scalar multiplication hold:

| (20) Y+X= X+ Y   |
|------------------|
| (21) 0+X=X+0     |

commutative property additive identity

(22)X-X=X+(-X)=0

23)(+)+2=x|1Z

(24)(atb)X=ax+bx

(25)

a(X+X)=aX +aY

(26) a(bX) = (ab)X

additive inverse

associative property

distributive property for scalars

distributive property for vectors

associative property for scalars

## Matrices and Two-dimensional Arrays

A matrix is a rectangular array of numbers that is arranged systematically in rows and columns. A matrix having M rows and N columns is called an M × N (read "M by N") latrix. The capital letter A denotes a matrix, and the lowercase subscripted letter a enotes one of the numbers forning the matrix. We wril

<!-- formula-not-decoded -->

where aij is the number in location (i, j) (i.e., stored in the ith row and /th column of the matrix). We refer to aij as the element in location (i, j). In expanded form we

<!-- formula-not-decoded -->

The rows of the M × N matrix A are N-dimensional vectors:

<!-- formula-not-decoded -->

The row vectors in (29) can also be viewed as 1 x N matrices. Here we have sliced the M × N matrix A into M pieces (submatrices) that are 1 × N matrices.

In this case we could express A as an M × 1 matrix consisting of the 1 × N row matrices Vi; that is,

<!-- formula-not-decoded -->

Similarly, the columns of the M × N matrix A are M × 1 matrices:

<!-- formula-not-decoded -->

In this case we could express A as a l x N matrix consisting of the M × 1 column matrices C j:

<!-- formula-not-decoded -->

Example 3.2, Identify the row and column matrices associated with the 4 × 3 matrix

<!-- formula-not-decoded -->

The four row matrices are V1 = [-2 4 9] V2= [5-7 1] 3= [0 -3 8] and V4 = [-4 6 -5]. The three column matrices are

<!-- formula-not-decoded -->

Notice how A can be represented with these matrices:

<!-- formula-not-decoded -->

Let A = laiMx and B = [bijlMxu be iwo matrices of the same dimension. The two matrices A and B are said to be equal if and only if each corresponding element is the same; that is,

<!-- formula-not-decoded -->

The sum of the two M × N matrices A and B is computed element by element, using the definition

<!-- formula-not-decoded -->

tive the negalive of the maris a is obained by replacing each eement with its nega

<!-- formula-not-decoded -->

The difference A - B is formed by taking the difference of corresponding coordi-

<!-- formula-not-decoded -->

If c is a real number (scalar), we define scalar multiplication cA as follows:

<!-- formula-not-decoded -->

If p and q are scalars, the weighted sum pA + qB is called a linear combination of the matrices A and B, and we write

<!-- formula-not-decoded -->

The zero matrix of order M × N consists of all zeros:

<!-- formula-not-decoded -->

Example 3.3. Find the scalar multiples 2A and 3B and the linear combination 2A - 3B for the matrices

<!-- formula-not-decoded -->

Using formula (37), we obtain

The linear combination 2A - 3B is now found:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Theorem 3.2 (Matrix Addition). Suppose that A, B, and C are M × N matrices and p and q are scalars. The following properties of matrix addition and scalar multiplication hold:

- (40) B+A= A+B

- (41) 0+A=A +0

- (42) •A-A= A +(-A) =0

- (43) (A+B)+C=A+ (B +C)

- (44) (P +4)A =pA+4A

- (45) p(At B) = pA + pB

- (46) p(qA) = (pq)A

commutative property

additive identity

additive inverse

associative property

distributive property for scalars

distributive property for matrices

associative property for scalars

## Exercises for Introduction to Vectors and Matrices

The reader is encouraged to carry out the following exercises by hand and with MATLAB.

1. Given the vectors andY, find (a)X+Y, (b)X-X. (c) 3X. (d) |XIl (e) 78- 4K, if) X. Y, and (g) |7Y - 4X).
2. (i} * = (3, - 4) and Y = (-2,8)
3. (li) * = (-6,3,2) and Y = (-8, 5, 1)
4. fili) X = (4.-8, 1) and Y = (1, - 12, - II)
5. (iv) X = (1.-2.4,2) and Y = (3, -5, - 4. 0)
2. Using the law of cosines, it can be shown that the angle 6 between two vectors X and Y is given by the relation

<!-- formula-not-decoded -->

Find the angle, in radians, between the following vectors:

- (a) X = (-6,3. 2) and Y = (2, - 2, 1)
- (b) X = (4, -8, 1) and Y = (3,4, 12)
3. Two vectors Xand Y are said to be orthogonal (perpendicuiar) if the angle hetween them is r/2
- (a) Prove that X and Y are orthogonal if and only if X · Y = 0. Use part (a) ro determine if the following vectors are orthogonal.
- (b) * = (-6. 4,2) and Y = (6.5,8)
- (c) X = (-4, 8, 3) and Y = (2.5. 16)
- (d) X = (-5.7.2) and Y = (4, 1,6)
- (e) Find two different vectors that are orthogonal to X = (1.2, -5).
4. Find (a) A + B, (b) A - B, and (c) 3A - 2B for the matrices

<!-- formula-not-decoded -->

5. The transpose of an M × N' matrix A. denoted A', is the N × M matrix obtaned from A by convening the rows of A to columns of A'. That is, if A = layla mi A' = Ib, Ivyy. then the elements satisfy the relation

<!-- formula-not-decoded -->

Find the transpose of the following matrices.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

6. The square matrix A of dimension N x N is said lo be symmetric if A = A' (see Exercise 5 for the definition of A'). Determine whether the following square matrices are symmetric.
2. (d) A = (aulux, whereau = fi-ll -, 17)

<!-- formula-not-decoded -->

7. Prove statements (20), (24), and (25) in Theorem 3.1.

## 3.2 Properties of Vectors and Matrices

A lincar combination of the variables *1, x2, .... iN is a sum

<!-- formula-not-decoded -->

where ax is the coefficient of xx fork = 1,2..... N.

A linear equation in x1. x2,. ….,Xn is oblained by requiring the linear combination in (1) to take on a prescribed value b; that is,

<!-- formula-not-decoded -->

Systems of linear equations arise frequently, and if M equations in N unknowns are given, we write

<!-- formula-not-decoded -->

To keep track of the different cofficients in each equation, it is necessary to use the

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Concrete (used for sidewalks, etc.) is a mixture of portland cement, sand, and gravel. A distributor has three batches available for contractors. Batch 1 contains cement, sand, and gravel mixed in the proportions 1/8, 3/8, 4/8; batch 7 has the proportions 2/10,5/10, 3/10; and batch 3 has the proportions 2/5, 3/5, 0/5.

Let 21, X2, and x3 denote the amount (in cubic yards) to be used from each batch to form a mixture of 10 cubic yards. Also, suppose that the mixture is to contain by = 2.3, bz = 4.8, and b3 = 2.9 cubic yards of portland cement, sand, and gravel, respectively. Then the system of linear equations of the ingredients is

<!-- formula-not-decoded -->

The solution to the linear system (5) is xy = 4, x2 = 3, and x3 = 3, which can be verified by direct substitution into the equations:

<!-- formula-not-decoded -->

## Matrix Multiplication

Definition 3.1. If A = [aik]MxN and B = [b]uxp are two matrices with the property that 4 has as many columns as B has rows, then the matrix product AB is defined to be the matrix C of dimension M × P:

<!-- formula-not-decoded -->

where the element cij of C is given by the dot product of the ith row of A and the jth column of B:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Example 3.5. Find the product C = AB for the following matrices, and tell why BA is not defined.

<!-- formula-not-decoded -->

The matrix A has two columns and B has two rows, so the matrix product AB is defined. The product of a 2 × 2 and a 2 x 3 matrix is a 2 x 3 matrix. Computation reveals

•

that

<!-- formula-not-decoded -->

When an attempt is made to form the product BA, we discover that the dimensions are noi compatible in this order because the rows of B are three-dimensional vectors and the columns of A are two-dimensional vectors. Hence the dot product of the jth row of B and the kth column of A is not defined. ·

If it happens that AB = BA, we say that A and B commute. Most often, even when AB and B A are both defined, the products are not necessarily the same.

We now discuss how to use matrices to represent a linear system of cquations. The linear equations in (3) can be written as a matrix product. The coefficients akj are stored in a matrix A (called the coefficient matrix) of dimension M × N, and the unknowns x j are stored in a matrix X of dimension N × 1. The constants bx are stored in a matrix B of dimension M × 1. It is conventional to use column matrices for both X and B and write

<!-- formula-not-decoded -->

The matrix multiplication AX = B in (8) is reminiscent of the dot product for ordinary vectors, because each element by in B is the result obtained by taking the dot product of row k in matrix A with the column matrix X.

Example 3.6. Express the system of linear equations (5) in Example 3.4 as a matrix product. Use matrix multiplication to verify that [4 3 3]' is the solution of (5):

<!-- formula-not-decoded -->

To verify that [4 3 3]' is the solution of (5), we must show that A 4 3 3] = [2.3 4.8 29]:

<!-- formula-not-decoded -->

## Some Special Matrices

The M × N matrix whose elements are all zero is called the zero matrix of dimension M x Nand is denoted by

<!-- formula-not-decoded -->

When the dimension is clear, we use f) In denote the zero matrix. The identity matrix of nrder N is the square matrix given by

<!-- formula-not-decoded -->

It is the multiplicative identity, as illustrated in the next example.

Example 3.7. Let A be a 2 × 3 matrix. Then Y2A = Al4 = A. Multiplication of A un the left by Is results in

Mulriplication of A on the right by I 3 results in

<!-- formula-not-decoded -->

Some properties of matrix multiplication are given in the following theorem.

heorem 3.3 (Matrix Multiplication). Suppose that e is a scalar and that A. I id Care matrices such char the indicated sums and products are defined: the

- (12) (AB)C = A(BC)

associativity of matrix multiplication identity matrix

- (13) IA = AI - A

- (14) A(B + C)= AB + AC

left distributive property

- (15) (A+ B)C - AC + BC

righr distributive property

- (16) r (A B) = (cA)B = A(cB)

scalar associative property

## The Inverse of a Nonsingular Matrix

* Co map i a is care aphin to marine mile if terent so marie such that

<!-- formula-not-decoded -->

If no such matrix B can be found, A is said to be singular. When B can be found and (17) holds, we usually write B = 1-' and use the familiar relation

<!-- formula-not-decoded -->

It is easy to show that at most one matrix B can be found that satisfies relation (17). Suppose thal C is also an inverse of A (i.e., AC = CA = 1). Then properties (12) and (13) can be used to obtain

<!-- formula-not-decoded -->

## Determinants

The 4 or 410F 418 * 4 is a scalar quantity (real number) and is denoted

<!-- formula-not-decoded -->

then it is customary to write

<!-- formula-not-decoded -->

Although the notation for a determinant may look like a matrix, its properties are comicfinition of det(A) found in most linear algebra texibooks is not tractable for compu ation when N &gt; 3. We will review how to compute determinants using the cofacto elimination and is mentioned in the body of Program 3.3

If A - lal is a 1 × 1 matrix, we define det(A) = a11. If A = [airINxN, where Na z then let My be the deterian tha. he deem ambatrix of 4 obtained i, is said to be th minor ofa,. in corator A, of ai, is defimed as Ai, = (-1)-iM hi. Then the

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Applying formula (19), with i = 1, t0 the 2 × 2 matrix

N x N matrix to the calculation of a number of 2 × 2 determinants.

Example 30 earmula 19) with i = 1 and formula 20) with i = 2 1 calculate the

<!-- formula-not-decoded -->

Using formula (19) with i = 1, we obtain

<!-- formula-not-decoded -->

Using formula (20) with j = 2, we obtain

<!-- formula-not-decoded -->

of The following the ny im 4 = m or duane fore mento and uniqueness

Theorem 3.4. Assume that A is an N x N matrix. The following statements are equivalent.

- (211) Given any N × 1 matrix B, the linear system AX = B has a unique solution.
- (22) The matrix A is nonsingular (i.e., A-' exists).
- (23) The system of equations AX = 0 has the unique solution X = 0.
- (24) det(A) ‡ 0.

ment 21 5 rue, ed 34 men 2 tomati lebr ores (1) andra great. following line of reasoning:

- (25) AX=B implies A'AX= AT'B. which implies X= A-'B.

Example 3.9. Use the inverse matrix

and the reasoning in (25) to solve the linear system AX = B:

Using (25), we get

Remark. In practice we never numerically calculate the inverse of a nonsingular atrix or the determinant of a square matrix. These concepts are used as theoretic cols" to establish the existence and uniqueness of solutions or as a means to ale braically express the solution of a linear system (as in Example 3.9).

## Plane Rotations

Suppose that A is a 3 × 3 matrix and U = [* y ¿ isa 3x1 matrix; then the product V = AU is another 3 x 1 matrix. This is an example of a linear transformation, and applications are found in the area of computer graphics. The matrix U is equivalent to the positional vector U = (x, y, z), which represents the coordinates of a point in three-dimensional space. Consider three special matrices:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Table 3.1 Coordinates of the Vertices of a Cube under Successive Rotations

| U                                                                                | V = R: (7) U                                                                                                                                                                                     |                                                                                                                                                                                                                                                              |
|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| (0. 0. 0) (1, 00)' (0, 1, 0)' (0,0, 1)' (1, 1, 0)' (1,0, 1)' (0, 1, 1) (1, 1,1)' | (0.000000, 0.000000, 0) (0.707107, 0.707107,0) (-0.707107, 0.707107, 0) (0.000000, 0.000000, I) (0.000000, 1.414214, O) (0.707107, 0.707107, 1)' (-0.707107, 0.707107, 1) 0.000000, 1414214, 1)' | (0.000000, 0.000000, 0.000000) (0.612372, 0.707107, -0.353553)' (-0.612372, 0.707107, 0.353553) (0.500000, 0.000000, 0.866025) (0.000000, 1.414214. 0.000000) (1.112372, 0.707107, 0.512472) (-0.112372, 0.707107, 1.219579) (0.500000, 1.414214, 0.866025)' |

These matrices R, (a), Ry (8), and R, (y) are used to rotate points about the x-, y-, and z-axes through the angles a, B, and y, respectively. The inverses are Rx(-d), Ry (-B), and R¿(-y) and they rotate space about the x-, y-, and z-axes through the angles -a, -B, and -y, respectively. The next example illustrates the situation, and further investigations are left for the reader.

Example 3.10. A unit cube is situated in the first octant with one vertex at the origin. First, rotate the cube through an angle J/4 about the z-axis; then rotate this image through an angle It /6 about the y-axis. Find the images of all eight vertices of the cube.

The first rotation is given by the transformation

<!-- formula-not-decoded -->

Then the second rotation is given by

<!-- formula-not-decoded -->

The composition of the two rotations is

<!-- formula-not-decoded -->

Figure 3.2 (a) The original starting cube. (b) V = R, (7/4)U. Rotation about the z-axis. (c) W = Ry (r/6)V. Rotation about the y-axis.

<!-- image -->

Numerical computations for the coordinates of the vertices of the starting cube are given in Table 3.1 (as positional vectors), and the images of these cubes are shown in Figure 3.2(a) through (c).

## MATLAB

The MATLAB functions det (A) and inv (A) calculate the determinant and inverse (if A is invertible), respectively, of a square matrix A.

cample 3,11. Use MATLAB to solve the linear system in Example 3.6. Use the inver atrix method described in (25

First we verify that A is nonsingular by showing that det (A) # 0 (Theorem 3.4). »A= [0.125 0.200 0.400;0.375 0.500 0.600; 0.500 0.300 0.000]; »det (A)

ans=

-0.0175

Following the reasoning in (25), the solution of AX = B is X= A-B.

&gt;X=iaV(A)*[2.34.82.91»

x=

3.0000

4.0000

3.0000

We can check our solution by verifying that AX = B. &gt;&gt;B=A*X B=

4.8000

2.3000

2.9000

## Exercises for Properties of Vectors and Matrices

The reader is encouraged to carry out the following exercises by hand and with MATLAB.

1. Find AB and BA for the following matrices:

<!-- formula-not-decoded -->

2. Find A B and BA for the following matrices.

<!-- formula-not-decoded -->

3. Let A, B, and C be given by

- (a) Find (AB)C and A(BC).
- (c) Find (A + B)C and AC + BC.
- (b) Find A (B + C) and AB + AC.
- (d) Find (AB) and B'A'.
4. We use the notation A? = AA. Find 42 and B' for the following matrices:

<!-- formula-not-decoded -->

5. Find the determinant of the following matrices, if it exists.

<!-- formula-not-decoded -->

6. Show that Rx (a)Rx(-a) = 1 by direct multiplication of the matrices Rx (a) and R, (-a): (see formula (26)).
7. (a) Show that Rx (a) R, (B) =

<!-- formula-not-decoded -->

(see formulas (26) and (27)).

- (b) Show that R, (8) R. (a) =

<!-- formula-not-decoded -->

8. If A and B are nonsingular N× N matrices and C = AB, show that C-' = B-'A' Hint. Use the associative property of matrix multiplication.
9. Prove statements (13) and (16) of Theorem 3.3.
10. Let A be an M × N matrix and X an N x 1 matrix.
4. (a) How many multiplications are needed to calculate AX?
5. (b) How many additions are needed to calculate AX?
11. Let A be an M × N matrix, and let B and C be N x P matrices. Prove the left distributive law for matrix multiplication: A(B + C) = AB + AC.
12. Let A and B be M × N matrices, and let C be a N x P matrix. Prove the right distributive law for matrix multiplication: (A + B)C = AC + BC.
13. Find XX' and XX, where X=[1 -1 2]. Note. X' is the transpose of X.
14. Let A be a M × N matrix and B a N × P matrix. Prove that (A B) = B'A'. Hint. Let C = AB and show, using the definition of matrix multiplication, that the (i, j )th entry of C'equals the (i, j)th entry of B'A'.
15. Use the result of Exercise 14 and the associative property of matrix multiplication to show that (ABC)' = C'B'A'.

## Algorithms and Programs

The first column of Table 3.1 contains the coordinates of the vertices of a unit cube situated in the first octant with one vertex at the origin. Note that all eight vertices can be stored in a matrix U of dimension 8 × 3, where each row represents the coordinates of one of the vertices. It follows from Exercise 14 that the product of U and the transpose of Rz (7/4) will produce a matrix of dimension 8 × 3 (representing the second column of Table 3.1, where eech row represents the transformation of the corresponding row in U). Combining this idea with Exercise 15, it follows that the coordinates of the vertices of a cube under any number of successive rotations can be represented by a matrix product.

1. A unit cube is situated in the first octant with one vertex at the origin. First, rotate he cube through an angle of 7/6 about the y-axis; then rotate this image through a ngle of t/4 about the z-axis. Find the images of all eight vertices of the startin cube. Compare this result with the result in Example 3.10

Figure 3.3 (a) The original starting cube. (b) V = Ry(Jr/6)U/. Rotation about the y-axis. (c) W = R\_(л/4)V. Rotation about the z-axis.

<!-- image -->

What is different? Explain your answer using the fact that, in general, matrix muttiplication is not commutative. (See Figure 3.3(a) to (c)). Use the plot3 command to plot each of the three cubes.

2. A unit cube is situated in the first octant with one vertex at the origin. First, rotate the cube through an angle of r/12 about the x-axis; then rotate this image through an angle of tt/6 about the z-axis. Find the images of all eight vertices of the starting cube. Use the plot3 command to plot each of the three cubes.
3. The tetrahedron with vertices at (0, 0, 0), (1, 0, 0), (0, 1, O), and (0, 0, 1) is first rotated through an angle of 0.15 radian about the y-axis, then through an angle of - 1.5 radians about the z-axis, and finally through an angle of 2.7 radians about the x-axis. Find the images of all four vertices. Use the plot3 command to plot each of the four images.

## 3.3 Upper-triangular Linear Systems

We will now develop the back-substitution algorithm, which is useful for solving a linear system of equations that has an upper-triangular coefficient matrix. This algorithn will be incorporated in the algorithm for solving a general linear system in Section 3.4

Definition 3.2. An N × N matrix A = [ai) is called upper triangular provided that the elements satisfy aij = 0 whenever i &gt; j. The N × N matrix A = la: ] is called lower triangular provided that aj; = 0 whenever i &lt; j.

We will develop a method for constructing the solution to upper-triangular linea systems of equations and leave the investigation of lower-triangular systems to the reader. If A is an upper-triangular matrix, then AX = B is said to be an upper-

-

triangular system of linear equations and has the form

<!-- formula-not-decoded -->

Theorem 3.5 (Back Substitution). Suppose that AX = B is an upper-triangular system with the form given in (1). If

<!-- formula-not-decoded -->

then there exists a unique solution to (1).

Constructive Proof. The solution is easy to find, The last equation involves only x, so we solve it first:

<!-- formula-not-decoded -->

Now iN is known and it can be used in the next-to-last equation:

<!-- formula-not-decoded -->

Now xN and xN-1 are used to find XN-2:

<!-- formula-not-decoded -->

Once the values *N, XN-1,..., Xk+1 are known, the general step is

<!-- formula-not-decoded -->

The uniqueness of the solution is easy to see. The Nth equation implies that bN/aNN is the only possible value of xy. Then finite induction is used to establish that tN-i, IN-2,..., x1 are unique. .

Example 3.12. Use back substitution to solve the linear system

<!-- formula-not-decoded -->

Solving for x4 in the last equation yields

<!-- formula-not-decoded -->

Using x4 = 2 in the third equation, we obtain

<!-- formula-not-decoded -->

Now x3 = - 1 and x4 = 2 are used to find xz in the second equation:

<!-- formula-not-decoded -->

Finally, xy is obtained using the first equation:

<!-- formula-not-decoded -->

The condition that akk # O is essential because equation (6) involves division by akk. If this requirement is not fulfilled, either no solution exists or infinitely many solutions exist.

Example 3.13. Show that there is no solution to the linear system

<!-- formula-not-decoded -->

Using the last equation in (7), we must have xa = 2, which is substituted into the ccone! and third equations to obtain

<!-- formula-not-decoded -->

The first equation in (8) implies that x3 = 1/7, and the second equation imple: that *3 = - 1. This contradiction leads to the conclusion that there is no soluion to hi lin: ear system (7).

Example 3.14. Show that there are infinitely many solutions to

<!-- formula-not-decoded -->

Using the last equation in (9), we must have 14 = 2, which is substituted into the second and third equations to get x3 = -1, which checks out in both equations. But only two values x3 and x4 have been obtained from the second through fourth equations, and when they are substituted into the first equation of (9), the result is

<!-- formula-not-decoded -->

which has infinitely many solutions; hence (9) has infinitely many solutions. If we choose a value of x, in (10), then the value of x2 is uniquely determined. For example, if we include the equation x 1 = 2 in the system (9), then from (10) we compute x2 = -8.

Theorem 3.4 states that the linear system AX = B, where A is an N × N matrix, has a unique solution if and only if det(4) # 0. The following theorem states that if any entry on the main diagonal of an upper- or lower-triangular matrix is zero then let(A) = O. Thus, by inspecting the coefficient matrices in the previous three exam ples, it is clear that the system in Example 3.12 has a unique solution, and the systems in Examples 3.13 and 3.14 do not have unique solutions. The proof of Theorem 3.6 can be found in most introductory linear algebra textbooks.

Theorem 3.6. If the N × N matrix A = [ail is either upper or lower triangular, then

<!-- formula-not-decoded -->

The value of the determinant for the coefficient matrix in Example 3.12 is det A = 1(-2)(6) (3) = -144. The values of the determinants of the coefficient matrices in Example 3.13 and 3.14 are both 4(0)(6) (3) = 0.

The following program will solve the upper-triangular system (1) by the method of back substitution, provided akk # 0 for k = 1,2,..., N.

¡ Program 3.1 (Back Substitution). To solve the upper-triangular system A.X = B by the method of back substitution. Proceed with the method only if all the diagonal , elements are nonzero. First compute N = ON /aNN and then use the rule

<!-- formula-not-decoded -->

functijop =backsub (A,B)

- B is an 1 x 1 matrix Zoutpit - * 13 the Bozution to the Linear Bystan AX = B

%Input - A is an 1 x 1 upper-triangular nonsingular matrix

Find the dimension of B and initialize |

*=zeros (n, 1) ;

-length (B);

```
Х (п)=В (д) /А(п, [) ; for X=n-1:-1:1 (k) =(B(k)-A(k,k+1:n)*X(k+1:2))/A(k,k); end
```

## Exercises for Upper-triangular Linear Systems

In Exercises 1 through 3, solve the upper-triangular system and find the value of the dere: minant of the coctficient matrix.

<!-- formula-not-decoded -->

4. (a) Consider the two upper-triangular matrices

<!-- formula-not-decoded -->

Show that their product C = AB is also upper triangular.

- (b) Let A and B be two N x N upper-triangular matrices. Show that their produ.: is also upper triangular.
5. Solve the lower-triangular system AX = B and find dell A).
6. Solve the lower-triangular system AX = B and find deltA).

$$2x1 = 6 - x1 + 4x2 = 5 3x;.. 2X2 - x3 = 4 11- 2x2+6x3+3x4=2$$

<!-- formula-not-decoded -->

1. Shov- he 2 aduls or bearions. din. You CaN a the formula - N)/2 inultiplications, and

<!-- formula-not-decoded -->

## Algorithms and Programs

1. Use Program 3.1 to solve the system UX = B where.

<!-- formula-not-decoded -->

and B= [bitliox, and bil = ran(i).

2. Forward-substitation algorithr. A linear system AX = B is called lower triangula" provided that ar = 0 when i &lt; j. Construct a program forsub, analogous to Program 3.1. to solve the following lower-triangular system. Remark. This program will be used in Section 3.5.

<!-- formula-not-decoded -->

3. Use forsub to solve the system EX = B, where

<!-- formula-not-decoded -->

## 3.4 Gaussian Elimination and Pivoting

In this section we develop a scheme for solving a general system AX = B of i equations and N unknowns. The goal is to construct an equivalent upper-triangula system UX = Y that can be solved by the method of Section 3.3.

Two linear systems of dimension N × N are said to be equivalent provided that their solution sets are the same. Theorems from linear algebra show that when certain transformations are applied to a given system the solution sets do not change.

Theorem 3.7 (Elementary Transformations). The following operations applied to a linear system yield an equivalent system:

- (1) Interchanges: The order of two equations can be changed.

- (2) Scaling: Multiplying an equation by a nonzero constant.

- (3) Replacement: An equation can be replaced by the sum of itself and a nonzero multiple of any other equation.

It is common to use (3) by replacing an equation with the difference of that equation and a multiple of another equation. These concepts are illustrated in the next example.

Example 3.15. Find the parabola y = A + Bx + Cx? that passes through the three points (1, 1), (2, - 1), and (3, I).

For each point we obtain an equation relating the value of x to the value of y. The result is the linear system

<!-- formula-not-decoded -->

The variable A is eliminated from the second and third equations by subtracting the first equation from them. This is an application of the replacement transformation (3), and the resulting equivalent linear system is

<!-- formula-not-decoded -->

The variable B is eliminated from the third equation in (5) by subtracting from it two times the second equation. We arrive at the equivalent upper-triangular system:

<!-- formula-not-decoded -->

The back-substitution algorithm is now used to find the coefficients C = 4/2 = 2, B = -8, and A = 1 - (-8) - 2 = 7, and the equation of the parabola : y=7-8x +2x2.

It is efficient to store all the coefficients of the linear system AX = B in an array of dimension N × (N + 1). The coefficients of B are stored in column N + 1 of thi array (i.e., axN +1 = bx). Each row contains all the coefficients necessary to represent an equation in the linear system. The augmented matrix is denoted [A|B] and thi linear system is represented as follows:

<!-- formula-not-decoded -->

The system AX = B, with augmented matrix given in (7), can be solved by performing row operations on the augmented matrix [A|B]. The variables xx are placeholders for the coefficients and can be omitted until the end of the calculation.

Theorem 3.8 (Elementary Row Operations). The following operations applied to the augmented matrix (7) yield an equivalent linear system.

- (8) Interchanges: The order of two rows can be changed.

- (9) Scaling: Multiplying a row by a nonzero constant.

- (10) Replacement; The row can be replaced by the sum of that row and a nonzero multiple of any other row; that is:

row, = row, -mrp X rowp.

mutie of another use (10) by replacing a row with the difference of that row and a

Definition 3.3 (Pivot). The number arr in the coefficient matrix A that is used to chininto is wed the pit row. 2....N, is called the rth pivalat element, and

The following example illustrates how to use the operations in Theorem 3.8 to obtain an equivalent upper-triangular system U = Y from a linear susten is to where A is an N× N matrix.

Example 3.16. Express the following system in augmented matrix form and find an equivalent upper-triangular system and the solution.

<!-- formula-not-decoded -->

## The augmented matrix is

<!-- formula-not-decoded -->

The first row is used to eliminate elements in the first column below the diagonal We refer to the first row as the pivotal row and the element all = 1 is called the pivotal clement. The values mx1 are the multiples of row 1 that are to be subtracted from row k for k = 2. 3. 4. The result after elimination is

<!-- formula-not-decoded -->

The second row is used to eliminate elements in the second column that lie below the diagonal. The second row is the pivotal row and the values mk2 are the multiples of row 2 that are to be subtracted from row k fork = 3, 4. The result after elimination is

<!-- formula-not-decoded -->

Finally, the multiple m43 = -I.9 of the third row is subtracted from the fourth ron, and the result is the upper-triangular system

<!-- formula-not-decoded -->

The back-substitution algorithm can be used to solve (11), and we get

<!-- formula-not-decoded -->

The process described above is called Gaussian elimination and must be modified so that it can be used in most circumstances. If akk = 0, row k cannot be used to eliminate the elements in column k, and row k must be interchanged with some row below the diagonal to obtain a nonzero pivot element. If this cannot be done, then the coefficient matrix of the system of linear equations is nonsingular, and the system does not have a unique solution.

Theorem 3.9 (Gaussian Elimination with Back Substitution). If A is an N × N nonsingular matrix, then there exists a system U X = Y, equivalent to AX = B, where U is an upper-triangular matrix with ukk # O. After U and Y are constructed, back substitution can be used to solve UX = Y for X.

Proof. We will use the augmented matrix with B stored in column N + 1:

<!-- formula-not-decoded -->

Then we will construct an equivalent upper-triangular system UX = Y:

<!-- formula-not-decoded -->

Step 1. Store the coefficients in the augmented matrix. The superscript on are means that this is the first time that a number is stored in location (r, c):

<!-- formula-not-decoded -->

Step 2. If necessary, switch rows so that a!!' # O; then eliminate x, in rows 2 tbrough N. In this process, my is the multiple of row 1 that is subtracted from row r.

<!-- formula-not-decoded -->

The new elements are written af? to indicate that this is the second time that a number has been stored in the matrix at location (r, c). The result after step 2 is

<!-- formula-not-decoded -->

Step 3. If necessary, switch the second row with some row below it so that a22) # O; then eliminate x2 in rows 3 through N. In this process, mrz is the multiple of row 2 that is subtracted from row r.

<!-- formula-not-decoded -->

"he new elements are written are to indicate that this is the third time that a num er has been stored in the matrix at location (r, c). The result after step 3 i

<!-- formula-not-decoded -->

Step p + 1. This is the general step. If necessary, switch row p with some row beneath it so that app # O; then eliminate x, in rows p + 1 through N. Here mrp is the multiple of row p that is subtracted from row r.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

The final result after xN-1 has been eliminated from row N is

<!-- formula-not-decoded -->

The upper-triangularization process is now complete.

Since A is nonsingular, when row operations are performed the successive matrices are also nonsingular. This guarantees that ack) # O for all k in the construction process. Hence back substitution can be used to solve U X = Y for X, and the theorem is prove.

## Pivoting to Avoid alp = 0

If all' = 0, row p cannot be used to eliminate the elements in column p below the main diagonal. It is necessary to find row k, where akp # O and k &gt; p, and then interchange row p and row k so that a nonzero pivot element is obtained. This process is called pivoting, and the criterion for deciding which row to choose is called a pivoting strategy. The trivial pivoting strategy is as follows. If app # 0, do not switch rows. If app = 0, locate the first row below p in which a(p) # O and switch rows k and p. This will result in a new element afp + 0, which is a nonzero pivot element.

## Pivoting to Reduce Error

because the computer uses fixed-precision arithmetic, it is possible that a small erro vill be introduced each time that an arithmetic operation is performed. The followin example illustrates how the use of the trivial pivoting strategy in Gaussian elimination can lead to significant error in the solution of a linear system of equations.

Example 3.17. The values xy = x2 = 1.000 are the solutions to

<!-- formula-not-decoded -->

Use four-digit arithmetic (see Exercises 6 and 7 in Section 1.3) and Gaussian elimination with trivial pivoting to find a computed approximate solution to the system.

The multiple m21 = 24.14/1.133 = 21.31 of row 1 is to be subtracted from row 2 to obtain the upper-triangular system. Using four digits in the calculations, we obtain the new coefficients

<!-- formula-not-decoded -->

The computed upper-triangular system is

<!-- formula-not-decoded -->

Back substitution is used to compute x2 = - 113.8/(-113.7) = 1.001, and x1 = (6.4145.281(1.001))/(1.133) = (6.414-5.286)/(1.133) = 0.9956.

The error in the solution of the linear system (12) is due to the magnitude of the multiplier m2i = 21.31. In the next example the magnitude of the multiplier mzı is reduced by first interchanging the first and second equations in the linear system (12) and then using the trivial pivoting strategy in Gaussian elimination to solve the system.

Example 3.18. Use four-digit arithmetic and Gaussian elimination with trivial pivoting to solve the linear system

<!-- formula-not-decoded -->

This time mz1 = 1.133/24.14 = 0.04693 is the multiple of row 1 that is to be subtracted from row 2. The new coefficients are

<!-- formula-not-decoded -->

The computed upper-trianguiar system is

<!-- formula-not-decoded -->

Back substitution is used to compute xz = 5.338/5.338 = 1.000, and x1 = (22.93 + 1.210(1.000))/(24.14) = 1.000.

The purpose of a pivoting strategy is to move the entry of greatest magnitude t the main diagonal and then use it to eliminate the remaining entries in the column. I magnitude of all the elements in column p that lie on or below the main diagona Locate row k in which the element that has the largest absolute value lies, that is

<!-- formula-not-decoded -->

the same as those in the original coefficient matrix A. Usually, the choice of the larger pivot element in partial pivoting will result in a smaller error being propagated

In Section 3.5 we will find that it takes a total of (4N3 + 9N? - 7N) /6 arithmetic operations to solve an N × N system. When N = 20, the total number of arithmetic operations that. must be performed is 5910, and the propagation of error in the computations could result in an erroneous answer. The technique of scaled partial pivoting or equilibrating can be used to further reduce the effect of error propagation. In scaled partial pivoting we search all the elements in column p that lie on or below the main diagonal for the one that is largest relative to the entries in its row. First search rows p through N for the largest element in magnitude in each row, say sr:

<!-- formula-not-decoded -->

The pivotal row k is determined by finding

<!-- formula-not-decoded -->

Now interchange row p and k, unless p = k. Again, this pivoting process is designed to keep the relative magnitudes of the elements in the matrix U in Theorem 3.9 the same as those in the original coefficient matrix A.

## Ill conditioning

A matrix A is called ill conditioned if there exists a matrix B for which small perturbations in the coefficients of A or B will produce large changes in X = A-'B. The system AX = B is said to be ill conditioned when 4 is ill conditioned. In this case, numerical methods for computing an approximate solution are prone to have more error.

One circumstance involving ill conditioning occurs when A is "nearly singular" and the determinant of A is close to zero. Ill conditioning can also occur in systems

<!-- image -->

of two equations when two lines are nearly parallel (or in three equations when three planes are nearly parallel). A consequence of ill conditioning is that substitution of erroneous values may appear to be genuine solutions. For example, consider the two equations

<!-- formula-not-decoded -->

Substitution of xo = 1.00 and yo = 0.48 into these equations "almost produces zeros":

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Here the discrepancy from 0 is only £0.04. However, the true solution to this linear system is x = 0.8 and y = 0.6, so the errors in the approximate solution are *-x0=0.80-1.00 = -0.20 and y - Yo = 0.60 - 0.48 = 0.12. Thus, merely sub stituting values into a set of equations is not a reliable test for accuracy. The rhombusshaped region R in Figure 3.4 represents a set where both equations in (15) are "almost satisfied":

<!-- formula-not-decoded -->

There are points in R that are far away from the solution point (0.8, 0.6) and yet produce small values when substituted into the equations in (15). If it is suspected that a lines system is ill conditioned, computations should be carried out in multipleprecision .i.hmetic. The interested reader should research the topic of condition number of a matrix to get more information on this phenomenon.

Ill conditioning has more drastic consequences when several equations are in volved. Consider the problem of finding the cubic polynomial y = C1x3 + c2x? + c3* + C4 that passes through the four points (2, 8), (3, 27), (4, 64), and (5, 125) (clearly.

y = x3 is the desired cubic polynomial). In Chapter 5 we will introduce the method of least squares. Applying the method of least squares to find the coefficients requires that the following linear system be solved:

<!-- formula-not-decoded -->

A computer that carried nine digits of precision was used to compute the coefficients and obtained

<!-- formula-not-decoded -->

Although this computation is close to the true solution, c1 = l and c2 = C3 = C4 = 0, 1 shows how easy it is for error to creep into the solution. Furthermore, suppose that th coefficient all = 20,514 in the upper-left corner of the coefficient matrix is changed to the value 20,515 and the perturbed system is solved. Values obtained with the same

<!-- formula-not-decoded -->

which is a worthless answer. Ill conditioning is not easy to detect. If the system is solved a second time with slightly perturbed coefficients and an answer that differs significantly from the first one is discovered, then it is realized that ill conditioning is present. Sensitivity analysis is a topic normally introduced in advanced numerical analysis texts.

## MATLAB

In Program 3.2 the MATLAB statement [A B] is used to construct the augmented matrix for the linear system AX = B, and the max command is used to determine the pivot element in partial pivoting. Once the equivalent triangulated matrix [U|Y] is obtained it is separated into U and Y, and Program 3.1 is used to carry out back substitution (backsub (U, Y)). The use of these commands and processes is illustrated in the following example.

Example 3.19. (a) Use MATLAB to construct the augmented matrix for the linear system in Example 3.16; (b) use the max command to find the element of greatest magnitude in the first column of the coefficient matrix A; and (c) break the augmented matrix in (11) into the coefficient matrix U and constant matrix Y of the upper-triangular system UX = Y. (a)

&gt;&gt; A=[1 2 1 4;2 O 4 3;4 2 2 1;-3 1 3 2];

&gt;&gt; B= [13 28 20 6]';

&gt;&gt; Aug= [A B]

```
Aug= 1 2 1 4 13 204 3 28 4 2 2 1 20 -3 1 3 2 6 (b) In the following MATLAB display, a is the element of greatest magnitude in the lir column of A and j is the row number. »[a, j] max {abs (A (1: 4,1))} a= 4 j= 3 > Augup=[1 2 1 4 13;0 - 4 2 - 5 2;0 0 -5 -7.5 -35;0 0 0 -9 -18]; 1.0000 2.0000 1.0000 4.0000 -4.0000 2.0000-5.0000 -5.0000 - 7.5000 -9.0000 13 2 -35 -18
```

```
(c) Let Augup = [U|Y] be the upper-triangular matrix in (11). » U=Augup (1:4,1:4) >> Y=Augup (1:4,5) Y= Program 3.2 (Upper Triangularization Followed by Back Substitution). To onstruct the solution to AX = B, by first reducing the augmented matrix [A|B] pper-triangular form and then performing back substitutio function X = uptrbk (A,B)
```

```
%Input - A is an N x N nonsingular matrix - B is an N x 1 matrix %Output - X is an N x 1 matrix containing the solution to AX=B. Initialize X and the temporary storage matrix C [N N]=size (A) ; X=zeros (N,1) ; C=zeros (1, N+1) ; %Form the augmented matrix: Aug= [A|B] Aug= [A B] ;
```

```
for p=1 :N-1 %Partial pivoting for colunn p [Y, j]-max (abs (Aug(p:N,p))) ; %Interchange Iow p and j ug(p,:)=Aug (j+p-1,:) ug(j+p-1, :) =c if Aug (p,p) ==0 'A was singular. No unique solution' break %Elimination process for column p fOI K=p+1: N m=Aug(k,p) /Aug(p.p) ; Aug(k, p: N+1) =Aug(k, p: Nt1)-m*Aug(p,p:N+1) ; end end %Back Substitution on [U|Y] using Program 3.1 X=backsub (Aug(1: N, 1:N), Aug(1:N,N+1)) ;
```

## Exercises for Gaussian Elimination and Pivoting

In Exercises 1 through 4 show that AX = B is equivalent to the upper-triangular system UX = Y and find the solution.

```
1. 2x1+442-673 = -4 x1+5x2 + 3x3 = 10 x1+3×2+2x3 = 2. *1+ x2+6x3 = 7 -x1+2x2+9x3= 2 x1-2x2+3x3= 10 3. 2x1-2x2+5x3= 6 2x1 + 3x2 + x3 = 13 =11+4x2-4x3= 3 4-5x1+2x2-13=-1 *1 + 0x2 + 3x3= 3x1 + x2 + 6x3 = 17 2x1+4x2 - 6x3=-4 3x2 + 6x3 = 12 3x3 = 3 *1+x2t 6x3= 7 3x2+15x3= 9 12x3= 12 2x1-242 + 5x3= 5x2 - 4x3 = 0.9x3 = 1.8 -5x1+2x2 - x3=-1 0.4x2 + 2.8x3 = 4.8 -10x3 = -10
```

5. Find the parabola y = A + Bx + C*? that passes through (1, 4), (2, 7), and (3, 14).

6. Find the parabola y = A + Bx + Cx? that passes through (1, 6), (2, 5), and (3, 2).
7. Find the cubicy = A + Bx + Cx? + D*' that passes through (0, 0), (1, 1), (2,2). and (3, 2).

In Exercises 8 through 10, show that AX = B is equivalent to the upper-triangular system UX = Y and find the solution.

8.471 + 8x2 + 4x3 + 0x4=

x1+5xz+4x3-3x4= -4

x1+4x2+7x3+2x4= 10

x1+322 + 0x3- 2x4=

9.2x1+4x2-4x3+0x4=

x1 + 572-523-374=

8

-4

12

18

2x1 + 3x2 + x3 + 3x4 =

x1+472-2x3+2X4=

10. x1 + 2x2 + Ox3 - x4 =

2x1+3x2 - 73+ 0X4=

9

0x1 +472+273-574=26

511+512+243-474=32

4x1 + 8x2 + 4x3 + 0x4 = 8

3821373-384=-6

4x3+ 4x4 = 12

XA = 2

2x1+ 4X2- 4x3 + 0x4 = 12

3х2 - 3х3 - 3х4 = 12

4x3 + 2x4=

3х4 = -6

x1+2x2+0x3-x4= 9

-72-x3+244=-9

- 2x3 + 3X4=-10

1.5x4 = -3

11. Find the solution to the following linear system.
12. Find the solution to the following linear system.
13. The Rockmore Corp. is considering the purchase of a new computer and will choose either the DoGood 174 or the MightDo 11. They test both computers' ability to solve the linear system

$$x1+2x2 = 7 211 + 382-13 = 9 4x2 + 2x3+ 3x4=10 283-474 = 12$$

$$*I+ x2 = 5 2x1- x2+5x3 = -9 3x2 - 4x3 + 2x4 = 19 2x3 + 6x4 = 2$$

<!-- formula-not-decoded -->

The DoGood 174 computer gives x = -0.11 and y = 0.45, and its check for accuracy is found by substitution:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

The MightDo 11 computer gives x = -0.99 and y = 1.01, and its check for accuracy is found by substitution:

<!-- formula-not-decoded -->

Which computer gave the better answer? Why?

14. Solve the following linear systems using (i) Gaussian elimination with partial pivoting, and (ii) Gaussian elimination with scaled partial pivoting
2. (a) 2x:- 3x2+ 100x3=1

x=t 10x2-0.001x3 = 0

3x1- 100x2 + 0.01x3 = 0

xI + 20x2- x3 + 0.001x4 = 0

2x1 - 5x2 + 30x3 - 0.174 = 1

5x1+

x2-100x3-

10x4 = 0

2x1 - 100x2- x3+

*4 = 0

15. The Hilbert matrix is a classical ill-conditioned matrix and small changes in its coef ficients will produce a large change in the solution to the perturbed system.
2. (a) Find the exact solution of AX = B (leave all numbers as fractions and do exact arithmetic) using the Hilbert matrix of dimension 4 × 4:

<!-- formula-not-decoded -->

- (b) Now solve AX = B using four-digit rounding arithmetic:

<!-- formula-not-decoded -->

Note. The coefficient matrix in part (b), is an approximation to the coefficient matrix in part (a).

(b)

## Algorithms and Programs

1. Many applications involve matrices with many zeros. Of practical importance are tridiagonal systems (see Exercises 11 and 12) of the form

<!-- formula-not-decoded -->

:

<!-- formula-not-decoded -->

onstruct a program that will solve a tridiagonal system. You may assume that ro nterchanges are not needed and that row k can be used to eliminate x in row * + 1

- same graph. Explain any discrepancies in your graph.
3. Disc Pram 3 sOlve the near sybe = 1 and Bi where i or and Use N = 3, 7, and 11. The exact solution is X = [1 1 ... 1 1]'. Explain any deviations from the exact solution.
4. Construct a program that changes the pivoting strategy in Program 3.2 to scaled partial pivoting.
5. Use your scaled partial pivoting program from Problem 4 to solve the system given in Problem 3 for N = 11. Explain any improvements in the solutions.
6. Modify Program 3.2 so that it will efficiently solve M linear systems with the same coefficient matrix A but different column matrices B. The M linear systems look like

<!-- formula-not-decoded -->

7. The following discussion is presented for matrices of dimension 3 × 3, but the concepts apply to matrices of dimension N × N. If A is nonsingular, then A-' exists and = 1. Let C1, C2, and C3 be the columns of A-' and Er, E2, and E3 be the columns of 1. The equation AA-' = I can be represented as

<!-- formula-not-decoded -->

This matrix product is equivalent to the three linear systems

<!-- formula-not-decoded -->

hus finding A-- is equivalent to solving the three linear systen sing Program 3.2 or your program from Problem 6, find the inverse of each of t following matrices. Check your answer by computing the product AA and also by using the command inv (A). Explain any differences.

<!-- formula-not-decoded -->

## 3.5 Triangular Factorization

In Section 3.3 we saw how easy it is to solve an upper-triangular system. Now we introduce the concept of factorization of a given matrix A into the product of a lowertriangular matrix L that has I's along the main diagonal and an upper-triangular matrix U with nonzero diagonal elements. For ease of notation we illustrate the concepts with matrices of dimension 4 × 4, but they apply to an arbitrary system of dimension N X N.

Be express as the promi la or an a man a fact tapo aig lar

<!-- formula-not-decoded -->

In matrix form, this is written as

<!-- formula-not-decoded -->

The condition that A is nonsingular implies that ukk # 0 for all k. The notation for the entries in L is mi, and the reason for the choice of my: instead of I,; will be pointed out soon.

## Solution of a Linear System

Suppose that the coefficient matrix A for the linear system AX = B has a triangular factorization (1); then the solution to

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

can be obtained by defining Y = UX and then solving two systems:

<!-- formula-not-decoded -->

In equation form, we must first solve the lower-triangular system

<!-- formula-not-decoded -->

to obtain y1, y2, y3, and y4 and use them in solving the upper-triangular system

<!-- formula-not-decoded -->

Example 3.20. Solve

<!-- formula-not-decoded -->

Use the triangular factorization method and the fact that

<!-- formula-not-decoded -->

Compute the values y1 = 21, y2 = 52 - 2(21) = 10, 3 = 79 - 3(21) - 10 = 6, and y4 = 82-4(21) - 10 - 2(6) = -24, or Y = [21 10 - 24]'. Next write the system UX = Y:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

-

Now use back substitution and compute the solution 14 = -24/(-6) = 4, x3 = (6 3(4))/(-2) =3,x2 = (10- 2(4) +2(3))/4=2, and x1 = 21-4-413)-212) =1, or x=[1 2 3 4].

## Triangular Factorization

We now discuss how to obtain the triangular factorization. If row interchanges are not ecess ry when using Gausian elimination, the mutipliers mi, are the subdiagonal

Example 3.21. Use Gaussian elimination to construct the triangular factorization of the matrix

<!-- formula-not-decoded -->

The matrix L will be constructed from an identity matrix placed at the left. For each row operation used to construct the upper-triangular matrix, the multipliers mij will be put in their proper places at the left. Start with

<!-- formula-not-decoded -->

Row 1 is used to eliminate the elements of A in column 1 below all. The multiples m2ı = -0.5 and m31 = 0.25 of row 1 are subtracted from rows 2 and 3, respectively. These multipliers are put in the matrix at the left and the result is

<!-- formula-not-decoded -->

Row 2 is used to eliminate the elements of A in column 2 below a22. The multiple m32 = -0.5 of the second row is subtracted from row 3, and the multiplier is entered in the matrix at the left and we have the desired triangular factorization of A.

<!-- formula-not-decoded -->

Theorem 3.10 (Direct Factorization A = LU. No Row Interchanges). Suppose that Gaussian elimination, without row interchanges, can be successfully performed to solve the general linear system AX = B. Then the matrix A can be factored as the product of a lower-triangular matrix L and an upper-triangular matrix U:

Furthermore, L can be constructed to have I's on its diagonal and U will have nonzero diagonal elements. After finding L and U, the solution X is computed in two steps:

1. Solve LU = B for Y using forward substitution.
2. Solve UX = Y for X using back substitution.

Proof. We will show that, when the Gaussian elimination process is followed and B is stored in column N + 1 of the augmented matrix, the result after the upperriangularization step is the equivalent upper-triangular system U X = Y. The matrice , U, B, and Y will have the for

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Remark. To find just L and U, the (N + I)st column is not needed

- Step 1. Store the coefficients in the augmented matrix. The superscript on ar! means that this is the first time that a number is stored in location (r, c).

<!-- formula-not-decoded -->

Step 2. Eliminate xy in rows 2 through N and store the multiplier mri, used to eliminate xi in row r, in the matrix at location (r, 1).

<!-- formula-not-decoded -->

umber have sand are meat indie a the esthe econd in it a

<!-- formula-not-decoded -->

Step 3. Eliminate x2 in rows 3 through N and store the multiplier mr2, used to eliminate xz in row r, in the matrix at location (r, 2).

<!-- formula-not-decoded -->

The new elements are written af? to indicate that this is the third time that a numher has been stored in the matrix at the location (r. c).

<!-- formula-not-decoded -->

Step p + 1. This is the general step. Eliminate xp in rows p + 1 through Nand store the multipliers at the location (r, p).

<!-- formula-not-decoded -->

The final result after x-, has been eliminated form row N is

<!-- formula-not-decoded -->

he upper-triangular process is now complete. Notice that one array is used to stor he elements of both L and U. The I's of L are not stored, nor are the O's of L an U that lie above and below the diagonal, respectively. Only the essential coefficients needed to reconstruct L and U are stored!

We must now verify that the product LU = A. Suppose that D = LU and consider the case when r ≤ c. Then dre is

<!-- formula-not-decoded -->

Using the replacement equations in steps 1 through p + 1 = r, we obtain the following substitutions:

<!-- formula-not-decoded -->

When the substitutions in (10) are used in (9), the result is

The other case, r » c, is similar to prove.

•

## Computational Complexity

angular factorization methods. We can count the operations if we look at the first N columns of the augmented matrix in Theorem 3.10. The outer loop of step p + 1 requires N - p = N - (p + 1) + 1 divisions to compute the multipliers mrp. Inside the loops, but for the first N columns only, a total of (N - p)(N - p) multiplications an he same number of subtractions are required to compute the new row elements a p+1

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

To establish (11), we use the summation formulas

<!-- formula-not-decoded -->

Veing the change of variables k = N - p, we rewrite (11) as

<!-- formula-not-decoded -->

Oncb/the triangular factorization A = LU has been obtained, the solution to the lower-triangular system LY = B will require 0 + 1+...+ + N- 1 = (Nº.\_ N)/2 multiplications and subtractions; no divisions are required because the diagonal elements of L are I's. Then the solution of the upper-triangular system UX = Y requires 1+2+... +N= (Nº + N)/2 multiplications and divisions and (Nº - N)/2 sub. tractions. Therefore, finding the solution to LUX = B requires

N° multiplications and divisions, and N° - N subtractions.

We see that the bulk of the calculations lies in the triangularization portion of the solution. If the linear system is to be solved many times, with the same coefficient system is solved, the two methods are the same, except that the triangular factorization method stores the multipliers.

## Permutation Matrices

The A = LU factorization in Theorem 3.10 assumes that there are no row interchanges. It is possible that a nonsingular matrix A cannot be directly factored as A = LU.

Example 3.22. Show that the following matrix cannot be directly factored as A = LU:

<!-- formula-not-decoded -->

Suppose that A has a direct factorization LU; then

<!-- formula-not-decoded -->

The matrices L and U on the right-hand side of (13) can be multiplied and each element of the product compared with the corresponding element of the matrix A. In the first column, 1 = lull, then 4 = m21411 = m21, and finally - 2 = m3|411 = m31. In the second column, 2 = 1u12, then 8 = m21412 = (4)(2) + 422 implies that 422 = 0, and finally 331412+m3242= (2)(2)+m = -4, which is a contradiction. Therefore. A does not have a LU factorization.

A permutation of the first N positive integers 1, 2, ..., N is an arrangement kj, kz, for i = 1,2, ..., N, are used in the next definition.

Definition 3.5. An N × N permutation matrix P is a matrix with precisely one entry whose value is 1 in each column and row, and all of whose other entries are 0. The rows of P are a permutation of the rows of the identity matrix and can be written as

<!-- formula-not-decoded -->

The elements of P = [pi] have the form

<!-- formula-not-decoded -->

For example, the following 4 × 4 matrix is a permutation matrix,

<!-- formula-not-decoded -->

Theorem 3.11. Suppose that P = [E! E, he reduct PA is a nose matix whose rows consist fine rosa per ration matis the order rowk, A, rowky A,... rOWN A.

ken A 23 at be romania le or of range a he are roy, 1. rOW, A, rOW&amp; A, rOW3 A.

Computing the product, we have

<!-- formula-not-decoded -->

Theorem 3.12. If P is a permutation matrix, then it is nonsingular and P-l = P'.

Theorem 3.13. If A is a nonsingular matrix, then there exists a permutation matrix P so that P A has a triangular factorization

<!-- formula-not-decoded -->

The proofs can be found in advanced linear algebra texts.

<!-- formula-not-decoded -->

El. Comput-

Now Gaussian elimination without row interchanges can be used:

<!-- formula-not-decoded -->

After xz has been eliminated from column 2, row 3, we have

<!-- formula-not-decoded -->

## Extending the Gaussian Elimination Process

The following theorem is an extension of Theorem 3.10, which includes the cases when row interchanges are required. Thus triangular factorization can be used to find the solution to any linear system AX = B , where A is nonsingular.

<!-- formula-not-decoded -->

Furthermore, L can be constructed to have I's on its main diagonal and U will huri nonzero diagonal elements. The solution X is found in four steps:

1. Construct the matrices L, U, and P.
2. Compute the column vector P B.
3. Solve LY = PB for Y using forward substitution.
4. Solve UX = Y for X using back substitution.

Remark. Suppose that AX = B is to be solved for a fixed matrix A and several differ ent column matrices B. Then step 1 is performed only once and steps 2 through 4 ar: ised to find the solution X that corresponds to B. Steps 2 through 4 are a computatio lly efficient way to construct the solution X and require ON 3) operations instead .. the O(N3) operations required by Gaussian elimination.

## MATLAB

The MATLAB command [L, U, P]=Lu(A) creates the lower-triangular matrix L, the upper-triangular matrix U (from the triangular factorization of A), and the permutation matrix P from Theorem 3.14.

Example 3.25. Use the MATLAB command [L, U, P]=lu(A) on the matrix A in Example 3.22. Verify that A = P-'AU (equivalent to showing that PA = LU).

```
>A= [1 2 6 ;48-1;-23 -5]; > [LU, P]=1u (A) L= 1.0000 0 10.5000 1.0000° 0.2500 0 1.0000 U= 7. 000045000 6.2500 po 010 10! ›xinv (P)*L*U 1 26 4 8-1 -235
```

As previously indicated the triangular factorization method is often chosen over the to obtain P from the identity matrix I. Since U is an upper-triangular matrix, we know that the determinant of U is just the product of the elements on its main diagonal (Theorem 3.6). The reader should verify in Example 3.25 that; det(A) = 175 = (-1)(175) = (- 1) det(U).

The following program implements the process described in the proof of Theo rem 3.10. It is an extension of Program 3.2 and uses partial pivoting. The interchanging of rows due to partial pivoting is recorded in the matrix R. The matrix R is then used in the forward substitution step to find the matrix Y.

## Program 3.3 (PA = LU: Factorization with Pivoting). To construct the solu| tion to the linear system AX = B, where A is a nonsingular matrix.

```
function X = lufact (A,B) %Input - A is an N x N matrix % - B is an N x 1 matrix %Output - X is an N x 1 matrix containing the solution to AX = B. Initialize X, Y, the temporary storage matrix C, and the row % permutation information matrix R [N, N] = size (A); X=zeros (N,1); Y=zeros (N, 1); C=zeros (1,N) ; R=1: N; for p=1: N-1 %Find the pivot row for column p [max1, j]=max (abs (A(p:N,p))) ; %Interchange row p and j C=A (p, :) ; A (p,:) =A (j+p-1,:); A (j+p-1, :) =C; d=R(p); R (p) =R (j+p-1) ; R (j+p-1) =d; if A(p,p) ==0 'A is singular. No unique solution' break end %Calculate multiplier and place in subdiagonal portion of A fOI K=p+1:N mult=A(k,p)/A(p,p); A (k,p) = mult; A(k, p+1:N)=A(k, p+1: N)-mult*A(p,p+1:N); end end %Solve for Y Y (1) = B(R (1)) ; foI K=2: N Y(k) = BR(k))-A(k,1:K-1)*Y(1:k-1); end %Solve for X (N) = Y (N) /A(N, N) ;
```

- ..

```
fOI K=N-1:-1:1 (K)=(Y(k)-A(k,K+1:N)*X(K+1:N))/A(k, k); end
```

## Exercises for Triangular Factorization

1. Solve LY = B, UX = Y, and verify that B = AX for (a) B= [-4 10 5] and (b)B = (20 49 32]', where A = LU is Г24 -6 Г1 15 13 1/2 -67 2] 11/2 1/3 11 0 2. Solve LY = B, UX = Y, and verify that B = AX for (a) B = [7 ≥ 10]' and (b) B= [23 35 7]'. where A = LU is 1 6" 2 9 L 1 -2 3] 3. Find the triangular factorization A = LU for the matrices -5 2 -17 · |· 0 (a) (b) 6 4. Find the triangular factorization A = LU for the matrices (a) - N 2 -2 5 -2 (b) 4 5 -2 5. Solve LY = B, UX = Y, and verify that B = AX for (a) B = [8 -4 10-+ and (b) B = [28 13 23 A], where A = LU is 4 8 4 154-3 1 3 1 4 7 130-21 6. Find the triangular factorization A = LU for the matrix 4]
7. Establish the formula in (12).

<!-- formula-not-decoded -->

- Show that a triangular factorization is unique in the foilowing sense: If A is nonsin ular and L, 01 = A = L202, then Ly = L2 and 01 = 0,
9. Prove the case r » c at the end of Theorem 3.10.
10. (a) Verify Theorem 3.12 by showing that Pp' = I = P'P for the permutation matrix

<!-- formula-not-decoded -->

- (b) Prove Theorem 3.12. Hint. Use the definition of matrix multiplication and the fact that each row and column of P and P' contains exactly one 1.
11. Prove that the inverse of a nonsingular N × N upper-triangular matrix is an uppertriangular matrix.

## Algorithms and Programs

1. Use Program 3.3 to solve the system AX = B, where

<!-- formula-not-decoded -->

Use the [L, U,P] =1u (A) command in MATLAB to check your answer.

- and B = [bijINx1, where by = N and bil = iN-2/(i - 1) fori ≥ 2. Use N = 3, 7, and 11. The exact solution is X = [1 1 ... 1 1]. Explain any deviations from the exact solution.
3. Modify Program 3.3 so that it will compute A ' by repeatedly solving N linear systems

<!-- formula-not-decoded -->

Then and

<!-- formula-not-decoded -->

Make sure that you compute the LU factorization only once!

Figure 3.5 The electrical network for Exercise 4.

<!-- image -->

4. Kirchoff's voltage law says that the sum of the voltage drops around any closed path in the network in a given direction is zero. When this principle is applied to the circuit shown in Figure 3.5, we obtain the following linear system of equations:

<!-- formula-not-decoded -->

Use Program 3.3 to solve for the current I1, 12, and I 3 if

- (b) RI = 1, Rz = 0.75, R3 = 1, Ra = 2, Rs = 1, Ro = 4, and E1 = 12, E2 = 21.5
- (a) R, = 1, R2 = 1, R3 = 2, RA = 1, Rs = 2, R6 = 4, and E1 = 23, Ez = 29
- (c) RI = 1, Rz = 2, R3 = 4, R4 = 3, Rs = 1, Ro = 5, and E1 = 41, Ez = 38
5. In calculus the following integral would be found by the technique of partial fractions:

<!-- formula-not-decoded -->

This would require finding the coefficients Ai, for i = 1,2, ..., 6, in the expression

<!-- formula-not-decoded -->

Use Program 3.3 to find the partial fraction coefficients.

- G. Use Program 3.3 to solve the linear system AX = B, where A is generated using the MATLAB command A-rand (10, 10) and B=[1 2 3 ... 10]'. Remember to verify that A is nonsingular (det (A) # O) before using Program 3.3. Check the accuracy of your answer by forming the matrix difference AX - B and examining how close the elements are to zero (an accurate answer would produce

ommand A=rand (20,20) and B= [1 2 3 .. ferences in the accuracy of Program 3.3 on these two systems.

- . In (8) of Section 3.1 we defined the concept of linear combination in N-dimension: pace. For example, the vector (4, - 3), which is equivalent to the matrix [4 - 3 could be written as a linear combination of [1 Oj' and [O I]':

Use Program 3.3 to show that the matrix [1 3 5 7 9]' can be written as a linea combination of

<!-- formula-not-decoded -->

Explain why any matrix [x1 x2 x3 *A xs] can be written as a linear combination of these matrices.

## 3.6 Iterative Methods for Linear Systems

The goal of this chapter is to extend some of the iterative methods introduced in Chapter 2 to higher dimensions. We consider an extension of fixed-point iteration that ap plies to systems of linear equations.

## Jacobi Iteration

Example 3.26. Consider the system of equations

<!-- formula-not-decoded -->

These equations can be written in the form

<!-- formula-not-decoded -->

Table 3.2 Convergent Jacobi Iteration for the Linear System (1)

|                                                                     | Ук                                                             |                                                          |
|---------------------------------------------------------------------|----------------------------------------------------------------|----------------------------------------------------------|
| 1.0 1.75 1.84375 1.9625 1.99062500 1.99414063 : 1.99999993 20000000 | 2.0 3.375 3.875 3.925 3.97656250 3.99531250 3.9999985 00000000 | 3.025 2.9625 3.00000000 3.00093750 2.99999993 3.00000000 |

## This suggests the following Jacobi iterative process:

<!-- formula-not-decoded -->

Let us show that if we start with Po = (0. y0.20) = 11.2.2), then the iteration in (3) appears to converge to the solution (2, 4, 3).

Substitute xo = 1. 10 = 2, and zo = 2 into the right-hand side of each equation in (3) to obtain the new values

<!-- formula-not-decoded -->

The new point P, = (1.75, 3.375, 3.00) is closer to (2, 4, 3) then Po. Iteration using (3) generates a sequence of poins (x) that converges to the solion (2, 4, 3) (see mine one healed epo i ration and an be used to sui erit apes of Siper inton 2090, 000 0 0.

Linear systems with as many as 100,000 variables often arise in the solution +1 partial differential equations. The coefficient matrices for these systems are sparsi: that is, a large percentage of the entries of the coefficient matrix are zero. If ther is a pattern to the nonzero entries (i.e., tridiagonal systems), then an iterative proces provides an efficient method for solving these large systems.

Sometimes the Jacobi method does not work. Let us experiment and see that. rearrangement of the original linear system can result in a system of iteration equationthat will produce a divergent sequence of points.

## Example 3.27. Let the linear system (1) be rearranged as follows:

<!-- formula-not-decoded -->

These equations can be written in the form

<!-- formula-not-decoded -->

This suggests the following Jacobi iterative process:

<!-- formula-not-decoded -->

See that if we start with Po = (x0, 10.20) = (1,2,2) then the iteration using (6) will diverge away from the solution (2, 4, 3).

Substitute xo = 1, yo = 2, and zo = 2 into the right-hand side of each equation in (6 to obtain the new values x1, y1, and 21:

<!-- formula-not-decoded -->

The new point P, = (-1.5, 3.375, 5.00) is farther away from the solution (2, 4, 3) than Po Iteration using the equations in (6) produces a divergent sequence (see Table 3.3).

....

Table 3.3 Divergent Jacobi Iteration for the Linear System (4)

|             |             | Iik        |
|-------------|-------------|------------|
| 1.0         | 2.0         | 2.0        |
| -1.5        | 3.375       | 5.0        |
| 6.6875      | 2.5         | 16.375     |
| 34.6875     | 8.015625    | -17.25     |
| -46.617188  | 17.8125     | -123.73438 |
| -307.929688 | -36.150391  | 211.28125  |
| 502.62793   | -124.929688 | 1202.56836 |
| :           |             |            |

## Gauss-Seidel Iteration

Sometimes the convergence can be speeded up. Observe that the Jacobi iterative process (3) yields three sequences (xx}, (yk), and (ze) that converge to 2, 4, and 3, respectively (see Table 3.2). It seems reasonable that xx+1 could be used in place of xk in in Example 3.26.

Example 3.28. Consider the system of equations given in (1) and the Gauss-Seidel iterative process suggested by (2):

<!-- formula-not-decoded -->

See that if we start with Po = (ro. J0. 20) = (1, 2. 2). then iteracion using (7) will converge 10 the solution (2, 4, 3).

Substitute yo = 2 and 2o = 2 into the first equation uf (7) and obtair:

<!-- formula-not-decoded -->

Then substiture.r1 = 1.75 and zn = 2 into the second equation and get

<!-- formula-not-decoded -->

Finally, substitule x1 = 1.75 and y, = 3.75 into the third equation to get

<!-- formula-not-decoded -->

Table 3.4 Convergent Gauss-Seidel Iteration for the System (1)

| -0 =   | Ik         |            |            |
|--------|------------|------------|------------|
|        | 10         | 2.0        |            |
|        | 1.75       | 3.75       | 2.95       |
| wN     | 1.95       | 3.96875    | 2.98625    |
|        | 1.995625   | 3.99609375 | 2.99903125 |
| :      |            |            | :          |
| 8      | 1.99999983 | 3.99999988 | 2.99999996 |
| 9      | 1.99999998 | 3.99999999 | 3.00000000 |
| 10     | 2.00000000 | 4.00000000 | 3.00000000 |

The new point P, = (1.75, 3.75, 2.95) is closer to (2, 4, 3) than Po and is better than the value given in Example 3.26. Iteration using (7) generates a sequence ( Pk} that converges to (2, 4, 3) (see Table 3.4).

In view of Examples 3.26 and 3.27, it is necessary to have some criterion to determine whether the Jacobi iteration will converge. Hence we make the following definition.

Definition 3.6. A matrix A of dimension N × N is said to be strictly diagonally dominant provided that

<!-- formula-not-decoded -->

This means that in each row of the matrix the magnitude of the element on the main diagonal must exceed the sum of the magnitudes of all other elements in the row The coefficient matrix of the linear system (I) in Example 3.26 is strictly diagonall! dominant because

In row I:

In row 2:

141&gt;1-11+|

1 - 81 &gt; 141 + 11l

In row 3:

All the rows satisfy relation (8) in Definition 3.6; therefore, the coefficient matrix A for the linear system (1) is strictly diagonally dominant.

The coefficient matrix A of the linear system (4) in Example 3.27 is not strictl diagonally dominant because

In row l:

| - 2| &lt; 11| + 15|

In row 2: 1-81 &gt; 141+111

In row 3: 111&lt;141+1-11.

Rows 1 and 3 do not satisfy relation (8) in Definition 3.6; therefore, the coefficient matrix A for the linear system (4) is not strictly diagonally dominant.

We now generalize the Jacobi and Gauss-Seidel iteration processes. Suppose that the given linear system is

<!-- formula-not-decoded -->

Let the kth point be Pk = (x), ....XN); then the next point is dimates of pleases us to idently the corinates hauperong to this paine. Thre iteration formulas use row j of (9) to solve for x (k+| in terms of a linear combination of the previous values x", *). 1... *(

Jacobi iteration:

<!-- formula-not-decoded -->

fo Jacobi teration uses all old cordinates to generate al new coordinates, whereas Gauss-Seidel iteration uses the new coordinates as they become available:

Gauss-Seidel Iteration:

for j = 1,2,..., N.

<!-- formula-not-decoded -->

The following theorem gives i sufficient condition for Jacobi iteration to converge.

Theorem 3.15 (Jacobi Iteration). Suppose that A is a strictly diagonally dominant matrix. Then AX = B has a unique solution X = P. Iteration using formula (10) will produce a sequence of vectors (P) that will converge to P for any choice of the starting vector Po.

Proof. The proof can be found in advanced texts on numerical analysis.

It can be proved that the Gauss-Seidel method will also converge when the matrix A is strictly diagonally dominant. In many cases the Gauss-Seidel method will converge faster than the Jacobi method; hence it is usually preferred (compare Examples 3.26 and 3.28). It is important to understand the slight modification of formula (10) that has been made to obtain formula (11). In some cases the Jacobi method will converge even though the Gauss-Seidel method will not.

## Convergence

A measure of the closeness between vectors is needed so that we can determine if (Pk) is converging to P. The Euclidean distance (see Section 3.1) between P (xx,x2,xN) and O= (y1.Y2,...,yN) is

<!-- formula-not-decoded -->

Its disadvantage is that it requires considerable computing effort. Hence we introduce a different norm, I XilI:

<!-- formula-not-decoded -->

12222 Euclidean norm ||*ll.

Theorem 3.16. Let X and Y be N-dimensional vectors and c be a scalar. Then the function || X||, has the following properties:

- (14)
- (15) #X||1=0 if and only if X= 0,

- (16)
- (17)

Proof. We prove (17) and leave the others as exercises. For each j, the triangle inequality for real numbers states that |x; + yjl ≤ layl + ly,!. Summing these yields inequality (17):

<!-- formula-not-decoded -->

The norm given by (13) can be used to define the distance between points.

Definition 3.7. Suppose that X and Y are two points in N-dimensional space. We define the distance between X and Y in the lf* il, norm as

<!-- formula-not-decoded -->

Example 3.29. Determine the Euclidean distance and |/*il, distance between the points P = (2, 4, 3) and @ = (1.75, 3.75, 2.95).

The Euclidean distance is

<!-- formula-not-decoded -->

The I*ll, distance is

<!-- formula-not-decoded -->

The Il*!!, is easier to compute and use for determining convergence in N-dimensional space. ·

The MATLAB command A(j, [1: j-1, j+1: N]) is used in Program 3.4. This effectively selects all elements in the ith row of A, except the element in the jith column (i.e., A(j,j)). This notation is used to simplify the Jacobi iteration (10) step in Program 3.4.

In both Programs 3.4 and 3.5 we have used the MATLAB command norm, which s the Euclidean norm. The ill can also be used and the reader is encouraged t heck the Help menu in MATLAB or one of the reference works for information o the norm command.

Program 3.4 (Jacobi Iteration). To solve the linear system AX = B by starting with an initial guess X = Po and generating a sequence (Px) that converges to the golution. A sufficient condition for the method to be applicable is that A is strictly diagonally dominant.

* Input - A 18 an N x Nonsiagular matrix - B is an N x 1 matrix

junction X=jacobi (A,B,P, delta, max1)

```
% % % - P is an N x 1 matrix; the initial guess - delta is the tolerance for P - max1 is the maximum number of iterations % Dutput - X is an N x 1 matrix: the jacobi approximation to the solution of AX = B N = length (B); for k=1:max1 for j=1:N (j) =(B(j)-A(j, [1: j-1,j+1:N])*P([1:1-1,J+1:N]))/A(j,j); end eIr=abs (norm(X'-P)) ; relery=eIr/(norm(X) teps) ; P=X': if (err<delta)|(relerr<delta) break end end X=X'; Program 3.5 (Gauss-Seidel Iteration). To solve the linear system AX = B by starting with the initial guess X = Po and generating a sequence (P) that converges to the solution. A sufficient condition for the method to be applicable is that A is strictly diagonally dominant. function X=gseid(A,B,P, delta, max1) % Input - A is an N x N nonsingular matrix % - B is an N x 1 matrix - P is an N x 1 matrix; the initial guesa % - delta is the tolerance for P % - maxl is the maximum number of iterations % Output - X is an N x 1 matrix: the gauss-seidel % approximation to the solution of AX = B N = length (B) ; for k=1: max1 for j=1:N if j==1 X (1) = (B(1)-A (1,2:N) *P (2:N)) /A(1,1) ; elseif j==N X (N) = (B(N) - A(N, 1:N-1)* (X(1:N-1))")/A(N,N); else %X contains the kth approximations and P the (k-1)st X (j) = (B(j)-A(j, 1: j-1)*X(1: 1-1)
```

-....

```
-A(j,j+1:N)*P (j+1:N))/A(j.j); end end err=abs (norm (X'-P)) ; relerr=err/(norm(X) teps) ; P=X'; if (err<delta) | (relerr<delta) break end end x=x'; Exercises for Iterative Methods for Linear Systems (a) Start with Po = 0 and use Jacobi iteration to find Pr for k = 1, 2, 3. Will Jacobi iteration converge to the solution? (b) Start with Po = D and use Gauss-Seidel iteration to find Pt fork = 1, 2, 3. Will Gauss-Seidel iteration converge to the solution? 1. 4x - y = 15 2. 9 3. -x+3y = 1 4. 6x - 2y = 2 5. 5x - y+ 2 = 10 6. 2x+8y - z= 11 -*+ y+42 = 3 7. x-5y - 2=-8 8. 4x + y- z= 13 2x-y-62=-2 8x - 3y = 10 -x + 4y = 6 2x +3y = 1 7x - 2y = 1 2x+8y - z= 11 5x- y+ z= 10 -*+ y +4z= 3 4x + y - z = 13 x-5y -z= -8 2x-y-6z=-2 9. Let X = (X1, x2,..., IN). Prove that the |/*lly norm 1xkl satisfies the three properties (14)-(16). 10. Let X = (x1, x2,.., xN). Prove that the Euclidean norm
```

satisfies the four properties given in (14)-(17).

11. Let X = (x), x2,..,xv). Prove that the ||*lioo norm

<!-- formula-not-decoded -->

satisfies the four properties given in (14)-(17).

## Algorithms and Programs

1. Use both Programs 3.4 and 3.5 to solve the linear systems in Exercises 1 through &amp; Use the format long command and delta = 10-9.
2. In Theorem 3.14 the condition that 4 be strictly diagonally dominant is a sufficient bul ot necessary condition. Use both Programs 3.4 and 3.5 and several different initi uesses for Po on the following linear system. Note. The Jacobi iteration appears t converge, while the Gauss-Seidel iteration diverges.

<!-- formula-not-decoded -->

3. Consider the following tridiagonal linear system, and assume that the coefficient matrix is strictly diagonally dominant.

<!-- formula-not-decoded -->

- (i Write an iterative algorithm, following (9)-(11), that will solve this system. You algorithm should efficiently use the "sparseness" of the coefficient matrix. (il) Construct a MATLAB program based on your algorithm in and solve the followin: tridiagonal systems.

```
(a) 4m; + mz = 3 m1 + 4mz + m3 = 3 m2 + 4m3 + mA =3 m3 + 4mA + ms = 3 (b) 4my + m2 =1 mI + 4m2 + m3 = 2 m2 +4m3 + m4 = 1 m3+4m4 + m5 = 2 : m48 + 4m49 + m50 = 3 m48 + 4m49 +m50=1 m.49 + 4m50 = 3 m49 +4m50 = 2
```

4. Use Gauss-Seidel iteration to solve the following band system.

<!-- formula-not-decoded -->

5. In Programs 3.4 and 3.5 the relative error between consecutive iterates is used as a stopping criterion. The problems with using this criterion exclusively were discussed in Section 2.3. The linear system AX = B can be rewritten as AX - B = 0. If Xx is the kth iterate from a Jacobi or Gauss-Seidel iteration procedure, then the norm of the residual AX - B is, in general, a more appropriate stopping criterion.

Modify Programs 3.4 and 3.5 to use the residual as a stopping criterion. Use the modified programs to solve the band system in Problem 4.

## 17 Iteration for Nonlinear Systems: Seidel and Newton's Methods (Optional)

Teri fortniges self yes of used ear fencions. Consids of Chaper? and

<!-- formula-not-decoded -->

We seek a method of solution for the system of nonlinear equations

<!-- formula-not-decoded -->

The equations fi(x, y) = 0 and f2(x, y) = O implicitly define curves in the xyplane. Hence a solution of the system (2) is a point (p. q) where the two curves cross

Figure 3.6 Graphs for the nonlinear system y = x? - 2x + 0.5 and x? + 4y2 = 4.

<!-- image -->

(i.e., both fi(p, q) = 0 and f2(p, q) = 0). The curves for the system in (1) are well known:

<!-- formula-not-decoded -->

The graphs in Figure 3.6 show that there are two solution points and that they are in the vicinity of (-0.2, 1.0) and (1.9, 0.3).

The first technique is fixed-point iteration. A method must be devised for generatng a sequence | (Pk, 4)) that converges to the solution (P, 9). The first equation in (3 can be used to solve directly for x. However, a multiple of y can be added to each sid of the second equation to get x? + 4y2 - 8y - 4 = - 8y. The choice of adding - 8y is crucial and will be explained later. We now have an equivalent system of equations:

<!-- formula-not-decoded -->

These two equations are used to write the recursive formulas. Start with an initial poin (Po, 90), and then compute the sequence ((Pk+1, 9k+1)) using

<!-- formula-not-decoded -->

Table 3.5 Fixed-Point Iteration Using the Formulas in (5)

| Case (i): Start with (0, 1)   | Case (i): Start with (0, 1)   | Case (i): Start with (0, 1)   | Case (i): Start with (2, 0)   | Case (i): Start with (2, 0)   | Case (i): Start with (2, 0)   | Case (i): Start with (2, 0)   |
|-------------------------------|-------------------------------|-------------------------------|-------------------------------|-------------------------------|-------------------------------|-------------------------------|
|                               | Pk                            | 9k                            |                               |                               | PK                            | 9K                            |
|                               | 0.00                          | 1.00                          |                               | . -                           | 2.00                          | 0.00                          |
|                               | -0.25                         | 1.00                          |                               |                               | 2.25                          | 0.00                          |
|                               | -0.21875                      | 0.9921875                     |                               | 2                             | 2.78125                       | -0.1328125                    |
|                               | -0.2221680                    | 0.9939880                     |                               | 3                             | 4.184082                      | -0.6085510                    |
| 4                             | -0.2223147                    | 0.9938121                     |                               | 4                             | 9.307547                      | -2.4820360                    |
| 5                             | -0.2221941                    | 0.9938029                     |                               | 5                             | 44.80623                      | -15.891091                    |
| 6                             | -0.2222163                    | 0.9938095                     |                               | 6                             | 1,011.995                     | -392.60426                    |
|                               | -0.2222147                    | 0.9938083                     |                               | 7                             | 512,263.2                     | -205,477.82                   |
| 8                             | -0.2222145                    | 0.9938084                     | This sequence is diverging.   | This sequence is diverging.   | This sequence is diverging.   | This sequence is diverging.   |
| 9                             | -0.2222146                    | 0.9938084                     |                               |                               |                               |                               |

Case (i): If we use the starting value (Po, 40) = (0, 1), then

<!-- formula-not-decoded -->

Iteration will generate the sequence in case (i) of Table 3.5. In this case the sequenc converges to the solution that lies near the starting value (0, 1)

Case (ii): If we use the starting value (po, 90) = (2, 0), then

<!-- formula-not-decoded -->

Iteration will generate the sequence in case (ii) of Table 3.5. In this case the sequence diverges away from the solution.

Iteration using formulas (5) cannot be used to find the second solution (1.900677. 0.3112186). To find this point, a different pair of iteration formulas are needed. Star with equation (3) and add - 2x to the first equation and - 11y to the second equation

<!-- formula-not-decoded -->

These equations can then be used to obtain the iteration formulas

<!-- formula-not-decoded -->

Table 3.6 shows how to use (6) to find the second solution.

## Theory

We want to determine why equations (6) were suitable for finding the solution near (1.9, 0.3) and equations (5) were not. In Section 2.1 the size of the derivative at the ixed point was the necessary idea. When functions of several variables are used, thi artial derivatives must be used. The generalization of "the derivative" for system of functions of several variables is the Jacobian matrix. We will consider only a few introductory ideas regarding this topic. More details can be found in any textbook or dvanced calculus.

Definition 3.8 (Jacobian Matrix). Assume that fi(x, y) and f2(x, y) are functions of the independent variables x andy; then their Jacobian matrix (x. V) is

<!-- formula-not-decoded -->

Similarly, if f(x, y, z), f2(x, y. z), and f3(x, y, z) are functions of the independent variables x. y, and z, then their 3 × 3 Jacobian matrix J (x, y, z) is defined as follows:

<!-- formula-not-decoded -->

Formas i Fixed-point leraion tsing the

|    |      Pk |        9k |
|----|---------|-----------|
|    | 2       | 0         |
|    | 1.75    | 0         |
|    | 1.71875 | 0.0852273 |
|    | 1.75306 | 0.177668  |
|    | 1.80835 | 0.250441  |
| 8  | 1.90359 | 0.316078  |
| 12 | 1.90092 | 0.311227  |
| 16 | 1.90065 | 0.311199  |
| 20 | 1.90068 | 0.31122   |
| 24 | 1.90068 | 0.311219  |

Example 3.30. Find the Jacobian matrix J(*, y. z) of order 3 x 3 at the point (1, 3, 2) for the three functions

<!-- formula-not-decoded -->

## The Jacobian matrix is

<!-- formula-not-decoded -->

Thus the Jacobian evaluated at the point (1, 3, 2) is the 3 × 3 matrix

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Generalized Differential

or a function of several variables, the differential is used to show how changes of th ndependent variables affect the change in the dependent variables. Suppose that w

<!-- formula-not-decoded -->

Suppose that the values of the functions in (9) are known at the point (20, Y0, 20) and we wish to predict their value at a nearby point (x, y, z). Let du, du, and du denote differential changes in the dependent variables and dx, dy, and dz denote differential changes in the independent variables. These changes obey the relationships

<!-- formula-not-decoded -->

If vector notation is used, (10) can be compactly written by using the Jacobian matrix. The function changes are d F and the changes in the variables are denoted d X.

<!-- formula-not-decoded -->

Example 3.31. Use the Jacobian matrix to find the differential changes (du, du, du) when the independent variables change from (L, 3, 2) to (1.02, 2.97, 2.01) for the system of functions

<!-- formula-not-decoded -->

Use equation (11) with J(1,3, 2) of Example 3.30 and the differential changes (dx, dy, dz) = (0.02, - 0.03, 0.01) to obtain

<!-- formula-not-decoded -->

Notice that the function values at (1.02, 2.97, 2.01) are close to the linear approximations obtained by adding the differentials du = -0.07, dv = 0.05, and dw = -0.0525 1x) the corresponding function values fi(1, 3, 2) = ~17, f2(1, 3, 2) = 11, and f3(1, 3, 2) :. 1.5; that is,

<!-- formula-not-decoded -->

## Convergence Near Fixed Points

The extensions of the definitions and theorems in Section 2.1 to the case of two and three dimensions are now given. The notation for N-dimensional functions has not been used. The reader can easily find these extensions in many books on numerical analysis.

Definition 3.9. A fixed point for the system of two equations

<!-- formula-not-decoded -->

is a point (p, q) such that p = 81(P, q) and q = 82(p, q). Similarty, in three dimensions a fixed point for the system

<!-- formula-not-decoded -->

is a point (p, q, r) such that p= gi(p, q, r), g= 82(p, q, r) andr = g3(p, 4, r).

...

Definition 3.10. For the functions (12), fixed-point iteration is

<!-- formula-not-decoded -->

for k = 0, 1,.... Similarly, for the functions (13), fixed-point iteration is

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Theorem 3.17 (Fixed-Point Iteration). Assume that the functions in (12) and (13) and their first partial derivatives are continuous on a region that contains the fixed point p. q) or (p. g, r), respectively. If the starting point is chosen sufficiently close to tr xed point, then one of the following cases applie

Case (i): Two dimensions. If (po, 40) is sufficiently close to (P, q) and if

<!-- formula-not-decoded -->

then the iteration in (14) converges to the fixed point (p, q). Case (it): Three dimensions. If (po, 90, ro) is sufficiently close to (p, g, r) and if

<!-- formula-not-decoded -->

then the iteration in (15) converges to the fixed point (p, q, r).

If conditions (16) or (17) are not met, the iteration might diverge. This will usually be the case if the sum of the magnitudes of the partial derivatives is much larger than 1. Theorem 3.17 can be used to show why the iteration (5) converged to the fixed point near (-0.2, 1.0). The partial derivatives are

<!-- formula-not-decoded -->

Indeed, for all (x, y) satisfying -0.5 &lt; * &lt; 0.5 and 0.5 &lt; y &lt; 1.5, the partial derivatives satisfy

<!-- formula-not-decoded -->

Therefore, the partial derivative conditions in (16) are met and Theorem 3.17 implie: that fixed-point iteration will converge to (P, 9) = (-0.2222146, 0.9938084). Notice that near the other fixed point (1.90068, 0.31122) the partial derivatives do not meet the conditions in (16); hence convergence is not guaranteed. That is,

<!-- formula-not-decoded -->

## Seidel Iteration

An improvement, analogous to the Gauss-Seidel method for linear systems, of fixed point iteration can be made. Suppose that pk+i is used in the calculation of qk+| (in three dimensions both pk+1 and 4k+1 are used to compute rk+1). When these modifications are incorporated in formulas (14) and (15), the method is called Seidel iteration:

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Program 3.6 will implement Seidel iteration for nonlinear systems. Imple tion of fixed-point iteration is left for the reader.

## Newton's Method for Nonlinear Systems

We now outline the derivation of Newton's method in two dimensions. New's nethod can easily be extended to higher dimensions.

Consider the system

<!-- formula-not-decoded -->

which can be considered a transformation from the xy-plane to the uv-plane. We are interested in the behavior of this transformation near the point (xo, yo) whose image is the point (40, vo). If the two functions have continuous partial derivatives, then the differential can be used to write a system of linear approximations that is valid near the point (to, y0):

<!-- formula-not-decoded -->

The system (21) is a local linear transformation that relates small changes in the independent variables to small changes in the dependent variable. When the Jacobian matrix J (xo, yo) is used, this relationship is easier to visualize:

<!-- formula-not-decoded -->

: the system in (20) is written as a vector function V = F(X), the Jacobia (i, y) is the two-dimensional analog of the derivative, because (22) can be written :

<!-- formula-not-decoded -->

We now use (23) to derive Newton's method in two dimensions. Consider the system (20) with u and v set equal to zero:

<!-- formula-not-decoded -->

Suppose that (p, g) is a solution of (24); that is,

<!-- formula-not-decoded -->

To develop Newton's method for solving (24), we need to consider small changes in the functions near the point (po, 40):

<!-- formula-not-decoded -->

Set (x, y) = (p, q) in (20) and use (25) to see that (u, U) = (0, 0). Hence the changes in the dependent variables are

<!-- formula-not-decoded -->

Use the result of (27) in (22) to get the linear transformation

<!-- formula-not-decoded -->

If the Jacobian J (po, 40) in (28) is nonsingular, we can solve for AP = (Ap Aq} = [p al' - (po go]' as follows:

<!-- formula-not-decoded -->

Then the next approximation P, to the solution P is

<!-- formula-not-decoded -->

'otice that (30) is the generalization of Newton's method for the one-variable casi at is, pi = Po - f(Po)/f'(po)

## Outline of Newton's Method

Suppose that Pt has been obtained.

Step 1. Evaluate the function

<!-- formula-not-decoded -->

Step 2. Evaluate the Jacobian

Step 3. Solve the linear system

<!-- formula-not-decoded -->

Step 4. Compute the next point:

<!-- formula-not-decoded -->

Now, repeat the process.

Example 3.32. Consider the nonlinear system

<!-- formula-not-decoded -->

Use Newton's method with the starting value (po, 40) = (2.00, 0.25) and compute (p1, 91). (p:. 92), and (P3, 43).

The function vector and Jacobian matrix are

Ai the point (2.00, 0.25) they take on the values

<!-- formula-not-decoded -->

The differentials Ap and Aq are solutions of the linear system

A straightforward calculation reveals that

<!-- formula-not-decoded -->

The next point in the iteration is

<!-- formula-not-decoded -->

Similarly, the next two points are

<!-- formula-not-decoded -->

To are suman ed is a curat 0 i decimal places. Calculations for inding Ps and

Table 3.7 Function Values, Jacobian Matrices, and Differentials Required for Each Iteration in Newton's Solution to Example 3.32

|                   | Solution of the linear system J (Pk)AP=-F(Px)   | Px+ AP            |
|-------------------|-------------------------------------------------|-------------------|
| 1220]             | [o 2][ 00825 - - [023]                          | 1.90625 0.3125    |
| [1906257          | 138125 29] 000289] =- 0.024147 3.8125           | 1.900691 0.311213 |
| 1.900691 0.311213 | 3:0138 - 240001-000007 000006] - 0.000387       | 1.900677 0.311219 |

Implementation of Newton's method can require the determination of several partial derivatives. It is permissible to use numerical approximations for the values o! these partial derivatives, but care must be taken to determine the proper step size. In higher dimensions it is necessary to use the methods for solving linear systems intro duced earlier in this chapter to solve for AP.

## MATLAB

Programs 3.6 (Nonlinear Seidel Iteration) and 3.7 (Newton-Raphson Method) will require saving the nonlinear system X = G(X), and the nonlinear system F(X) = 1 and its Jacobian matrix, J F, respectively, as M-files. As an example consider savin! the nonlinear system in Example 3.32 and the related Jacobian matrix as the M-Ates F. m and JF.m, respectively.

```
function Z=F (X) x=X (1) ;y=X (2); 7=zeros (1,2) ; function W= JF(X) x=X (1) ;y=X(2); W=[2*x-2 - 1;2*x 8*y] ; Z (1) =x^2-2*x-y+0.5; Z(2)=x"2+4y"2-4; The functions may be evaluated using the standard MATLAB command »A=feval ('F', (2.00 0.25]) 0.2500 0.2500 >>V=JF ([2.00 0.25]) B= 2-1 42
```

Program 3.6 (Nonlinear Seidel Iteration). To solve the nonlinear fixed-point ystem X = G(X), given one initial approximation Po, and generating a sequenc P&amp;l that converges to the solution I

```
function [P, iter] = seidel (G,P, delta, max1) %Input - G is the nonlinear system saved in the M-file G.m - P is the initial guess at the solution % - delta is the error bound - max1 is the number of iterations Output - P is the seidel approximation to the solutio - ¡ter is the number of iterations require N=length (P) ; for k=1: max1 x=p; % X is the kth approximation to the solution for j=1: N A=feval ('G',X) ; % Update the terms of X as they are calculated end err=abs (norm(X-P)) ; relerr=err/(norn(X) teps) ; P=X; iter=k; if (err<delta) | (relerr<delta) break end end
```

In the following program the MATLAB command A\B is used to solve the linear system AX = B (see Q=P- (J\Y')'). Programs developed earlier in this chapter could be used in place of this MATLAB command. The choice of an appropriate program to solve the linear system would depend on the size and characteristics of the Jacobian

Program 3.7 (Newton-Raphson Method). To solve the nonlinear system F(X) = 0, given one initial approximation Po and generating a sequence (Pr that converges to the solution P

```
function [P, iter, err] newdim (F,JF, P,delta, epsilon, max1) %Input - F is the system saved as the M-file F.. - JF is the Jacobian of F saved as the M-file JF.M - P is the initial approximation to the solution
```

```
% - delta is the tolerance for P % - epsilon is the tolerance for F(P) - maxl is the maximum number of iterations %output - P is the approximation to the solution % - iter is the number of iterations required % - err is the error estimate for P Y=feval (F,P); for k=1:max1 J=Ieval (JF,P) ; Q=P- (J\Y')'; Z=feval (F,Q) ; err=norm(Q-P) ; relerr=err/(norm(Q)teps) ; P=Q; Y=Z; iter=k; if (err<delta)| (relerr<delta) | (abs (Y) <epsilon, break end end
```

## Exercises for Iteration for Nonlinear Systems

1. Find (analytically) the fixed points) for each of the following systems.
2. (a) y = 82(x, y) = -x +6y

(b)

x=81(7.y) = (x'-y-x-3)/3

y=82(x,y) = (-x+y - 1)/3

- (c) * = gI (x, y) = sin(y) y=82(x,y)=-6x +y
- (d) x= g1(x, y,z) = 9-3y - 22 y=82(x.y,z)= 2-x +z 2=83(x.yz)=-9+3x+4y-z
2. Find (analylically) the zero(s) for each of the following systems. Evaluat bian of each system at each zero.
- (a) 0=f(x,y) = 2x + y - 6 0=f(x.y) = x +2y
- O= fi(x, y) = 3x'+ 2y - 4
- (b) 0= f2(x,y) = 2x + 2y - 3

\_\_..

Figure 3.7 The hyperbola and circle for Exercise 5.

<!-- image -->

<!-- formula-not-decoded -->

3. Find a region in the xy-plane such that if (po. 40) is in the region then fixed-point iteration is guaranteed to converge (use an argument similar to the one that followed Theorem 3.17) for the system:

<!-- formula-not-decoded -->

4. Rewrite the following linear system in fixed-point form. Find bounds on x, y, and z such that fixed-point iteration is sure to converge for any initial guess (po, 40, r0) that satisfies the boundary conditions.

<!-- formula-not-decoded -->

5. For the given nonlinear system, use the initial approximation (po, 90) = (1.1, 2.0), and compute the next three approximations to the fixed point using (a) fixed-point iteration and equations (14) and (b) Seidel iteration using equations (18)

<!-- formula-not-decoded -->

Figure 3.8 The cubic and porabola for Exercise 6.

<!-- image -->

6. For the following nonlinear system, use the initial approximation (po, 40) = (-0.3, -1.3), and compute the next three approximations to the fixed point using (a) fixedpoint iteration and equations (14) and (b) Seidel iteration using equations (18).

<!-- formula-not-decoded -->

7. Consider the nonlinear system

<!-- formula-not-decoded -->

These parabolas intersect in two points as shown in Figure 3.9.

- (b) Start with (Po, 40) = (-O.2, - 0.2) and apply Newton's method to compute (p1. 91) and (P2, 92).
- Start with (po, 40) = (1.2, 1.2) and apply Newton's method to compute (P1. 41) and (p2, 92).
8. Consider the nonlinear system shown in Figure 3.10.

<!-- formula-not-decoded -->

- (a) Verify that the solutions are (1, 1) and (-1, - 1).
- (b) What difficulties might arise if we try to use Newton's method to find the solutions?
9. Show that Jacobi iteration for a 3 x 3 linear system is a special case of fixed-point iteration (15). Furthermore, verify that if the coefficient matrix from a 3 × 3 linear system is strictly diagonally dominant then condition (17) is satisfied.
10. Show that Newton's method for two equations can be written in fixed-point iteration form

Figure 3.9 The parabolas for Exercise 7.

<!-- image -->

Figure 3.10 The circle and hyperbola for Exercise 8.

<!-- image -->

<!-- formula-not-decoded -->

where 81(x, y) and g2(x, y) are given by

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

11. Fixed point iteration is used to solve the nonlinear system (12). Use the following steps to prove that conditions in (16) are sufficient to guarantee that (Pk, qx)) converges to (P, q). Assume that there is a constant K with 0 &lt; K &lt; 1 so that

and

<!-- formula-not-decoded -->

for all (x, y) in the rectangle R = ((x, y) : a &lt; x &lt; b,c &lt; y &lt; d). Also assume that a &lt; po &lt; band c &lt; 40 &lt; d. Define

<!-- formula-not-decoded -->

Use the following form of the Mean Value Theorem applied to functions of two vari-

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

where a, and by lie in la, b) and of and di lie in [c, d). Prove the following:

- (b) leal ≤ Kri ≤ K'roand |E2| ≤ Kri ≤ Khro
- (a) leil ≤ Kroand |Eil S Kro
- (c) lek &amp; Kra-i 5 K*roand |Ekl ≤ Krx-1 ≤ K*ro
- (d) limn→oo pk = pand limpo 9k = 9
- V = G(X) and the real number c, prove:
- (a) J(cF(X)) = cJ(F(X))
- (b) JF(X) + G(X)) = J(F(X)) + JG(X))

## Algorithms and Programs

1. Use Program 3.6 to approximate the fixed points of the systems in Exercises 5 a Answers should be accurate to 10 decimal places.
2. Use Program 3.7 to approximate the zeros of the systems in Exercises 7 and 8. swers should be accurate to 10 decimal places.
3. Construct a program to find the fixed points of a system using fixed-point iter:. Use the program to approximate the fixed points of the systems in Exercises 5 a Answers should be accurate to 8 decimal places.
4. Use Program 3.7 to approximate the zeros of the following systems. Answers st be accurate to 10 decimal places.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

5. We wish to solve the nonlinear system

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Use MATLAB to sketch the graphs of both curves on the same coordinate system. Use the graph to verify that there are nine points where the graphs intersect. Using the graph, estimate the points of intersection. Use these estimates and Program 3.7 to approximate the points of intersection to 9 decimal places.

6. The system in Problem 5 can be rewritten in fixed-point form:

<!-- formula-not-decoded -->

Do some computer experimentation. Discover that, no matter what starting value is used, only one of the nine solutions can be found using fixed-point iteration (on this particular fixed-point form). Are there other fixed-point forms of the system in 5 that could be used to find other solutions of the system?

<!-- image -->

## Interpolation and Polynomial Approximation

The computational procedures used in computer software for the evaluation of a library function, such as sin(x), cos(x), or e*, involve polynomial approximation. The state-of-the-art methods use rational functions (which are the quotients of polynomials). However, the theory of polynomial approximation is suitable for a first course in numerical analysis, and we will mainly consider them in this chapter. Suppose thal the function f(x) = e* is to be approximated by a polynomial of degree n = 2 over the interval [-1, I]. The Taylor polynomial is shown in Figure 4.1(a) and can be con-

<!-- image -->

Figure 4.1 (a) The Taylor polynomialp(x)=1.000000+1.000000x+ 0.500000x' which approximates f(x) = e* over [-1, 1]. (b) The Chebyshev approximation q(x) = 1.000000 + 1.129772x + 0.532042x2 for f(x) = e* over 1-1, 1].

<!-- image -->

trasted with the Chebyshev approximation in Figure 4.1(b). The maximum error for the Taylor approximation is 0.218282, whereas the maximum error for the Chebyshev polynomial is 0.056468. In this chapter we develop the basic theory needed to investi-

An associated problem involves the consiruction of the collocation polynomial. Given n + 1 points in the plane (no two of which are aligned vertically), the collocation polynomial is the unique polynomial of degree ≤ n that passes through the points. In cases where data are known to a high degree of precision, the collocation polynomial is sometimes used to find a polynomial that passes through the given data points. A variety of methods can be used to construct the collocation polynomial: solving a linear system for its coefficients, the use of Lagrange coefficient polynomials, and the construction of a divided differences table and the coefficients of the Newton polynomial. All three techniques are important for a practitioner of numerical analysis to know. For example, the collocation polynomial of degree n = 4 that passes through the five points (1, 2), (2, 1), (3, 5), (4, 6), and (5, 1) is

<!-- formula-not-decoded -->

and a graph showing both the points and the polynomial is given in Figure 4.2.

## 4.l Taylor Series and Calculation of Functions

Limi: processes are the basis of calculus. For example. the derivative

<!-- formula-not-decoded -->

is the limit of the difference quotient where both the numerator and the denominator go lo zero. A Taylor series illustrates another type of limit process. In this case an

Table 4.1 Taylor Series Expansions for Some Common Functions

| *? sin(x)=x-. 31 * 5!                                  | for all t   |
|--------------------------------------------------------|-------------|
| cos(x) =1-21+ -6! .+...                                | for all r   |
|                                                        | for all     |
| *2 x' In(1 + x) =x-. 2+. 3 x" • - - - +..•             | -1≤x≤1      |
| artan(x) =x- *3                                        | -1≤x≤1      |
| (1+X)P=1+PX PX+ P(P- "x+ P(p-L)(P- 2),3+... F0r1x1 < 1 |             |

infinite number of terms is added together by taking the limit of certain partial sums. An important application is their use to represent the elementary functions: sin(x), cos(x), e*, In(x), etc. Table 4.1 gives several of the common Taylor series expansions. The partial sums can be accumulated until an approximation to the function is obtained that has the accuracy specified. Series solutions are used in the areas of engineering

We want to learn how a finite sum can be used to obtain a good approximation to an infinite sum. For illustration we shall use the exponential series in Table 4.1 to compute the number e = e', which is the base of the natural logarithm and exponential functions. Here we choose x = 1 and use the series

<!-- image -->

The definition for the sum of an infinite series in Section 1.1 requires that the partial sums Sv tend to a limit. The values of these sums are given in Table 4.2.

A natural way to think about the power series representation of a function is to view the expansion as the limiting case of polynomials of increasing degree. If enough terms are added, then an accurate approximation will be obtained. This needs to be made precise. What degree should be chosen for the polynomial, and how do we calculate the coefficients for the powers of x in the polynomial? Theorem 4.1 answers these questions.

Table 4.2 Partial Sums S, Used to Determine e

|    | Sn = 1+1+1 + 1    |
|----|-------------------|
|    | 1.0               |
| 1  | 2.0               |
| 2  | 2.5               |
| 3  | 2.666666666666... |
| 4  | 2.708333333333    |
| 5  | 2.716666666666    |
| 6  | 2.718055555555..  |
| 7  | 2.718253968254    |
| 8  | 2.718278769841    |
| 9  | 2.718281525573..  |
| 10 | 2.718281801146..  |
| 11 | 2.718281826199... |
| 12 | 2.718281828286... |
| 13 | 2.718281828447.   |
| 14 | 2.718281828458..  |
| 15 | 2.718281828459.   |

<!-- formula-not-decoded -->

where Pv (x) is a polynomial that can be used to approximate f(x):

<!-- formula-not-decoded -->

The error term Ev (x) has the form

<!-- formula-not-decoded -->

for some value c = c(x) that lies between x and xo.

<!-- formula-not-decoded -->

Relation (2) indicates how the coefficients of the Taylor polynomial are calculated. Although the error term (3) involves a similar expression, notice that f (Nt) (c) is to be evaluated at an undetermined number c that depends on the value of x. For this reason The do not try to evaluate EN(x): it is used to determine a bound for the accuracy of the approximation.

Example 4.1. Show why 15 terms are all that are needed to obtain the 13-digit approx: mation e = 2.718281828459 in Table 4.2.

Expand f(x) = e" in a Taylor polynomial of degree 15 using the fixed value xo = ( and involving the powers (x - O)* = x*. The derivatives required are f'(x) = f"(x) = ... = f(16) = e*. The first 15 derivatives are used to calculate the coefficients ax = e/l' and are used to write

<!-- formula-not-decoded -->

Setting x = 1 in (4) gives the partial sum Sis = Pis(I). The remainder term is needed ti show the accuracy of the approximation:

<!-- formula-not-decoded -->

Since we chose xo = 0 and x = 1, the value c lies between them (i.e., 0 &lt; c &lt; I), which implies that ef &lt; e' Notice that the partial sums in Table 4.2 are bounded above by 3 Combining these two inequalities yields e" &lt; 3, which is used in the following calculatio!

<!-- formula-not-decoded -->

Therefore, all the digits in the approximation e ~ 2.718281828459 are correct, because thi actual error (whatever it is) must be less than 2 in the thirteenth decimal place.

Instead of giving a rigorous proof of Theorem 4.1, we shall discuss some of the features of the approximation; the reader can look in any standard reference text on calculus for more details. For illustration, we again use the function f(x) = e* and the value xo = 0. From elementary calculus we know that the slope of the curvi y = e" at the point (x, e") is f'(x) = e". Hence the slope at the point (0, 1) is f'(O) = 1. Therefore, the tangent line to the curve at the point (0, 1) is y = 1 + x This is the same formula that would be obtained if we used N = 1 in Theorem 4.1 that is, PI(x) = f(0) + f'(0)x/1! = 1 + x. Therefore, PI(x) is the equation of thi tangent line to the curve. The graphs are shown in Figure 4.3.

Observe that the approximation e* = 1 + x is good near the center xo = 0 and thai the distance between the curves grows as x moves away from O. Notice that the slope. of the curves agree at (0, 1). In calculus we learned that the second derivative indicate. whether a curve is concave up or down. The study of curvature! shows that if tw, curves y = f(x) and y = g(x) have the property that f(x0) = g(x0), f(x0) = g'(xu) and f" (xo) = g" (xo) then they have the same curvature at x0. This property would bi desirable for a polynomial function that approximates f(x). Corollary 4.1 shows thai the Taylor polynomial has this property for N ≥ 2.

'The curvature K of a graph y = f(x) at (ro, Yo) is defined by K=|f"(x)/(1 +If (x0) |=)3/2

Figure 4.3 The graphs of y = pix and y = PI(x) = 1+x.

<!-- image -->

Corollary 4.1. If PN (x) is the Taylor polynomial of degree N given in Theorem 4.1.

<!-- formula-not-decoded -->

Proof. Set x = xo in equations (2) and (3), and the result is PN(x0) = f(xo). Thus statement (6) is true for k = O. Now differentiate the right-hand side of (2) and get

<!-- formula-not-decoded -->

Set x = to in (7) to obtain Pv (x0) = f'(x0). Thus statement (6) is true for k = 1. Successive differentiations of (7) will establish the other identities in (6). The details are left as an exercise. ·

Applying Corollary 4.1, we see that y = Pz(x) has the properties f(xo) = P2(x0), f'(to) = P';(xo), and f"(x0) = P"'(xo); hence the graphs have the same curvature at xo. For example, consider f(x) = e* and P2(x) = 1 + * + x'/2. The graphs are shown in Figure 4.4 and it is seen that they curve up in the same fashion at (0, 1).

In the theory of approximation, one seeks to find an accurate polynomial approximation to the analytic function? f(x) over [a, b]. This is one technique used in developing computer software. The accuracy of a Taylor polynomial is increased when we choose N large. The accuracy of any given polynomial will generally decrease as the value of x moves away from the center to. Hence we must choose N large enough and restrict the maximum value of |* - xol so that the error does not exceed a specified bound. If we choose the interval width to be 2R and xo in the center (i.e., |x - xol &lt; R),

2The function f(x) is analytic at to if it has continuous derivatives of all orders and can be represented as a Taylor series in an interval about x0-

<!-- image -->

Table 4.3 Values for the Error Bound error| &lt; e® RN+1/(N + 1)! Using the Approximation e* = PN (x) for /xl ≤ F

|                                            | R = 2.0, &#124;x&#124; ≤ 2.0                | R = 1.5, 1x1 ≤ 1.5                          | R = 1.0, Ix&#124; ≤ 1.0                     | R = 0.5, &#124;&#124; ≤ 0.5                 |
|--------------------------------------------|---------------------------------------------|---------------------------------------------|---------------------------------------------|---------------------------------------------|
| ** = Ps(x) e* = P6(x) * = P(x) ** = P8 (x) | 0.65680499 0.18765857 0.04691464 0.01042548 | 0.07090172 0.01519323 0.00284873 0.00047479 | 0.00377539 0.00053934 0.00006742 0.00000749 | 0.00003578 0.00000256 0.00000016 0.00000001 |

the absolute value of the errot satisfies the relation

<!-- formula-not-decoded -->

where M ≤ maxi|f aren my bounder peror bound in 8) is proportionis to and the + val and decreases if R goes to zero as N gets large. Table 4.3 shows how the choices of these two parameters affect the accuracy of the approximation e* ~ Pv (x) over the interval I*| ≤ R. The error is smallest when N is largest and R smallest. Graphs for P2, Ps. and P4 are given in Figure 4.5.

Example 4.2. Establish the error bounds for the approximation et = Ps(x) on each of the intervals |x| ≤ 1.0 and |x| ≤ 0.5.

If Ix| ≤ 1.0, then letting R = 1.0 and If (9)(c)I = le! ≤ el.° = M in (8) implies that

<!-- formula-not-decoded -->

<!-- image -->

<!-- image -->

If |x| ≤ 0.5, then letting R = 0.5 and |J (9)(c)| = je"| ≤ e0.3 = M in (8) implies that

<!-- formula-not-decoded -->

Example 4.3. If f(x) = e*, show that N = 9 is the smallest integer, so that the error! = |EN(x)| ≤ 0.0000005 for x in [-1, 1]. Hence P9(x) can be used to compute approximate alues of e* that will be accurate in the sixth decimal plac

Ve need to find the smallest integer N so tha

<!-- formula-not-decoded -->

In Example 4.2 we saw that N = 8 was too small, so we try N = 9 and discove hat |EN(x)| ≤ e'(1)9+1/ (9 + 1)! ≤ 0.000000749. This value is slightly larger that

desired; hence we would be likely to choose N = 10. But we used e 5 el as a crude estimate in finding the error bound. Hence 0.000000749 is a little larger than the actual ange is about 3 × 10-7 error on the interval is Eg(1) = 2,718281828-2.718281526 = 3.024 × 10-7, Therefore, N = 9 is justified.

## Methods for Evaluating a Polynomial

There are several mathematically equivalent ways to evaluate a polynomial. Consider, for example the function

<!-- formula-not-decoded -->

The evaluation of f will require the use of an exponential function. Or the binomial formula can be used to expand f(x) in powers of x:

<!-- formula-not-decoded -->

Yorner's method (see Section 1.1), which is also called nested multiplication, car now be used to evaluate the polynomial in (10). When applied to formula (10), nestec multiplication permits us to write

<!-- formula-not-decoded -->

fo evaluate f(x) now requires seven multiplications and eight additions or sub ractions. The necessity of using an exponential function to evaluate the polynomia has now been eliminated.

We end this section with the theorem that relates the Taylor series in Table 4.1 and the Taylor polynomials of Theorem 4.1.

Theorem 4.2 (Taylor Series). Assume that f(x) is analytic and has continuous derivatives of all order N = 1, 2,..., on an interval (a, b) containing xo. Suppose that the Taylor polynomials (2) tend to a limit

<!-- formula-not-decoded -->

then f(x) has the Taylor series expansion

<!-- formula-not-decoded -->

Proof. This follows directly from the definition of convergence of series in Section 1.1. The limit condition is often stated by saying that the error term must go to zero as N goes to infinity. Therefore, a necessary and sufficient condition for (13) to hold is that

<!-- formula-not-decoded -->

where c depends on N and x.

## Exercises for Taylor Series and Calculation of Functions

1. Let f(x) = sin(x) and apply Theorem 4.1.
2. (a) Use xo = 0 and find Ps(x), Py(x), and Pa(x).
3. (b) Show that if |xl ≤ 1 then the approximation

<!-- formula-not-decoded -->

has the error bound |Eg(x)| &lt; 1/10! ≤ 2.75574 × 10-7

- (c) Use xo = T/4 and find Ps(x), which involves powers of (x - 7/4).
2. Let J (x) = cos(x) and apply Theorem 4.1.
- (b) Show that if Ix| ≤ 1 then the approximation
- (a) Usexo=0 and find Pa(x), Ps(x), and P&amp;(x).

<!-- formula-not-decoded -->

has the error bound |Eg(x)| &lt; 1/9! ≤ 2.75574 × 10-6.

- (c) Use xo = 7/4 and find Pa(x), which involves powers of (x - 1/4).
3. Does f(x) = x'/2 have a Taylor series expansion about xo = 0? Justify your answer. Does the function f(x) = x'/2 have a Taylor series expansion about xo = 1? Justify your answer.
4. (a) Find a Taylor polynomial of degree N = 5 for f(x) = 1/(1 + x) expanded about xo = 0.
- (b) Find the error term Es (x) for the polynomial in part (a).
3. Yod the Taylor polynomial of degree N = 3 for f(x) = e-*12 expanded about
6. Find the Taylor polynomial of degree N= 3, Pa(x), for f(x) = x3- x3-2x2+2x expanded about to = 1. Show that f(x) = P3(x).

•

7. (a) Find the Taylor polynomial of degree N = 5 for J(x) = xl/2 expanded about x0 = 4.
2. Find the Taylor polynomial of degree N = 5 for f(x) = x'/2 expanded about 10 = 9.
3. (C) Determine which of the polynomials in parts (a) and (b) best approximates (6.5)1/2
8. Use f(x) = (2 + x)|/2 and apply Theorem 4.1.
5. Find the Taylor polynomial Ps (x) expanded about xo = 2.
6. Find the maximum value of f (4)(c)| on the interval I ≤ c ≤ 3 and find a bound for | E3(x)l.
7. (b) Use P3 (x) to find an approximation to 31/2.
9. Determine the degree of the Taylor polynomial PN (x) expanded about xo = 0 that should be used to approximate el! so that the error is less than 10-6.
10. Determine the degree of the Taylor polynomial Pv (x) expanded about xo = i that should be used to approximate cos(33л /32) so that the error is less than 10.
11. (a) Find the Taylor polynomial of degree N = 4 for F(x) = S*, cos(1') di expanded about xo = 0.
11. (b) Use the Taylor polynomial to approximate F(0.1).
12. (c) Find a bound on the error to the approximation in part (b).
12. (a) Use the geometric series

<!-- formula-not-decoded -->

and integrate both sides term by term to obtain

<!-- formula-not-decoded -->

- (b) Use r/6 = arctan(3-1/2) and the series in part (a) to show that

<!-- formula-not-decoded -->

- Use the series in part (b) to compute r accurate to eight digits. Fact.* = 3.141592653589793284....
13. Use f(x) = In (1 + x) and xo = 0, and apply Theorem 4.1.
- (b) Show that the Taylor polynomial of degree N is
- (a) Show that f(*)(x)=(-1)*-((K-1)1)/(1+x)*.

<!-- formula-not-decoded -->

- (c) Show that the error term for Pv (x) is

<!-- formula-not-decoded -->

- (d) Evaluate P3(0.5), P6(0.5), and Pa (0.5). Compare with In 1.5).
- (e) Show that if 0.0 ≤ * ≤ 0.5 then the approximation

<!-- formula-not-decoded -->

has the error bound |Egl ≤ 0.00009765....

- 14, Binomial series. Let f(x) = (1+x)P and xo = 0.
- (b) Show that the Taylor polynomial of degree N is
- (2) Show that f(*)(x) = p(p-I)...(p-k+ 1)(1 +x)P-K.

- (c) Show that

<!-- formula-not-decoded -->

- (d) S.5)=. /2 and compute P3(0.5), Pa(0.5), and Po(0.5). Compare with
- (e) Show that if 0.0 ≤ * ≤ 0.5 then the approximation

<!-- formula-not-decoded -->

has the error bound |Esl ≤ (0.5)°(21/1024) = 0.0003204....

- Show that if p = N is a positive integer, then

<!-- formula-not-decoded -->

Notice that this is the familiar binomial expansion.

- (a) Let f(x) = cos(x) and xo = 0.
15. Find c such that |Eal &lt; 10-6 whenever Ix - xo! &lt; c.
- (b) Let f(x) = sin(x) and xo = 1/2.
- (e) Let f(x) = e and x0 = 0.
15. (a) Suppose that y = f(x) is an even function (i.e., f(x) = f(x) for all x in the domain of f). What can be said about Pv (x)?
- (b) Suppose that y = f(x) is an odd function (i.e., f(-x) = - f(x) for all x in the domain of f). What can be said about Pv (x)?

17. Let y = f(x) be a polynomial of degree N. If f(x) &gt; 0 and f'(x),..., f(N) (x0) = O. show that all the real roots of f are less than xo. Hint. Expand f in a Taylor polynomial of degree N about xo.
18. Let f(x) = ex. Use Theorem 4.1 to find PN(x), for N = 1, 2, 3,..., expanded about xo = O. Show that every real root of PN (x) has multiplicity less than or equal to one. Note. If p is a root of multiplicity M of the polynomial P(x), then p is a root of multiplicity M - 1 of P' (x).
19. Finish the proof of Corollary 4.1 by writing down the expression for P* (x) and showing that

<!-- formula-not-decoded -->

Exercises 20 and 21 form a proof of Taylor's theorem.

20. Let g(t) and its derivatives g"*) (t), for k = 1,2,..., N + 1, be continuous on the interval (a, b), which contains xo. Suppose that there exist two distinct points * and exists a value c that lies between yo and y such that g(N+1) (c) = 0.

Remark. Note that g(t) is a function of t, and the values x and to are to be treated as constants with respect to the variable t.

Hint. Use Rolle's theorem (Theorem 1.5, Section 1.1) on the interval with end points to and i to find the number cy such that g' (ci) = 0. Then use Rolle's theorem applied to the function g' (t) on the interval with end points to and cy to find th umber cz such that g" (c2) = 0. Inductively repeat the process until the numbe

21. Use the result of Exercise 20 and the special function

<!-- formula-not-decoded -->

where PN (x) is the Taylor polynomial of degree N, to prove that the error term EN(X) = f(x) - PN (x) has the form

<!-- formula-not-decoded -->

Hint. Find g(N+V)(t) and evaluate it att = c.

## Algorithms and Programs

as X with the appropriate values of sine. These two tow matrices can be displayed in the form of a table by defining the matrix D = [X' Y'J (Note. The matrices X and Y must be of the same length.)

1. (a) Use the plot command to plot sin(x), Ps(x), P(x), and Po(x) from Exercise I on the same graph using the interval - 1 ≤ x ≤1.
2. Create a table with columns that consist of sin(x), Ps(x), P(x), and P(x) evaluated at 10 equally spaced values of x from the interval [-1, 1].
2. (a) Use the plot command to plot cos(x), Pa(x), Polt), and Ps t) from Exercis on the same graph using the interval - 1 ≤ x ≤ 1
4. (b) Create a table with columns that consist of cos(x), Pa(x), P6(x), and P8(x) evaluated at 19 equally spaced values of x from the interval [-1, 1].

## 4.2. Introduction to Interpolation

In Section 4.1 we saw how a Taylor polynomial can be used to approximate the function f(x). The information needed to construct the Taylor polynomial is the value of f and its derivatives at xo. A shortcoming is that the higher-order derivatives must be known, and often they are either not available or they are hard to compute.

Suppose that the function y = f(x) is known at the N + 1 points (xo, yo),.... (IN. YN), where the values xx are spread out over the interval la, b] and satisfy

A polynomial P(x) of degree N will be constructed that passes through these N + 1 points. In the construction, only the numerical values zk and yk are needed. Hence he higher-order derivatives are not necessary. The polynomial P(x) can be used to approximate f(x) over the entire interval [a, b]. However, if the error function E(x) = f(x) - P(x) is required, then we will need to know f(N+1) (x) and a bound for its magnitude, that is

<!-- formula-not-decoded -->

Situations in statistical and scientific analysis arise where the function y = f(x) is available only at N + 1 tabulated points (x, yk), and a method is needed to approxesign software algorithms to approximate functions, for numerical differentiation. fo umerical integration, and for making computer-drawn curves that must pass throug

<!-- image -->

Figure 4.7 (a) The approximating polynomial P(x) can be used for interpolation at the point (4, P(4)) and extrapolation at the point (5.5, P(5.5)).

<!-- image -->

Figure 4.7 (b) The approximating polynomial P(x) is differentiated and P'(x) is used to find the slope at the interpolation point (4, P(4)).

Let us briefly mention how to evaluate the polynomial P(x):

<!-- formula-not-decoded -->

Homer's method of synthetic division is an efficient way to evaluate P(x). The derivative P' (x) is

<!-- formula-not-decoded -->

and the indefinite integral / (x) = / P(x) di, which satisfies l' (x) = P(x), is

<!-- formula-not-decoded -->

where C' is the constant of integration. Algorithm 4.1 (end of Section 4.2) shows how to adapt Horner's method to P'(x) and I (x).

Example 4.4. The polynomial P(x) = -0.02x3 + 0.2x2 - 0.4x + 1.28 passes througt the four points (1, 1.06), (2, 1.12), (3, 1.34), and (5, 1.78). Find (a) P(4), (b) P'(4). (c) (4 P(x)dx. and (d) P(5.5). Finally. (e) show how to find the coefficients of P(x). Üse Algorithm 4.1(i)-(ill) (this is equivalent to the process in Table 1.2) with x = 4.

<!-- formula-not-decoded -->

<!-- image -->

The interpolated value is P(4) = 1.60 (see Figure 4.7(a)).

<!-- formula-not-decoded -->

The numerical derivative is P'(4) = 0.24 (see Figure 4.7(b)).

<!-- formula-not-decoded -->

Hence I (4) = 4.90666667. Similarly, 1(1) = 1.14166667. Therefore, ( P(x) dx = 1(4) - 1(1) = 3.765 (see Figure 4.8). (d) Use Algorithm 4.1(i) with x = 5.5.

<!-- formula-not-decoded -->

bo = a0 + bix = 1.28 + (0.095)(5.5) = 1.8025.

The extrapolated value is P(5.5) = 1.8025 (see Figure 4.7(a)).

|                         | Taylor polynomial. T(x)                                            | Function, In(1+x)                                                 | Error, In(1 +x) - T (x)                                                |
|-------------------------|--------------------------------------------------------------------|-------------------------------------------------------------------|------------------------------------------------------------------------|
| 0.0 0.2 0.4 0.6 0.8 1.0 | 0.00000000 0. 18233067 0.33698133 0.47515200 0.61380267 0.78333333 | 0.00000000 0.18232156 0.33647224 0.47000363 0.58778666 0.69314718 | 0.00000000 -0.00000911 -0.00050909 -0.00514837 -0.02601601 -0.09018615 |

The + Cod of Chapter 3 an be sed to fad the o, ind e geminear equatio involving A, B, C, and D.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

This method for finding the coefficients is mathematically sound, but sometime: he matrix is difficult to solve accurately. In this chapter we design algorithms specifi cally for polynomials.

Let us return to the topic of using a polynomial to calculate approximations to a known function. In Section 4.1 we saw that the fifth-degree Taylor polynomial for f(x) = In(1 + x) is

<!-- formula-not-decoded -->

If T(x) is used to approximate In (1 + x) on the interval [0, 1], then the error is 0 at * = O and is largest when x = 1 (see Table 4.4). Indeed, the error between T(1) and the correct value In(1) is 13%. We seek a polynomial of degree 5 that will approximate In (1 + x) better over the interval [0, 1]. The polynomial P(x) in Example 4.5 is an interpolating polynomial and will approximate In(1 + x) with an error no bigger than 0.00002385 over the interval [0, 1].

## Example 4.5. Consider the function f(x) = In(1 + x) and the polynomial

<!-- formula-not-decoded -->

Table 4.5 Values of the Approximating Polynomial P(x) of Example 4.5 and the Function f(x) = In(1 + x) and the Error E(x) on [-0.1, 1.1]

| Approximating polynomial, P(x)                                                                                                                  | Function, f(x) = In(1 + x)                                                                                                                      | Error, E(x) = f(x) - P(x)                                                                                                                          |
|-------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| -0.10509718 0.00000000 0.09528988 0.18232156 0.26237015 0.33647224 0.40546139 0.47000363 0.53063292 0.58778666 0.64184118 0.69314718 0.74206529 | -0.10536052 0.00000000 0.09531018 0.18232156 0.26236426 0.33647224 0.40546511 0.47000363 0.53062825 0.58778666 0.64185389 0.69314718 0.74193734 | -0.00026334 0.00000000 0.00002030 0.00000000 -0.00000589 0.00000000 0.00000372 0.00000000 -0.00000467 0.00000000 0.00001271 0.00000000 -0.00012795 |

<!-- image -->

based on the six nodes ** = k/5 for k = 0, 1, 2, 3, 4, and 5. The following are empirical descriptions of the approximation P(x) = In(1 + x).

1. P(x) = f(xx) at each node (see Table 4.5).
2. The maximum error on the interval [-O.1, 1.1] occurs at x = -0.1 and lerror ≤ 0.00026334 for -0.1 ≤ x ≤ 1.1 (see Figure 4.10). Hence the graph of y = P(x) would appear identical to that of y = In (1 + x) (see Figure 4.9).
3. The maximum error on the interval [O, 1] occurs at x = 0.06472456 and error| 5, 0.00002385 for 0 &lt; x ≤ 1 (see Figure 4.10).

Figure 4.10 The graph of the error y = E(x) = In(1 + X) - P(x).

<!-- image -->

Remark. At a node X* we have J (xx) = P(x). Hence E(xx) = 0 at a node. The graph ‹ E(x) = f(x) - P(x) looks like a vibrating string, with the nodes being the abscissa wher there is no displacement.

## Algorithm 4.1 (Polynomial Calculus). To evaluate the polynomial P(x), its derivative P'(x), and its integral | P(x) dx by performing synthetic division.

| INPUT N INPUT A (0), A(1),. INPUT C INPUT X .,A(N)                                                                                                                    | (Degree of P(x)) {Coefficients of P(x)&#124; {Constant of integration) (Independent variable}                                                            |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| (i) Algorithm to Evaluate P(x) B(N) := A(N) FOR K = N - 1 DOWNTO O DO B(K) := A(K) + B(K + 1) * X PRINT "The value P(x) is", B(O)                                     | Space-saving version: Poly := A(N) FOR K = N - I DOWNTOO DO Poly := A(K) + Poly * X PRINT "The value P(x) is", Poly                                      |
| (ii) Algorithm to Evaluate P'(x) D(N - 1) := N * A(N) FOR K = N - 1 DOWNTO 1 DO D(K - 1) := K * A(K) + D(K)* X PRINT "The value P'(x) is", D(O)                       | Space-saving version: Deriv := N* A(N) FOR K = N - 1 DOWNTO I DO Deriv := K * A(K) + Deriv * X PRINT "The value P'(x) is", Deriv                         |
| (iii) Algorithm to Evaluate I (x) /(N + I):= A(N)/(N +1) FOR K = N DOWNTO I DO I(K):= A(K - 1)/K + 1(K + 1) * X 1(0) := C + 1(1) * X PRINT "The value / (x) is", I(0) | Space-saving version: Integ := A(N)/(N + 1) FOR K = N DOWNTO I DO Integ:= A(K - 1)/K + Integ* X Integ := C + Integ * X PRINT "The value I (x) is", Integ |

-

## Exercises for Introduction to Interpolation

1. Consider P(x) = -0.02x3+0.1x2-0.2x + 1.66, which passes through the four points (1, 1.54), (2, 1.5), (3, 1.42), and (5, 0.66).
2. (b) Find P' (4).
3. (a) Find P(4).
4. (c) Find the definite integral of P(x) taken over [1, 4].
5. (e) Show how to find the coefficients of P(x).
6. (d) Find the extrapolated value P(5.5).
2. Consider P(x) =-0.04x3+0.14x2-0.16x+2.08, which passes through the four points (0, 2.08), (1, 2.02), (2, 2.00), and (4, 1.12).
8. (a) Find P(3).
9. (b) Find P'(3).
10. (c) Find the definite integral of P(x) taken over (0.3).
11. (d) Find the extrapolated value P(4.5).
12. (e) Show how to find the coefficients of P(x).
3. Consider P(x) = -0.0292166667x3 + 0.275x? -0.570833333x - 1.375, which passes through the four points (1, 1.05), (2, 1.10), (3, 1.35), and (5, 1.75).
14. (a) Show that the ordinates 1.05, 1.10, 1.35, and 1.75 differ from those of Example 4.4 by less than 1.8%, yet the coefficients of x3 and t differ by more than 42%.
15. (b) Find P(4) and compare with Example 4.4.
16. (c) Find P'(4) and compare with Example 4.4.
17. (d) Find the definite integral of P(x) taken over [1, 4) and compare with Example 4.4.
18. (e) Find the extrapolated value P(5.5) and compare with Example 4.4. Remark. Part (a) shows that the computation of the coefficients of an interpolating polynomial is an ill-conditioned problem.

## Algorithms and Programs

1. Write a program in MATLAB that will implement Algorithm 4.1. The program should accept the coefficients of the polynomial P(x) = aNx* +aN-1*N-1+...+ a2x? + ayx + do as an 1 × N matrix: P = (aN aN-y ... a2 as a0).
2. For each of the given functions, the fifth-degree polynomial P(x) passes through the six points (0. f(O)), (0.2, f(0.2)), (0.4, f(0.4)), (0.6, f(0.6)), (0.8, f (0.8)), (1, f(1)). The six coefficients of P(x) are ao, a1...., as, where

<!-- formula-not-decoded -->

- (i) Find the coefficients of P(x) by solving the 6 × 6 system of linear equations

<!-- formula-not-decoded -->

using x; = (j - 1)/5 and j = 1,2, 3, 4, 5, 6 for the six unknowns (ax)k=o

- i) Use your MATLAB program from Problem 1 to compute the interpolated 1 es P(0.3), P(0.4), and P(0.5) and compare with f(0.3), f(0.4), and f(0.
2. (ili) Use your MATLAB program to compute the extrapolated values P(-O.1) an : P(1.1) and compare with f(-O.1) and f(1.1), respectively.
3. (iv) Use your MATLAB program to find the integral of P(x) taken over I0, 1! and compare with the integral of f(x) taken over [0, 1]. Plot f(x) and P(x over [O, 1] on the same graph.
4. (v) Make a table of values for P(k), f(x), and E(x) = f(xx) - P(x), wher: x= k/100 for k = 0, 1,..., 100.
5. (a) f(x) = e*
6. (b) f(x) = sin(x)
7. (c) f(x) = (x + 1) (r+1)
3. A portion of an amusement park ride is to be modeled using three polynomials. The first section is to be a first-degree polynomial, P, (x), that covers a horizontal dis tance of 100 feet, starts at a height of 110 feet, and ends at a height of 60 feet. The third section is to also be a first-degree polynomial, 01(x), that covers a horizontal distance of 50 feet, starts at a height of 65 feet, and ends at a height of 70 feet. The middle section is to be a polynomial, P(x) (of smallest possible degree), that covers a horizontal distance of 150 feet.
9. (a) Find expressions for P(x), P(x), and 21(x) such that P(100) = P, (100). P'(100) = P|(100), P(250) = 21(250), and P' (250) = 0'(250) and the curvature of P(x) equals the curvature of Pi(x) at x = 100 and equals the curvature of Q (x) at x = 250.
10. (b) Plot the graphs of PI (x), P(x), and Ol(x) on the same coordinate system.
11. (c) Use Algorithm 4. I(iii) to find the average height of the ride over the given horizontal distance.

## 3 Lagrange Approximation

Interpolation means to estimate a missing function value by taking a weighted average of known function values at neighboring points. Linear interpolation uses a line segment that passes through two points. The slope between (x0, y0) and (21, yI) is m = (yI - yo)/(x) - xo), and the point-slope formula for the line y = m(x - x0) + yo can be rearranged as

<!-- formula-not-decoded -->

When formula (1) is expanded, the result is a polynomial of degree ≤ 1. Evaluation of P(x) at xo and i produces yo and yl, respectively:

<!-- formula-not-decoded -->

The French mathematician Joseph Louis Lagrange used a slightly different method to find this polynomial. He noticed that it could be written as

<!-- formula-not-decoded -->

Each term on the right side of (3) involves a linear factor; hence the sum is a polynomial of degree ≤ 1. The quotients in (3) are denoted by

<!-- formula-not-decoded -->

Computation revealthat 10(0) = 1, L10(1) =0, L1,1(0) = 0, and L1.1(11) = 1 so that the polynomial Pi (x) in (3) also passes through the two given points:

<!-- formula-not-decoded -->

The terms L1.o(x) and L1,1 (x) in (4) are called Lagrange coefficient polynomials based on the nodes to and x1. Using this notation, (3) can be written in summation form

<!-- formula-not-decoded -->

Suppose that the ordinates yk are computed with the formula ye = f(x). If P, (x) is used to approximate f(x) over the interval [xo, x1], we call the process interpolation. If i &lt; x0 (or x, &lt; x), then using P1(x) is called extrapolation. The next example illustrates these concepts.

Example 4.6. Consider the graph y = f(x) = cos(x) over [0.0, 1.2].

- (a) Use the nodes xo = 0.0 and t: = 1.2 to construct a linear interpolation polynomial Pi (x).
- (b) Use the nodes xo = 0.2 and x/ = 1.0 to construct a linear approximating polynomial e1(x).

Using (3) with the abscissas xo = 0.0 and x1 = 1.2 and the ordinates yo = cos (0.0) = 1.000000 and y| = cos(1.2) = 0.362358 produce:

<!-- formula-not-decoded -->

guy 2112 a the in parag or tie mierval = (k) where the nodes xo = 0.0 y = Q1(x) where the nodes xo = 0.2 and xy = 1.0 lie inside the interval [a, b].

<!-- image -->

When the nodes xo = 0.2 and x1 = 1.0 with yo = cos(0.2) = 0.980067 and vi = cOS(I.0) = 0.540302 are used, the result is

<!-- formula-not-decoded -->

Figure 4.11(a) and (b) show the graph of y = cos(x) and compares it with y = Pi(x) and y = QI (x), respectively. Numerical computations are given in Table 4.6 and reveal thai 1(x) has less error at the points *k that satisfy 0.1 ≤ ** ≤ 1.1. The largest tabulate rror, f(0.6) - P. (0.6) = 0.144157, is reduced to f(0.6) - O, (0.6) = 0.065151 by usin Q1(x).

The generalization of (6) is the construction of a polynomial Pv (x) of degree at most N that passes through the N+ 1 points (xo, yo), (xI, yI),.. (XN.YN) and has the form

<!-- formula-not-decoded -->

where LNk is the Lagrange coefficient polynomial based on these nodes:

<!-- formula-not-decoded -->

It is understood that the terms (x - xx) and (k - xx) do not appear on the right side of

Table 4.6 Comparison of f(x) = cos(x) and the Linear Approximations P, (X) and 21(x)

|     |   /(xx) = cOs(xk) |   PA (xx) |          |   e1(xk) |   f(xK) -01(*k) |
|-----|-------------------|-----------|----------|----------|-----------------|
| 0   |          1        |  1        | 0        | 1.09001  |       -0.090008 |
| 0.1 |          0.995004 |  0.946863 | 0.048141 | 1.03504  |       -0.040033 |
| 0.2 |          0.980067 |  0.893726 | 0.08634  | 0.980067 |        0        |
| 0.3 |          0.955336 |  0.840589 | 0.114747 | 0.925096 |        0.03024  |
| 0.4 |          0.921061 |  0.787453 | 0.133608 | 0.870126 |        0.050935 |
| 0.5 |          0.877583 |  0.734316 | 0.143267 | 0.815155 |        0.062428 |
| 0.6 |          0.825336 |  0.681179 | 0.144157 | 0.760184 |        0.065151 |
| 0.7 |          0.764842 |  0.628042 | 0.1368   | 0.705214 |        0.059628 |
| 0.8 |          0.696707 |  0.574905 | 0.121802 | 0.650243 |        0.046463 |
| 0.9 |          0.62161  |  0.521768 | 0.099842 | 0.595273 |        0.026337 |
| 1   |          0.540302 |  0.468631 | 0.071671 | 0.540302 |        0        |
| 1.1 |          0.453596 |  0.415495 | 0.038102 | 0.485332 |       -0.031736 |
| 1.2 |          0.362358 |  0.362358 | 0        | 0.430361 |       -0.068003 |

equation (8). It is appropriate to introduce the product notation for (8), and we write

<!-- formula-not-decoded -->

Here the notation in (9) indicates that in the numerator the product of the linear factors (x - xj) is to be formed, but the factor (x - Xk) is to be left out (or skipped) A similar construction occurs in the denominator

A straightforward calculation shows that, for each fixed k, the Lagrange coefficient polynomial LN. (x) has the property

<!-- formula-not-decoded -->

Then direct substitution of these values into (7) is used to show that the polynomial curve y = PN (x) goes through (x j, yj):

<!-- formula-not-decoded -->

To show that Pv (x) is unique, we invoke the fundamental theorem of algebra, which states that a polynomial T(x) of degree ≤ N has at most N roots. In other words, if T (x) is zero at N + 1 distinct abscissas, it is identically zero. Suppose that PN (x) is not unique and that there exists another polynomial ON(x) of degree ≤ N that also passes through the N + 1 points. Form the difference polynomial T (x) =

<!-- image -->

(b)

Figure 4.12 (a) The quadratic approximation polynomial y = P2(x) based on the nodes xo = 0.0, x1 = 0.6, and x2 = 1.2. (b) The cubic approximation polynomial y = P3(x) based on the nodes xo = 0.0, xy = 0.4, x2 = 0.8, and x3 = 1.2.

PN (x) - QN(x). Observe that the polynomial T(x) has degree ≤ N and that I (xj) = PN(x)) - QN(xj) = yj- yj = 0, for j = 0, 1,..., N. Therefore, T(x) = 0 and it follows that QN(x) = PN(x).

When (7) is expanded, the result is similar to (3). The Lagrange quadratic interprlating polynomial through the three points (x0, yo), (*1, 1), and (x2, y2) is

<!-- formula-not-decoded -->

The Lagrange cubic interpolating polynomial through the four points (xo, yo), (x1, yI). (x2, yz), and (X3, y3) is

<!-- formula-not-decoded -->

Example 4.7. Consider y = f(x) = cos(x) over [0.0, 1.2].

- (a) Use the three nodes x0 = 0.0, x1 = 0.6, and x2 = 1.2 to construct a quadrati interpolation polynomial P2(x).
- (b) Use the four nodes x0 = 0.0, x1 = 0.4, x2 = 0.8, and x3 = 1.2 to construct a cubi interpolation polynomial P3 (x).

Using xo = 0.0, x1 = 0.6, x2 = 1.2 and yo = cos(0.0) = 1, yi = cos(0.6) = 0.82533€

and yz = cos(1.2) = 0.362358 in equation (12) produces

<!-- formula-not-decoded -->

Using xo = 0.0, x1 = 0.4, x2 = 0.8, x3 = 1.2 and yo = cos(0.0) = 1.0, yi = cos(0.4) = 0.921061, y2 = cos(0.8) = 0.696707, and y = cos(1.2) = 0.362358 in equation (13) produces

<!-- formula-not-decoded -->

The graphs of y = cos(x) and the polynomials y = P2(x) and y = P3 (x) are shown in Figure 4.12(a) and (b), respectively.

## Error Terms and Error Bounds

It is important to understand the nature of the error term when the Lagrange polynomial is used to approximate a continuous function f(x). It is similar to the error term for the Taylor polynomial, except that the factor (x - xo) N+1 is replaced with the product (x-x)(x- x1)... (X-xN). This is expected because interpolation is exact at each of the dewhere we have EN(x)=(x)-P(x)=yk-yk = 0for * = 0,1,2,..., N.

Theorem 4.3 (Lagrange Polynomial Approximation). Assume that f € CN+' (a, b] and that x0, x1,..., xN E [a, b] are N + 1 nodes. If x є [a, b], then

<!-- formula-not-decoded -->

where Pv (x) is a polynomial that can be used to approximate f(x):

<!-- formula-not-decoded -->

The error term EN(x) has the form

<!-- formula-not-decoded -->

for some value c = c(x) that lies in the interval [a, b].

Proof. As an example of the general method, we establish (16) when N = 1. The general case is discussed in the exercises. Start by defining the special function g(r) as follows

<!-- formula-not-decoded -->

Notice that x, xo and xy are constants with respect to the variable t and that g(t) evaluates to be zero at these three values; that is,

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Suppose that x lies in the open interval (x0, x1). Applying Rolle's theorem to g(t) on the interval [xo, x] produces a value do, with xo &lt; do &lt; x, such that

<!-- formula-not-decoded -->

A second application of Rolle's theorem to g(t) on [x, xi] will produce a value di, with x &lt; di &lt; i1, such that

<!-- formula-not-decoded -->

Equations (18) and (19) show that the function g'(t) is zero at t = do and t = di. A third use of Rolle's theorem, but this time applied to g' (r) over (do, dil, produces a value c for which

<!-- formula-not-decoded -->

Now go back to (17) and compute the derivatives g' (t) and g" (1):

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

In (22) we have used the fact the Pi (f) is a polynomial of degree N = 1; hence its second derivative is P" (1) = O. Evaluation of (22) at the point + = c and using (201 yields

<!-- formula-not-decoded -->

Solving (23) for Ej (x) results in the desired form (16) for the remainder:

<!-- formula-not-decoded -->

and the proof is complete.

PN (x) is used only for interpolation inside the interval [xo, xN].

Theorem 4.4 (Error Bounds for Lagrange Interpolation, Equally Spaced Nodes). Assume that f(x) is defined on la, b], which contains equally spaced nodes x* = x0 + hk. Additionally, assume that f(x) and the derivatives of f(x), up to the order N + 1, are continuolls and bounded on the special subintervals [xo, xil. (x0, xxl, and

<!-- formula-not-decoded -->

for N = 1, 2, 3. The error terms (16) corresponding to the cases N = 1, 2, and 3 have the following useful bounds on their magnitude:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Proof. We establish (26) and leave the others for the reader. Using the change of variables * - x0 = 1 and x - x1 = 1 - h, the error term Ej (x) can be written as

<!-- formula-not-decoded -->

The bound for the derivative for this case is

<!-- formula-not-decoded -->

Now determine a bound for the expression (f? - ht) in the numerator of (29); cal this term Ф(1) = 12 - hr. Since Ø'(1) = 2t - h, there is one critical point r = hi: that is the solution to Ф'(r) = O. The extreme values of (t) over [0, h] occur eithr: at an end point Ф(0) = 0, Ф(h) = 0 or at the critical point Ф(h/2) = -h'/4. Sinc. the latter value is the largest, we have established the bound

<!-- formula-not-decoded -->

Using (30) and (31) to estimate the magnitude of the product in the numerator " results in

<!-- formula-not-decoded -->

and formula (26) is established.

## Comparison of Accuracy and O(hV+1)

The significance of Theorem 4.4 is to understand a simple relationship between the ize of the error terms for linear, quadratic, and cubist, terp lastion, in each ease th ror bound |Eír)| denends on h in two wavs. First. h that |EN (x)| is proportional to hN+1. Second, the values MN+1 generally depend or h and tend to |f(N+1) (xo)) as t goes to zero. Therefore, as h goes to zero, ¡EN (x) converges to zero with the same rapidity that hNt) converges to zero. The notation O(hN71) is used when discussing this behavior. For example, the error bound (26; can be expressed as

<!-- formula-not-decoded -->

The notation O(h2) stands in place of h- M2/8 in relation (26) and is meant to convey the idea that the bound for the error term is approximately a multiple of h?; that is,

<!-- formula-not-decoded -->

As a consequence, if the derivatives of f(x) are uniformly bounded on the interval || &lt; 1, then choosing N large will make hN+! small, and the higher-degree approximating polynomial will have less error.

<!-- image -->

(b)

Figure 4,13 (a) The error function E2(x) = cos(x) - Pz(x). (b) The error function E3 (x) = cos(x) - P3(x).

Example 4.8. Consider y = f(x) = cos(x) over [0.0, 1.2]. Use formulas (26) through (28) and determine the error bounds for the Lagrange polynomials Pi (x), P2(x), and P3 (x) that were constructed in Examples 4.6 and 4.7.

First, determine the bounds M2, M3, and Ma for the derivatives | (2) (x)i. 15(3) (x)), and (f (x)|, respectively, taken over the interval [0.0, 1.2]:

<!-- formula-not-decoded -->

For Pi (x) the spacing of the nodes is h = 1.2, and its error bound is

<!-- formula-not-decoded -->

For P2 (x) the spacing of the nodes is h = 0.6, and its error bound is

<!-- formula-not-decoded -->

For P3 (x) the spacing of the nodes is h = 0.4, and its error bound is

<!-- formula-not-decoded -->

From Example 4.6 we saw that |Er (0.6)| = | cos(0.6) - P1(0.6)| = 0.144157, so the bound 0.180000 in (33) is reasonable. The graphs of the error functions E2 (x) = cos(x) - Pz(x) and E3(x) = cos(x) - P3(x) are shown in Figure 4.13(a) and (b),

Table 4.7 Comparison of f(x) = cos(x) and the Quadratic and Cubic Polynomial Approximations P2(x) and P3(x)

|     |          | P2 (xx)   |    E2(xk) |   P2 (xk) | E2 (xx)   |
|-----|----------|-----------|-----------|-----------|-----------|
| 0   | 1        | 1.000000  |  0        |  1        | 0.0       |
| 0.1 | 0.995004 | 0.990911  |  0.004093 |  0.995835 | -0.000831 |
| 0.2 | 0.980067 | 0.973813  |  0.006253 |  0.980921 | -0.000855 |
| 0.3 | 0.955336 | 0.948707  |  0.006629 |  0.955812 | -0.000476 |
| 0.4 | 0.921061 | 0.915592  |  0.005469 |  0.921061 | 0.0       |
| 0.5 | 0.877583 | 0.874468  |  0.003114 |  0.877221 | 0.00036!  |
| 0.6 | 0.825336 | 0.825336  |  0        |  0.824847 | 0.00089   |
| 0.7 | 0.764842 | 0.768194  | -0.003352 |  0.764491 | 0.00035.  |
| 0.8 | 0.696707 | 0. 703044 | -0.006338 |  0.696707 | 0.0       |
| 0.9 | 0.62161  | 0.629886  | -0.008276 |  0.622048 | -0.00013% |
| 1   | 0.540302 | 0.548719  | -0.008416 |  0.541068 | -0.0007€  |
| 1.1 | 0.453596 | 0.459542  | -0.005946 |  0.45432  | -0 00072- |
| 1.2 | 0.362358 | 0.362358  |  0        |  0.362358 | 0.0       |

respectively, and numerical computations are given in Table 4.7. Using values in the ble, we find that |E2(1.0)| = | cos(1.0) - P2(1.0)| = 0.008416 and |E3 (0.2)| cos(0.2) - P(0.2)| = 0.000855, which is in reasonable agreement with the bou 0.012915 and 0.001607 given in (34) and (35), respectively.

## MATLAB

The following program finds the collocation polynomial through a given set of poi polynomial that is the product of two other polynomials.

```
>>P=poly(2) P= 1 -2 >>Q=poly (3) 1 -3 >>conv (P,Q) ans= 1-5 6
```

Example 4.9. Find the product of two first-degree polynomials, P(x) and e(x), w roots 2 and 3, respectively.

Thus the product of P(x) and O(x) is x? - 5x + 6

```
Program 4.1 (Lagrange Approximation). To evaluate the Lagrange polynomial P(x) = [NOYKLN(x) based on N + 1 points (sk. yk) fork = 0, 0,1,.... N. function [C, L]=lagran (X,Y) %Input - X is a vector that contains a list of abscissas % - Y is a vector that contains a list of ordinates Output - C is a matrix that contains the coefficients of the Lagrange interpolatory polynomial % - I is a matrix that contains the Lagrange % coefficient polynomials w=? ength (X) ; ·=, - ..; I=zeros (w, W); %Forr the Lagrange coefficient polynomials for k=1:n+1 V=1; fOI j=1:1+1 if k~=i end end end
```

Determine the coefficients of the Lagrange interpolating polynomial

C•Y+L;

## Exercises for Lagrange Approximation

- I. Find Lagrange polynomials that approximate f(x) = xl.
2. (a) Find the linear interpolation polynomial P, (x) using the nodes x0 = -1 and
3. (c) Find the cubic interpolation polynomial P.;(x) using the nodes xo = - 1, x1 = 0 *2 = 1, and x3 = 2.
4. (e) Find the quadratic interpolation polynomial P2(x) using the nodes xo = 0. *1=1, and x7 = 2.
5. (d) Find the linear interpolation polynomial Pf(x) using the nodes to = 1 and x1 = 2.

2. Let f(x)= x+2/x.
2. (b) Use cubic Lagrange interpolation based on the nodes xo = 0.5, x1 = 1, x2 = = and x3 = 2.5 to approximate f (1.5) and f (1.2).
3. Use quadratic Lagrange interpolation based on the nodes xo = 1,x1 = 2, ai: X2 = 2.5 to approximate f (1.5) and f (1.2).
3. Let f (x) = 2 sin( x/6), where x is in radians.
5. (b) Use cubic Lagrange interpolation based on the nodes xo = 0, x1 = 1, x2 = : and x3 = 5 to approximate f (2) and f (2.4).
6. Use quadratic Lagrange interpolation based on the nodes xo = 0, x1 = 1, a : l x2 = 3 to approximate f(2) and f(2.4).
4. Let f (x) = 2 sin(nx/6), where x is in radians.
8. (b) Use cubic Lagrange interpolation based on the nodes xo = 0, x1 = 1, x2 = :. and x3 = 5 to approximate f (4) and f(3.5).
9. (a) Use quadratic Lagrange interpolation based on the nodes xo = 0, xy = 1, allel x2 = 3 to approximate f (4) and f (3.5).
5. Write down the ertor term E3(x) for cubic Lagrange interpolation to f(x), where interpolation is to be exact at the four nodes xo = -1, x1 = 0, x2 = 3, and x4 = 1 and f(x) is given by
11. (b) f(x)= x4..2x3
12. (a) f(x)= 4x3-3x+2
13. (c) /(x) = xº - 5x4

## 6. Let f(x)= x*.

- (b) Use the polynomial from part (a) to estimate the average value of f (x) over lli interval [1, 1.5].
- (a) Find the quadratic Lagrange polynomial P2 (x) using the nodes xo = 1, x1 = 1.25, and x2 = 1.5.
- (c) Use expression (27) of Theorem 4.4 to obtain a bound on the ertor in appre imating f(x) with P2(x).
7. Consider the Lagrange coefficient polynomials L2.k(x) that are used for quadritic interpolation at the nodes xo, x1, and x2. Define g(x) = L2,0(x) + Lz.1 (x" L&gt; 2(x) - 1.
- (a) Show that g is a polynomial of degree ≤ 2.
- (b) Show that g(xx) = 0 for k = 0,1,2.
- (c) Show that g(x) = 0 for all x. Hint. Use the fundamental theorem of algebra
8. Let Lv.o(x), Lv1(x),..., and Lv.v(x) be the Lagrange coefficient polynom als
9. Let f(x) be a polynomial of degree ≤ N. Let PN (x) be the Lagrange polynomia. '/' degree &lt; N based on the N + 1 nodes xo, x1,..., tN. Show that f(x) = PN(x) .: all x. Hint. Show that the error term Ev (x) is identically zero.
10. Consider the function f(x) = sin(x) on the interval [0, 1]. Use Theorem 4.4 to determine the step size h so that
- (a) linear Lagrange interpolation has an accuracy of 10-° (i.e., find h such that (EI(x)| &lt; 5 x 10-7).
- (b) quadratic Lagrange interpolation has an accuracy of 10-° (i.e., find h such that IE2(x)| &lt;5 x10-').
- (c) cubic Lagrange interpolation has an accuracy of 10-° (i.e., find h such that IE3(x)) &lt;5× 10"').
11. Start with equation (16) and N = 2, and prove inequality (27). Let xi = xo+h. *2 = xo + 2h. Prove that if x0 ≤ x ≤ xz then

<!-- formula-not-decoded -->

Hint. Use the substitutions t = x - x],t + h = x - x0, andt - h = x - x2 and the function v(r) = 13 - th' on the interval -h ≤ 1 ≤ h. Set v'(r) = 0 and solve for t in terms of h.

12. Linear interpolation in two dimensions. Consider the polynomial z = P(x. y) = A+ hen A, thand ahroe sh tri ohreue for the. ineat (ste.m ofer and (23, y3-22).

A+ Bxo + Cyo = z0

A + Bx1 + Cyı = z1

A + Bx2 + Cy2 = z2.

- (a) Find A, B, and C so that z = P(x, y) passes through the points (1. 1.5). (2, 1, 3), and (1, 2,9).
- (b) Find A, B, and C so that z = P(x, y) passes through the points (1, 1, 2.5), (2, 1, 0), and (1,2, 4).
- (c) Find A, B, and C so that z = P(x, y) passes through the points (2, 1, 5), (1,3,7), and (3,2,4).
- (d) Can values A, B, and C be found so that z = P(x, y) passes through the points (1,2,5), (3,2,7), and (1, 2, O)? Why?
13. Use Theorem 1.7, the Generalized Rolle's Theorem, and the special function

<!-- formula-not-decoded -->

where PN (x) is the Lagrange polynomial of degree N, to prove that the error term EN (x) = f (x) - Pv (x) has the form

<!-- formula-not-decoded -->

Hint. Find g(N+1) (f) and then evaluate it att = c.

## Algorithms and Programs

1. Use Program 4.1 to find the coefficients of the interpolatory polynomials in Prob lem 2(i) a, b, and c in the Algorithms and Programs in Section 4.2. Plot the graphs of each function and the associated interpolatory polynomial on the same coordinate system.
2. (a) Use Program 4.1 to construct a Lagrange interpolatory polynomial for the data in the table.
2. The measured temperatures during a 5-hour period in a suburb of Los Angeles on November 8 are given in the following table.
4. (b) Use Algorithm 4.1(iii) to estimate the average temperature during the given 5-hour period.
5. (c) Graph the data in the table and the polynomial from part (a) on the same coordi ate system. Discuss the possible error that can result from using the polynomia in part (a) to estimate the average temperature.

| Time, P.M.   |   Degrees Fahrenheit |
|--------------|----------------------|
|              |                   66 |
|              |                   66 |
| 3            |                   65 |
| 4            |                   64 |
|              |                   63 |
| 6            |                   63 |

## 4.4 Newton Polynomials

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Here the polynomial PN (x) is obtained from PN-i (x) using the recursive relationship

<!-- formula-not-decoded -->

The polynomial (4) is said to be a Newton polynomial with N centers xo, x1. …...XN-1. It involves sums of products of linear factors up to

<!-- formula-not-decoded -->

- 80 Pv (x) will simply to be an ordinary polynomial of degree ≤ N.

Example 4.10. Given the centers 0 = 1, x1 = 3, x2 = 4, and x3 = 4.5 and the efficients ap = 5, a, = -2, az = 0.5, a3 = -O.1, and as = 0.003, find P1(x), P2(x

<!-- formula-not-decoded -->

Evaluating the polynomials at x = 2.5 results in

<!-- formula-not-decoded -->

## Nested Multiplication

If N is fixed and the polynomial PN (x) is evaluated many times, then nested multiplication should be used. The process is similar to nested multiplication for ordinary lynomials, except that the centers x must be subtracted from the independent va lex The nested multiplication form for Pa(x)

<!-- formula-not-decoded -->

To evaluate Ps(x) for a given value of x, start with the innermost grouping and form successively the quantities

<!-- formula-not-decoded -->

The quantity So is now P3 (x).

Example 4.11. Compute Ps (2.5) in Example 4.10 using nested multiplication. Using (6), we write

<!-- formula-not-decoded -->

The values in (7) are

<!-- formula-not-decoded -->

Therefore, P3 (2.5) = 1.5125.

## Polynomial Approximation, Nodes, and Centers

Suppose that we want to find the coefficients ax for all the polynomials Pi (x),.... PN (x) that approximate a given function f(x). Then Pk (x) will be based on the centers to, x9,..., ak and have the nodes xo, x1... *k+1. For the polynomial P(r) the coefficients ag and ay have a familiar meaning. In this case

<!-- formula-not-decoded -->

Using (1) and (8) to solve for ao, we find that

<!-- formula-not-decoded -->

Hence a0 = f(xo). Next, using (1), (8), and (9), we have

which can be solved for ay, and we get

<!-- formula-not-decoded -->

Hence ay is the slope of the secant line passing through the (wo points (so, f(xo)) and (21, f(x1)).

The coefficients ao and ay are the same for both PI (x) and P2(x). Evaluating (2) at the node x7, we find that

<!-- formula-not-decoded -->

The values for an and ay in (9) and (10) can be used in (11) to obtain

<!-- formula-not-decoded -->

For computational purposes we prefer to write this last quantity as

<!-- formula-not-decoded -->

he two formulas for az can be shown to be equivalent by writing the quotier er the common denominator (*2-1)(x2- x0)(xy - x). The details are left t the reader. The numerator in (12) is the difference between the first-order divided differences. In order to proceed, we need to introduce the idea of divided differences.

Detinition 4.1 (Divided Differences). The divided differences for a function f(x) are defined as follows:

<!-- formula-not-decoded -->

The recursive rule for constructing higher-order divided differences is

<!-- formula-not-decoded -->

and is used to construct the divided differences in Table 4.8.

The coefficients at of PN (x) depend on the values f(x), for j = 0, 1,...,k. The next theorem shows that at can be computed using divided differences:

<!-- formula-not-decoded -->

Table 4.8 Divided-difference Table for y = f(x)

| f[x*l   | 1: 1                        | fl . ,]                               |                                | fL                |
|---------|-----------------------------|---------------------------------------|--------------------------------|-------------------|
| fixol   | 1x1. 22) f(x2, x3] f(x3,x41 | /0.*1.x2] /[x1. x2, ×3] /1x2, x3, *4] | 11x0, x1, 22.131 1171.x2.X3.74 | flx0.x1.x2.X3,x41 |

Theorem 4.5 (Newton Polynomial). Suppose that x0, x1,.... N are N + 1 distinct numbers in [a, b]. There exists a unique polynomial Pv (x) of degree at most N with the property that

<!-- formula-not-decoded -->

The Newton form of this polynomial is

<!-- formula-not-decoded -->

where ax = f[xo, xy...., xx], for k = 0, 1,..., N.

Remark. If |(x;, y)}=o is a set of points whose abscissas are distinct, the values f(xj) = yj can be uséd to construct the unique polynomial of degree ≤ N that passes through the N + 1 points.

Corollary 4.2 (Newton Approximation). Assume that Pv (x) is the Newton polynomial given in Theorem 4.5 and is used to approximate the function f(x), that is,

<!-- formula-not-decoded -->

If f € CN+ [a, b], then for each x E la, b] there corresponds a number c = c(x) in (a, b), so that the error term has the form

<!-- formula-not-decoded -->

Remark. The error term EN (x) is the same as the one for Lagrange interpolation, which was introduced in equation (16) of Section 4.3.

It is of interest to start with a known function f(x) that is a polynomial of degree N and compute its divided-difference table. In this case we know that f(N +1) (x) = 0 for all x, and calculation will reveal that the (N + 1)st divided difference is zero. This will happen because the divided difference (14) is proportional to a numerical approximation for the jth derivative.

Table 4.9

| lik    | fI*K1   | First divided difference   | Second divided difference   | Third divided difference   | Fourth divided difference   | Fifth divided difference   |
|--------|---------|----------------------------|-----------------------------|----------------------------|-----------------------------|----------------------------|
| x0=1   | -3      |                            |                             |                            |                             |                            |
| *1=2   |         | 3                          |                             |                            |                             |                            |
| x2 = 3 | 15      | 15                         |                             |                            |                             |                            |
| x3=4   | 48      | 33                         |                             |                            |                             |                            |
| xA = 5 | 105     | 57                         | 12                          |                            |                             |                            |
| *5 = 6 | 192     | 87                         | 15                          | 1                          |                             |                            |

Table 4.10 Divided-Difference Table Used for Constructing the Newton Polynomials PA (x) in Example 4.13

|                |           | fl. l      |            | fl... 1   | fi..       |
|----------------|-----------|------------|------------|-----------|------------|
| x0 = 0.01      |  1        |            |            |           |            |
| x1 = 1.0&#124; |  0.540302 | -0.4596977 |            |           |            |
| *2=20          | -0.416147 | -0.9564491 | -0.2483757 |           |            |
| x3 = 3.0&#124; | -0.989993 | -0.5738457 | 0.1913017  | 0.1465592 |            |
| *4 = 4.0       | -0.653644 | 0.3363499  | 0.4550973  | 0.0879318 | -0.0146568 |

Example 4.12. Let f(x) = x3 - 4x. Construct the divided-difference table based on the nodes xo = 1, x, = 2,..., xs = 6, and find the Newton polynomial P3 (x) based on xо, x1, * Shed Table 4.9.

•

The coefficients a0 = -3, a1 = 3, az = 6, and a3 = 1 of P3(x) appear on the diagonal of the divided-difference table. The centers xo = 1, x1 = 2, and x2 = 3 are the values in the first column. Using formula (3), we write

<!-- formula-not-decoded -->

Example 4.13. Construct a divided-difference table for f(x) = cos(x) based on the five i oints (k, cos(k)), for k = 0, 1, 2, 3, 4. Use it to find the coefficients at and the four Newton interpolating polynomials Px (x), for k = 1, 2, 3, 4.

For simplicity we round off the values to seven decimal places, which are displayed in Table 4.10. The nodes xo, 11, x2, X3 and the diagonal elemenis ao, a1, a2. a3, aq in

Figure 4.14 (a) Graphs of y = cos(x) and the linear Newton polynomial y = P1(x) based on the nodes xo = 0.0 and x1 =1.0.

<!-- image -->

Figure 4,14 (b) Graphs of y = cos(x) and the quadratic Newton polynomial y = P2 (x) based on the nodes xo = 0.0, x1 = 1.0, and x2 = 2.0.

<!-- image -->

Table 4.10 are used in formula (16), and we write down the first four Newton polynomials:

<!-- formula-not-decoded -->

The following sample calculation shows how to find the coefficient a2.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

The graphs of y = cos(x) and y = P(x), y = P2(x), and y = Ps (x) are shown in Figure 4.14(a), (b), and (c), respectively.

For computational purposes the divided differênces in Table 4.8 need to be stored in an array which is chosen to be D(k, j). Thus (15) becomes

<!-- formula-not-decoded -->

<!-- image -->

Relation (14) is used to obtain the formula to recursively compute the entries in the array:

<!-- formula-not-decoded -->

Notice that the value ar in (15) is the diagonal element ax = D(k, k). The algorithm for computing the divided differences and evaluating Pv (x) is now given. We remark that Problem 2 in Algorithms and Programs investigates how to modify the algorithm so that the values {ak) are computed using a one-dimensional array.

<!-- formula-not-decoded -->

```
Punction [C,D]=newpoly (X,Y) TInput - X is a vector that contains a list of abscissas - Y is a vector that contains a list of ordinates %Output - C is a vector that contains the coefficients % of the Newton intepolatory polynomial % - D is the divided-difference table n=length(X) ; D=zeros (1,1) ; DX:, 1) = Y';
```

```
% Use formula (20) to form the divided-difference table for j=2:1 foI k=j: n D(k, j)=(D(k, j-1)-D(k-1, j-1)) /(X(k)-X(k-j+1)) ; end end %Determine the coefficients of the Newton interpolating %polynomial C=D (1, 1) ; fOI k= (n-1): -1:1 C=cOnv(C,poly(X(k))); I=length(C) ; C(m) -C(m) +D (k, k) ; end
```

## Exercises for Newton Polynomials

In Exercises 1 through 4, use the centers xo, *1, x2, and x3 and the coefficients ao, a1, 02, a3, and aa to find the Newton polynomials P, (x), P2(x), P3(x), and P4(x), and evaluate them at the value x = c. Hint. Use equations (1) through (4) and the techniques of Example 4.9.

| 1. a0 = 4   | 4] = -1   | az = 0.4   | аз = 0.01   | a4 = -0.002   |
|-------------|-----------|------------|-------------|---------------|
| x0 = 1      | x1 = 3    | 12=4       | x3 = 4.5    | c= 2.5        |
| 2. a0 = 5   | a1=-2     | a2 = 0.5   | a3 = -0.1   | 04 = 0.003    |
| х0 = 0      | *I = 1    | x2 = 2     | *3 = 3      | c=2.5         |
| 3. 00 = 7   | 01 = 3    | a2 = 0.1   | aз = 0.05   | 94 = -0.04    |
| x0 = - 1    |           | *2=1       | 13=4        | с =3          |
| 4. 00 = -2  | a1=4      | a2 = -0.04 | a3 - 0.06   | a4 = 0.005    |
| x0 = -3     | 11=-1     | *2 = 1     | x3 = 4      | 0 = 2         |

- (a) Compute the divided-difference table for the tabulated function.
- (b) Write down the Newton polynomials Pi(x), P2(x), P3(x), and Pa(x).
- (c) Evaluate the Newton polynomials in part (b) at the given values of x.
- (d) Compare the values in part (c) with the actual function value f(x).
9. Consider the M + 1 points (xo. Yo),.... (XM, YM).
- (b) If the (N + 1)st divided differences are zero, then show that there exists a polynomial Pv (r) of degree N such that
- (a) If the (N + 1)st divided differences are zero, then show that the (N + 2)nd up to the Mth divided differences are zero.

| 5.                        | {(x) = x'/2 x=4.5,7.5     | {(x) = x'/2 x=4.5,7.5     | б.          | f(x) =3.6/x x = 2.5,3.5   | f(x) =3.6/x x = 2.5,3.5   | f(x) =3.6/x x = 2.5,3.5   |
|---------------------------|---------------------------|---------------------------|-------------|---------------------------|---------------------------|---------------------------|
|                           |                           | 5 (x)                     |             |                           |                           | f (XK)                    |
|                           | 4.0                       | 2.00000                   |             | o-rm                      |                           | 3.60                      |
|                           |                           | 2.23607                   |             |                           |                           | 1.80                      |
|                           |                           | 2.44949                   |             |                           |                           | 1.20                      |
| 3                         | 7.0                       | 2.64575                   |             |                           | 4.0                       | 0.90                      |
| 4                         | 8.0                       | 2.82843                   |             | 4                         | 5.0                       | 0.72                      |
| 7. f (x) = 3 sin? (7x /6) | 7. f (x) = 3 sin? (7x /6) | 7. f (x) = 3 sin? (7x /6) | 8.          | f(x) = e-*                | f(x) = e-*                | f(x) = e-*                |
| x = 1.5,3.5               | x = 1.5,3.5               | x = 1.5,3.5               | x = 1.5,3.5 | x = 0.5, 1.5              | x = 0.5, 1.5              | x = 0.5, 1.5              |
| k l                       |                           | f (XK)                    |             |                           |                           |                           |
|                           | 0.0                       | 0.00                      |             |                           | 0.0                       | 1.00000                   |
| 1                         | 1.0                       | &#124; 0.75               |             | 1                         |                           | 0.36788                   |
|                           | 2.0                       | 3.00                      |             | 2                         |                           | 0.13534                   |
| 3                         | 3.0                       |                           |             | 3                         | 3.0                       | 0.04979                   |
| 4                         | 4.0                       | 2.25                      |             | 4                         | 4.0                       | 0.01832                   |

<!-- formula-not-decoded -->

In Exercises 10 through 12, use the result of Exercise 9 to find the polynomial PN (x) that goes through the M + 1 points (N &lt; M).

|    | Yk   | 11. -   |    |    | Ук   |
|----|------|---------|----|----|------|
|    | -2   | 1       |    |    | 5    |
|    | 2    |         | 17 |    |      |
|    |      |         | 24 |    |      |
| 3  | 4    |         | 29 |    |      |
| 4  | 2    |         | 32 |    |      |
| 5  | - 2  |         | 33 |    |      |
|    |      |         |    | 6  | 95   |

13. Use Corollary 4.2 to find a bound on the maximum error (|Ez(x)|) on the interval [0, t], when the Newton interpolatory polynomial P2(x) is used to approximate f(x) = cos(Tx) at the centers xo = 0, x; = I/2, and x2 = r.

## Algorithms and Programs

1. Use Program 4.2 and repeat Problem 2 in Programs and Algorithms from Section 1 3.
2. In Program 4.2 the matrix D is used to store the divided-difference table.
3. (a) Verify that the following modification of Program 4.2 is an equivalent way 10 compute the Newton interpolatory polynomial.
4. (b) Repeat Problem 1 using this modification of Program 4.2

```
for K=0: N A (K) =Y (k) ; end for j=1:N for k=N: -1:1 A(K) = (A(K)-A(k-1))/(X(K)-X(k-j)); end ad
```

## 4.5 Chebyshev Polynomials (Optional)

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

and Q(x) is the polynomial of degree N + 1:

<!-- formula-not-decoded -->

Using the relationship

<!-- formula-not-decoded -->

```
To(x) = 1 TI(x) =x 2(x) = 2x2-1 T3(x) = 4x3 - 3x T4(x) = 8x4-8x2+1 T5(x) = 16x5- 20x3+5x T6(x)=32x"-48x*+18x2-1 17(1) =644?-11285+56×3-75
```

Table 4,11 Chebyshev Polynomials To (x) through T (x)

our task is to follow Chebyshev's derivation on how to select the set of nodes (*x)k=0 that minimizes max-1sxs1l|@(x)|). This leads us to a discussion of Chebyshev polynomials and some of their properties. To begin, the first eight Chebyshev polynomials

## Properties of Chebysher Polynomials

## Property 1. Recurrence relation

Chehyshev polynomials can be generated in the following way. Set To(x) = 1 and Ti. 1 = x and use the recurrence relation

<!-- formula-not-decoded -->

## Property 2. Leading Coefficient

The coefficient of x"in TN (x) is 2N-1 when N≥ 1.

## Property 3. Symmetry

When N= 2M, TzM (x) is an even function, that is,

<!-- formula-not-decoded -->

When N= 2M + 1, T2m+1(x) is an odd function, that is,

<!-- formula-not-decoded -->

## Property 4. Trigonometric Representation on 1-1, 1]

<!-- formula-not-decoded -->

<!-- image -->

## Property 5. Distinct Zeros in [-1, 1]

TN (x) has N distinct zeros x* that lie in the interval [-1, 1] (see Figure 4.15):

<!-- formula-not-decoded -->

These values are called the Chebyshev abscissas (nodes).

## Property 6. Extreme Values

<!-- formula-not-decoded -->

Property 1 is often used as the definition for higher-order Chebyshev polynomials. Let us show that T3(x) = 2xT2(x) - Tl(x). Using the expressions for TI (x) and Tz(x) in Table 4.11, we obtain

<!-- formula-not-decoded -->

Property 2 is proved by observing that the recurrence relation doubles the leading coefficient of Tv-, (x) to get the leading coefficient of TN (x).

The proof of property 4 uses the trigonometric identity operty 3 is established by showing that T2m (x) involves only even powers of d T2M +1 (x) involves only odd powers of x. The details are left for the read

<!-- formula-not-decoded -->

Substitute cos(20) = 2 cos' (0) - 1 and sin(20) = 2 sin(9) cos(9) and get cos(kA) = 2 cos(0) (cos(9) cos((k - 2)0) - sin(9) sin((k -. 2)0)) - cos((k - 2)0)

-

...

SEC. 4.5 CHEBYSHEV POLYNOMIALS

which is simplified as

<!-- formula-not-decoded -->

Finally, substitute A = arccos(x) and obtain

<!-- formula-not-decoded -->

The first lwo Chebyshev polynamials are To(x) = cos(O arccos(x)) = 1 and FI(x) = cos(1 arccos(x)) = x. Now assume that Tx (x) = cos(k arccos(x)) fork = 2 3,.... N - 1. Formula (3) is used with (9) to establish the general case:

<!-- formula-not-decoded -->

Properties 5 and 6 are consequences of Property 4.

## Minimax

The Russian mathematician Chebyshev studied how to minimize the upper bound for IEN(.x)|. One upper bound can be formed by taking the product of the maximum value of O(x)| over all x in [-1, 1] and the maximum value |f(N+1) (x)/(N + 1)!| over all.r in [-1, 1]. To minimize the factor max (|@(x)|), Chebyshev discovered that xo. x/.... xN should be chosen so that O(x) = (1/2") TN+1 (x).

Ton (), md 6 A aum hl pors biec eo o l postiehode tor eol i 1. . the polynomial T(x) = TN+1 (x)/2N is the unique choice that has the property

<!-- formula-not-decoded -->

Moreover,

<!-- formula-not-decoded -->

Proof. The proof can be found in Reference [29).

```
L,0(x)=-0.06250000+0.06250000x +0.56250000x2-0.56250000x3 L3,1 (x) = 0.56250000-1.68750000x-0.56250000x? +1.68750000x3 L3.2(x) = 0.56250000+ + -1.68750000x3 L3,3(x) =-0.06250000-0.06250000x+0.56250000x2+0.56250000x3
```

Table 4.12 Lagrange Coefficient Polynomials Used to Form Ps (x) Based on Equally Spaced Nodes xx = - 1 + 2k/3

The consequence of this result can be stated by saying that, for Lagrange interpolation f(x) = PN (x) + EN(x) on [-1, 1], the minimum value of the error bound

<!-- formula-not-decoded -->

i achieved When the nodes {*k} are the Chebyshev abscissas of TN+1(x). As an il astration, we look at the Lagrange coefficient polynomials that are used in formin P3(x). First we use equally spaced nodes and then the Chebyshev nodes. Recall that the Lagrange polynomial of degree N = 3 has the form

<!-- formula-not-decoded -->

## Equally Spaced Nodes

If f(x) is approximated by a polynomial of degree at most N = 3 on [-1, 1], the equally spaced nodes x0 = -1, xy = -1/3, x2 = 1/3, and x3 = 1 are easy to use for calculations. Substitution of these values into formula (8) of Section 4.3 and simplifying will produce the coefficient polynomials L3,k (x) in Table 4.12.

## Chebysher Nodes

When f(x) is to be approximated by a polynomial of degree at most N = 3, using the Chebyshev nodes xo = cos(7л /8), x1 = cos(5л/8), x2 = cos(3л/8), and x3 = cos(T/8), the coefficient polynomials are tedious to find (but this can be done by a computer). The results after simplification are shown in Table 4.13.

Example 4.14. Compare the Lagrange polynomials of degree N = 3 for f(x) = e* that are obtained by using the coefficient polynomials in Tables 4.12 and 4.13, respectively. Using equally spaced nodes, we get the polynomial

<!-- formula-not-decoded -->

This is obtained by finding the function values

<!-- formula-not-decoded -->

```
C(x)=-0.10355339+0.11208538x +0.70710678x2 -0.76536686x3 C (x) = 0.60355339 - 1.57716102x - 0.70710678x? + 1.84775906x3 C2(x) = 0.60355339 + 1.57716102x - 0.70710678x2 — 1.84775906x3 C3(x) =-0.10355339-0.11208538x +0.70710678x2 + 0.76536686x3
```

Table 4.13 Coefficient Polynomials Used to Form Ps (x) Based on the Chebysher Nodes Ix = cos (7 - 2k)r /8)

and using the coefficient polynomials L3, k(x) in Table 4.12, and forming the linear combination

<!-- formula-not-decoded -->

Similarly, when the Chebyshey nodes are used, we obtain

<!-- formula-not-decoded -->

Notice that the coefficients are different from those of P(x). This is a consequence of using different nodes and function values:

<!-- formula-not-decoded -->

Then the alternative set of coefficient polynomials C+ (r) in Table 4.13 is used to form the linear combination

V (x) = 0.39697597Co(x) + 0.68202877C1 (x) + 1.46621380C2(x) + 2.51904417C3(x).

For a comparison of the accuracy of P(x) and V (x), the error functions are graphed in Figure 4.16(a) and (b), respectively. The maximum enor let - P(x)| occurs at x =

<!-- formula-not-decoded -->

The maximum error le* - V (x)| occurs at x = 1, and we get

<!-- formula-not-decoded -->

Notice that the maximum error in V (x) is about two-thirds the maximum error in P(x). Also, the error is spread out more evenly over the interval.

<!-- image -->

(a)

Figure 4.16 (a) The error function y = e* - P(x) for Lagrange approximation over | - 1, 1] (b) The error function y = e* - V (x) for Lagrange approximation over [-1, 1].

## Runge Phenomenon

We now look deeper to see the advantage of using the Chebyshev interpolation nodes. Consider Lagrange interpolating to f(x) over the interval [-1, 1] based on equally spaced nodes. Does the error EN(x) = f(x) - PN(x) tend to zero as N increases? For functions like sin(x) or e", where all the derivatives are bounded by the same constant M, the answer is yes. In general, the answer to this question is no, and it is easy to find functions for which the sequence (PN(x)) does not converge. If f(x) = 1/(1 + 12x2), the maximum of the error term EN(x) grows when N → oo. This nonconvergence is called the Runge phenomenon (see Reference [90], pp. 275-278). The Lagrange polynomial of degree 10 based on 11 equally spaced nodes for this function is shown in Figure 4.17(a). Wild oscillations occur near the end of the interval. If the number of nodes is increased, then the oscillations become larger. This problem occurs because the nodes are equally spaced!

If the Chebyshev nodes are used to construct an interpolating polynomial of degree 10 to f(x) = 1/(1 + 12x'), the error is much smaller, as seen in Figure 14.17(b). Under the condition that Chebyshev nodes be used, the error Ev (x) will go to zero as N → ∞o. In general, if f(x) and f'(x) are continuous on [-1, 1], then it can be proved that Chebyshev interpolation will produce a sequence of polynomials ( PN(x)! that converges uniformly to f(x) over [-1, 1].

## Transforming the Interval

Sometimes it is necessary to take a problem stated on an interval [a, b] and reformulate the problem on the interval [c, d] where the solution is known. If the approximation Pv(x) to f(x) is to be obtained on the interval [a, b], then we change the variable

<!-- image -->

so that the problem is reformulated on [-1, 1]:

<!-- formula-not-decoded -->

where a ≤x = band -1 ≤ 1≤1.

The required Chebyshey nodes of TN+1 (t) on [-1, 1] are

<!-- formula-not-decoded -->

and the interpolating nodes on [a, b] are obtained by using (12):

<!-- formula-not-decoded -->

Theorem 4.7 (Lagrange-Chebyshev Approximation Polynomial). Assume that PN (x) is the Lagrange polynomial that is based on the Chebyshev nodes given in (14). If fE CN+'[a, b], then

<!-- formula-not-decoded -->

Example 4.15. For f(x) = sin(x) on (0, r/4), find the Chebyshev nodes and the error bound (15) for the Lagrange polynomial Ps (x).

Formulas (12) and (13) are used to find the nodes;

<!-- formula-not-decoded -->

## Orthogonal Property

In Example 4.14, the Chebyshev nodes were used to find the Lagrange interpolating polynomial. In general, this implies that the Chebyshev polynomial of degree N can be obtained by Lagrange interpolation based on the N + 1 nodes that are the N + 1 zeros of Tv-. (x). However, a direct approach to finding the approximation polynomial is to express Pv (x) as a linear combination of the polynomials T* (x), which were given in Table 4.11 Therefore, the Chebyshev interpolating polynomial can be written in the

<!-- formula-not-decoded -->

The coefficients (ck) in (16) are easy to find. The technical proof requires the use of the following orthogonality properties. Let

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Property 4 and the identities (18) and (20) can be used to prove the following theorem.

Theorem 4.8 (Chebyshev Approximation). The Chebyshev approximation polynomial Pv (x) of degree ≤ N for f(x) over (-1, 1] can be written as a sum of {T; (x)}:

<!-- formula-not-decoded -->

The coefficients (cj) are computed with the formulas

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Example 4.16. Find the Chebyshey polynomial P3(x) that approximates the function f(x) = e* over 1-1, 1].

COS(r (2k + 1)/8) fork = 0, 1, 2, 3.

<!-- formula-not-decoded -->

Therefore, the Chebyshev polynomial Ps (x) for e* is

<!-- formula-not-decoded -->

If the Chebyshev polynomial (24) is expanded in powers of x, the result is

<!-- formula-not-decoded -->

which is the same as the polynomial V (x) in Example 4.14. If the goal is to find the Chebyshev polynomial, formulas (22) and (23) are preferred.

## MATLAB

The following program uses the eval command instead of the feval command use. in earlier programs. The eval command interprets a MATLAB text string as an ex pression or statement. For example, the following commands will quickly evaluat. cosine at the values x = k/10 for k = 0, 1,..., 5:

- &gt; X=0:.1:.5;
- » eval ('cos (x) ')

## ans =

- 1.0000 0.9950 0.9801 0.9553 0.9211 0.8776

Program 4.3 (Chebyshev Approximation). To construct and evaluate the Chebyshev interpolating polynomial of degree N over the interval [-1, 1], where

<!-- formula-not-decoded -->

## is based on the nodes

<!-- formula-not-decoded -->

function [C,X,Y]=cheby (fun, n, a, b)

```
%Input - fun is the string function to be approximated % - N is the degree of the Chebyshev interpolating % polynomial % - a is the left end point % - b is the right end point %Output - C is the coefficient list for the polynomial % - X contains the abscissas - Y contains the ordinates if nargin==2, a=-1;b=1; end d=pi/(2*n+2); C-zeros (1,n+1); for k=1:n+1 X (k)=cos ((2*k-1)*d) ; end X=(b-a)*X/2+ (a+b)/2; x=X; Yueval (fun); for k *1:n+1 z=(2*#-1)*d; for j=1:n+1
```

<!-- formula-not-decoded -->

## Exercises for Chebyshev Polynomials (Optional)

1. Use property 1 and
2. (a) construct Ta(x) from I3(x) and T2(x).
3. (b) construct Is(x) from T4(x) and T3 (x).
2. Use property 1 and
5. (b) construct T7(x) frum T6(x) and Ts(x).
6. (a) construct T6 (x) from Is (x) and T4(x).
3. Use mathernatical induction to prove propenty 2.
4. L'se mathernatical induction to prove property 3.
5. Find the maximum and mirimum values of T2(x).
6. Find the maximum and minimum values of T; (r). Hint. TK1/2) = 0 and T"(-1/2) = 0.
7. Find the maximum and minimum values of Tarr). Hirt. T(0) = 0, T.(2-1/2) = 0. and T:(-2-12, - 0.
8. Let / (x) = sin(x) on 1-1, 1?.
13. (a) Lise the coefficient polynomials in Table 4.13 to obtain the Lagrange-Chebysher polynomial approximation P3 (x).
14. (b) Find the error bound for | sin(x) - Per)i.
9. Let f(x) = In(x+2) on 1-1.1.
16. (a) L'se the coefficient polynomials in Table 4. 13 to obtain the Lagrange-Chebysher
17. iIf. The Lagrange polynomial of degree N = 2 has he form

<!-- formula-not-decoded -->

If the Chebyshev nodes x0 = cos(5л/6), x1 = (), and x2 = cos(J/6) are used, show

that the coefficient polynomials are

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## 11. Let f(x) = cos(x) on [-1, 1].

- (a) Use the coefficient polynomials in Exercise 10 to get the Lagrange-Chebysher polynomial approximation P2(x).
- (b) Find the error bound for | cos(x) - P2 (x)|.

12. Let f(x) = e* on [-1, 1].

- (a) Use the coefficient polynomials in Exercise 10 to get the Lagrange-Chebyshei polynomial approximation P2 (x).
- (b) Find the error bound for le" - P2 (x)l.

In Exercises 13 through 15, compare the Taylor polynomial and the Lagrange-Chebysher approximates to f(x) on [-1, 1]. Find their error bounds.

13. f(x) = sin(x) and N = 7; the Lagrange-Chebyshev polynomial is

<!-- formula-not-decoded -->

14. f(x) = cos(x) and N = 6; the Lagrange-Chebyshev polynomial is

<!-- formula-not-decoded -->

15. f(x) = er and N = 7; the Lagrange-Chebyshev polynomial is

<!-- formula-not-decoded -->

16. Prove equation (18).

17. Prove equation (19).

## Algorithms and Programs

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

3. f(x) = cOs(x)
5. f(x) = (* + 2)1/2

<!-- formula-not-decoded -->

6. f(x) = (* + 2) (*+2)

7. Use Program 4.3 (N = 5) to obtain an approximation for fó cos(x) dx.

## 4.6 Padé Approximations

In this section we introduce the notion of rational approximations for functions. The function f(x) will be approximated over a small portion of its domain. For example, if f(x) = cos(x), it is sufficient to have a formula to generate approximations on the nterval [0, J / 2]. Then trigonometric identities can be used to compute cos(x) for an ralue x that lies outside [0, T/2]

A rational approximation to f(x) on la, b] is the quotient of two polynomials PN(X) and OM (x) of degrees N and M, respectively. We use the notation RN. M (x) 10 denote this quotient:

<!-- formula-not-decoded -->

Our goal is to make the maximum error as small as possibie. For a given amount f computational effort, one can usually construct a rational approximation that has maller overall error on [a, b] than a polynomial approximation. Our development i an introduction and will be limited to Padé approximations.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

The polynomials in (2) and (3) are constructed so that f(x) and Rv.M (x) agree at * = 0 and their derivatives up to N + M agree at x = O. In the case Co(x) = 1, the provision listen a a and i s) have the same degreed when Py tras degree one higher than OM (x).

Notice that the constant coefficient of Om is q0 = 1. This is permissible, because it cannot be 0 and Rv.M (x) is not changed when both PN (x) and OM (x) are divider by the same constant. Hence the rational function Rv,M (x) has N + MI + 1 unknow coefficients. Assume that f(x) is analytic and has the Maclaurin expansion

<!-- formula-not-decoded -->

and form the difference f(x) OM (x) - PN(x) = Z(x):

<!-- formula-not-decoded -->

The lower index j = M + N + 1 in the summation on the right side of (5) is chosen because the first N + M derivatives of f(x) and RN.M (x) are to agree at x = 0.

When the left side of (5) is multiplied out and the coefficients of the powers of are set equal to zero for k = 0, 1,..., N + M, the result is a system of N + M † ' linear equations:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Notice that in each equation the sum of the subscripts on the factors of each product is the same, and this sum increases consecutively from 0 to N + M. The M equations in (7) involve only the unknowns q1, 92,.... am and must be solved first. Then the equations in (6) are used successively to find po, PI,..., PN.

Example 4.17. Establish the Padé approximation

<!-- formula-not-decoded -->

If the Maclaurin expansion for cos(x) is used, we will obtain nine equations in nine Instead, notice that both cos(x) and R4.4(x) are even functions and involve powers of x?. We can simplify the computations if we start with f(x) = cos(x"/2):

See Figure 4.18 for the graphs of cos(x) and R4.4 (x) over [-5, 51.

<!-- formula-not-decoded -->

In this case, equation (5) becomes

<!-- formula-not-decoded -->

<!-- image -->

-1.0-

Figure 4.18 The graph of y = cos(r) and its Padé approximation R4,4(x).

When the coefficients of the first five powers of x are compared, we get the following sysiem of linear equations:

<!-- formula-not-decoded -->

The last wo equations in (10) must he solved first. They can be rewritten in a form that is easy to solve:

<!-- formula-not-decoded -->

First find q2 by adding the equations; then find qu

<!-- formula-not-decoded -->

Now the fist three equations of (10) are used. It is obvious that po = 1, and we can

use qi and 42 in (11) to solve for pi and p2:

<!-- formula-not-decoded -->

Now use the coefficients in (11) and (12) to form the rational approximation to f(x):

<!-- formula-not-decoded -->

Since cos(x) = f(x), we can substitute x? for * in equation (13) and the result is the formula for R4,4 (x) in (8).

## Continued Fraction Form

The Padé approximation R4.4 (x) in Example 4.17 requires a minimum of 12 arithmetic operations to perform an evaluation. It is possible to reduce this number to seven bi the use of continued fractions. This is accomplished by starting with (8) and findin the quotient and its polynomial remainder.

<!-- formula-not-decoded -->

The process is carried out once more using the term in the previous remainder. The result is

<!-- formula-not-decoded -->

The fractions are converted to decimal form for computational purposes and we obtair.

<!-- formula-not-decoded -->

-

Figure 4.19 (a) Graph of the error ER (x) = cos(x) - R4,4 (x) for the Padé approxima ion Ra, 4 (x). (b) Graph of the error Ep (x) = cos(x) - P6(x) for the Taylor approximatio P6(x).

<!-- image -->

To evaluate (14), first compute and store x?, then proceed from the bottom right term in the denominator and tally the operations: addition, division, addition, addition, division, and subtraction. Hence it takes a total of seven arithmetic operations to evaluate

We can compare R4,4(x) with the Taylor polynomial P6(x) of degree N = 6, which requires seven arithmetic operations to evaluate when it is written in the nested

<!-- formula-not-decoded -->

The graphs of ER(x) = cos(x) - R4.4(x) and Ep(x) = cos(x) - Po(x) over (-1, 1] for P6(x). The Padé approximation outperforms the Taylor approximation better on smaller intervals, and over I-0.1, O.1] we find that Ep(0.1) = -0.0000000004 and Ep (0.1) = 0.0000000966, so the magnitude of the error for R4.4(x) is about 0.384%

## Exercises for Padé Approximations

1. Establish the Padé approximation:

<!-- formula-not-decoded -->

2. (a) Find the Padé approximation R1,1(x) for f(x) = In(1 + x)/x. Hint. Start 111/ the Maclaurin expansion:

<!-- formula-not-decoded -->

- (b) Use the result in part (a) to establish the approximation

<!-- formula-not-decoded -->

3. (a) Find R1,1 (x) for / (x) = tan(x'/2)/xl/2, Hint. Start with the Maclauri sion:

<!-- formula-not-decoded -->

- (b) Use the result in part (a) to establish the approximation

<!-- formula-not-decoded -->

4. (a) Find R1 (x) for f(x) = arctan(x/2)/x/2, Hint. Start with the Maclaur , expansion:

<!-- formula-not-decoded -->

- (b) Use the result in part (a) to establish the approximation

<!-- formula-not-decoded -->

- (e) Express the rational function R3.2(x) in part (b) in continued fraction form.
5. (a) Establish the Padé approximation:

<!-- formula-not-decoded -->

- (b) Express the rational function R2.2(x) in part (a) in continued fraction form.
6. (a) Find the Padé approximation R2, 2(x) for f(x) = In(1 + x) /x. Hint. Start with the Maclaurin expansion:

<!-- formula-not-decoded -->

- (b) Use the result in part (a) to establish

<!-- formula-not-decoded -->

- (c) Express the rational function R3,2(x) in part (b) in continued fraction form.
- (a) Find R2, 2(x) for f(x) = can(x/2)/x'12. Hint. Start with the Maclaurin expan-

<!-- formula-not-decoded -->

- (b) Use the result in part (a) to establish

<!-- formula-not-decoded -->

- (c) Express the rational function Rs,4(x) in part (b) in continued fraction form.
3. (2) Find Rin() for /(8) = arcian 13/812. Hine. Start with the Mackurin

<!-- formula-not-decoded -->

- (b) Use the result in part (a) to establish

<!-- formula-not-decoded -->

- (c) Express the rational function Rs,4(x) in part (b) in continued fraction form.
9. Establish the Padé approximation:

<!-- formula-not-decoded -->

10. Establish the Padé approximation:

<!-- formula-not-decoded -->

## Algorithms and Programs

1. Compare the following approximations to f(x) = e*.

<!-- formula-not-decoded -->

- (a) Plot f(x), T6(x), and R2,2(x) on the same coordinate system.
- Determine the maximum error that occurs when f(x) is approximate: T6(x) and R2.2 (x), respectively, over the interval (-1, 1].
2. Compare the following approximations to f(x) = In(1 + x).

<!-- formula-not-decoded -->

- (a) Plot f(x), Is(x), and R3,2(x) on the same coordinate system.
- (b) Determine the maximum error that occurs when f(x) is approximate.!. 1i Ts(x) and R3.2(x), respectively, over the interval [-1, 1].
3. Compare the following approximations to f(x) = tan(x)./

<!-- formula-not-decoded -->

- (a) Plot f(x), To(x), and Rs.4(x) on the same coordinate system.
- Determine the maximum error that occurs when f(x) is approximated with To(x) and Rs 4(x), respectively, over the interval [-1. 11.
4. Compare the following Padé approximations to f(x) = sin(x) over the interval [-1.2, 1.2].

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

- (a) Plot f(x), Rs,4(x), and R7.o(x) on the same coordinate system.
- (b) Determine the maximum error that occurs when f(x) is approximated with R5.4 (x) and R7.6(x), respectively, over the interval [-1.2. 1.21.

-

5. (a) Use equations (6) and (7) to derive R6,6(x) and R8,8(x) for f(x) = cos(x) over the interval [-1.2, 1.2].
2. (c) Determine the maximum error that occurs when f(x) is approximated with R6. (x) and R3,8(x), respectively, over the interval i - 1.2, 1.2].
3. (b) Plot f(x), R6.6(x), and Rs,8 (x) on the same coordinate system.

<!-- image -->

## Curve Fitting

Mercury, Venus, Earth, and Mars, are (58, 88), (108, 225), (150, 365), and (228, 687). and the coefficient C obtained from the method of least squares is C = 0.199769. The

<!-- image -->

## 5.1 Least-squares Line

Usually, a class of allowable formulas is chosen and then coefficients must be deter-

<!-- formula-not-decoded -->

In Chapter 4 we saw how to construct a polynomial that passes through a set of

<!-- formula-not-decoded -->

where ek is the measurement error.

How do we find the best linear approximation of the form (1) that goes near (not always through) the points? To answer this question, we need to discuss the errors (also called deviations or residuals):

<!-- formula-not-decoded -->

• Tease i res on ten ese with the residens in 3 to mese how

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

poith re i example shows how to apply these norms when a function and a set of

-

Example, Calculations for Finding Es) and Eat for

| Ук        | lex!   |   Fin |
|-----------|--------|-------|
| 10.0 10.2 | 0.2    |  0.04 |
| 9.0 8.6   | 0.4    |  0.16 |
| 7.0 7.0   | 0.0    |  0    |
| 5.4 3.8   | 0.4    |  0.16 |
| 3.0       | 0.2    |  0.04 |
| 22        | 0.8    |  0.64 |
| -10       | 0.6    |  0.36 |
| 0.0 -1.0  | D.0    |  0    |
|           |        |  1.4  |

Example 5.1. Compare the maximum error, average error, and rms error for the lineur pproximation y = f(x) = 8.6 - 1.6x to the data points (-1, IO), (0, 9), (1, 7), (2, i 3.4). (4.3), (5.0), and (6. -1)

The errors are found using the values fox f(xx) and ex given in Table 5.1.

- (7) Ex (f) = max (0.2, 0.4, 0.0,0.4.0.2,0.8,0.6, 0.0) = 0.8,

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Finding the Least-squares Line

Let (k, Yx)|, be a set of N points, where the abscissas (k) are distinct. The leastsquares line y = f(x) = Ax + B is the line that minimizes the root-mean-square error

The quantity Ez(f) will be a minimum if and only if the quantity N(Ez(f))? = Tin(te sur or he squares of te vertical lisances from the points to the tie. The next result explains this process.

<!-- image -->

Theorem 5.1 (Least-squares Line). Suppose that ((xx, yk)|=, are N points, where the abscissas (xx/f=, are distinct. The coefficients of the least-squares line

<!-- formula-not-decoded -->

are the solution to the following linear system, known as the normal equations:

<!-- formula-not-decoded -->

Proof. Geometrically, we start with the line y = Ax + B. The vertical distance dk rom the point (xx, yk) to the point (Jk, Axk + B) on the line is dx = |Axx + B - y see Figure 5.2). We must minimize the sum of the squares of the vertical distances dk

<!-- formula-not-decoded -->

The minimum value of E(A, B) is determined by setting the partial derivative E/aA and aE/aB equal to zero and solving these equations for A and B. Notice tha xx} and (yk) are constants in equation (11) and that A and B are the variables! Hol Axed, differentiate E(A. B) with respect to A. and ge

<!-- formula-not-decoded -->

Table 5.2 Obtaining the Coefficients for Normal Equations

|    |    |    | -   |
|----|----|----|-----|
| -1 | 10 |    | -10 |
|    | 9  |    |     |
|    | 7  | 1  | 7   |
|    | 5  |    | 10  |
| 3  |    | 9  | 12  |
|    |    | 16 |     |
| 5  | 0  | 25 |     |
| 6  | -1 | 36 | -6  |
| 20 | 37 | 92 | 25  |

Now hold A fixed and differentiate E(A, B) with respect to B and get

<!-- formula-not-decoded -->

Setting the partial derivatives equal to zero in (12) and (13), use the distriburive properties of summation to obtain

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Equations (14) and (15) can be rearranged in the standard form for a system and result in the normal equations (10). The solution to this system can be obtained by one of the techniques for solving a linear system from Chapter 3. However, the method employed in Program 5.1 translates the data points so that a well-conditioned matrix is employed (see exercises).

## Example 5.2. Find the least-squares line for the data points given in Example 5.1

The sums required for the normal equations (10) are easily obtained using the values in Table 5.2. The linear system involving A and B is

92A + 20B = 25

20A + 8B = 37.

<!-- image -->

The solution of the linear system is A 2 - 1.6071429 and B ~ 8.6428571. Therefore, the least-squares line is (see Figure 5.3)

<!-- formula-not-decoded -->

## The Power Fit y = ArM

Some situations involve f(x) = AxM , where M is a known constant. The example of planetary motion given in Figure 5.1 is an example. In these cases there is only one parameter A to be determined.

Theorem 5.2 (Power Fit). Suppose that |(xk, jk)I=, are N points, where the abscissas are distinct. The coefficient A of the least-squares power curve y = Ax' is given by

<!-- formula-not-decoded -->

Using the least-squares technique, we seck a minimum of the function E(A):

<!-- formula-not-decoded -->

In this case it will suffice to solve E' (A) = 0. The derivative is

<!-- formula-not-decoded -->

Table 5.3 Obtaining the Coefficient for a Power Fit

| Time, ik   | Distance, di   |         |        |
|------------|----------------|---------|--------|
| 0.200      | 0.1960         | 0.00784 | 0.0016 |
| 0.400      | 0.7850         | 0.1256  | 0.0256 |
| 0.600      | 1.7665         | 0.63594 | 0.1296 |
| 0.800      | 3.1405         | 2.00992 | 0.4096 |
| 1.000      | 4.9075         | 4.9075  | 1      |
|            |                | 7.6868  | 1.5664 |

Hence the coefficient A is the solution of the equation

<!-- formula-not-decoded -->

which reduces to the formula in equation (16).

Example 5.3. Students collected the experimental data in Table 5.3. The relation is d = 5817, where d is distance in meters and t is time in seconds. Find the gravitational constant g.

g = 2A = 9.7146 m/sec2 The coricient is A = 7.68680/1.564 = 49073, and we get d = 490731 and

The values in Table 5.3 are used to find the summations required in formula (16), where the power used is M = 2.

The following program for constructing a least-squares line is computationally stable: it gives reliable results in cases when the normal equations (10) are ill conditioned. The reader is asked to develop the algorithm for this program in Exercises 4 through 7.

Program 5.1 (Least-squares Line). To construct the least-squares line y = Ax + B that fits the N data points (x1, YI),..., (XN, YN).

function [A,B]=Isline (X,Y)

/Input - X is the 1xn abscissa vector

% - Y is the 1xn ordinate vector

%Output - A is the coefficient of x in Ax + B

% - B is the constant coefficient in Ax + B

xmean=mean (X) ;

ymean=mean (Y) ;

sumx2= (X-xmean) * (X-xmean) ';

sumxy= (Y-ymean) * (X-xmean)';

A=sumxy/sumx2;

В-умеап-А+xmean;

## Exercises for Least-squares Line

In Exercises 1 and 2, find the least-squares line y = f(x) = Ax + B for the data and calculate Ez(f)

3. a n careta fact: where wis line through the rin for the

| 1. (a)   |       |         | f (xx)    | (b)   |    | Ук   |        |
|----------|-------|---------|-----------|-------|----|------|--------|
|          | -2    |         |           |       | -6 | 7    | 7.0    |
|          |       | 2       |           |       | -2 |      | 4.6    |
|          | • -N  | 3       | 2.6       |       |    |      | 3.4    |
|          |       |         | 3.3       |       | 2  |      | 2.2    |
|          |       |         | 4.0       |       | 6  |      | -0.2   |
| (c)      |       |         |           |       |    |      |        |
|          |       | Ук      |           |       |    |      |        |
|          | -4    | -3      |           |       |    |      |        |
|          | -1    | - 1     |           |       |    |      |        |
|          |       |         | -0.2      |       |    |      |        |
|          |       | 0 -N    | 1.2       |       |    |      |        |
|          |       |         | 1.9       |       |    |      |        |
| 2. (a)   |       |         |           | (b)   |    |      |        |
|          |       |         | 5 (xx)    |       | *K |      | f (xx) |
|          | -4    |         | 0.44      |       | -6 |      | -6.00  |
|          | -2    |         | 3.34      |       | -2 |      | -2.84  |
|          |       |         | 6.24      |       |    | -1.7 | 1-1.26 |
|          | aNT   |         | 9.14      |       | 2  |      | 0.32   |
|          |       |         | 13.212.04 |       | 6  | 4.0  | 3.48   |
| (c)      |       |         |           |       |    |      |        |
|          | -8 -2 | 6.8 5.0 | 7.32 3.81 |       |    |      |        |
|          |       | 2.2     | 2.64      |       |    |      |        |
|          | 4     | 0.5     | 0.30      |       |    |      |        |
|          |       | -1.3    | -0.87     |       |    |      |        |

<!-- formula-not-decoded -->

4. Define the means i and I for the points ((Xk. y*)Ia, by

<!-- formula-not-decoded -->

Show that the point (I, y) lies on the least-squares line determined by the given set of points.

5. Show that the solution of the system in (10) is given by

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Hint. Use Gaussian elimination on the system in (10).

6. Show that the value of D in Exercise 5 is nonzero. Hint Show that D = NIN| (xx-I)?.
1. Show that the coefficients A and B for the least-squares line can be computed i follows. First compute the means I and y in Exercise 4, and then perform the calcu lations:

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

Hint. Use Xx= xx- I, Yx = yk-J and first find the line Y = AX.

8. Find the power fits y = Ax? and y = Bx? for the following data and use E2(f) to determine which curve fits best.

(a)

|     |   Ук |     | Ук              |
|-----|------|-----|-----------------|
| 2   |  5.1 | 2.0 | 5.9             |
| 2.3 |  7.5 | 23  | 8.3             |
| 2.6 | 10.6 |     | 2.6 - 10.7      |
| 2.9 | 14.4 | 2.9 | 13.7            |
| 3.2 | 19   |     | 3.2 &#124; 17.0 |

9. Find the power fits y = A/x and y = B /x2 for the following data and use Ez(f) 10 determine which curve fits best.

(a)

|     |     |     |   Ук |
|-----|-----|-----|------|
| 0.5 | 7.1 | 0.7 |  8.1 |
| 0.8 | 4.4 | 0.9 |  4.9 |
| 1.1 | 3.2 | 1.1 |  3.3 |
| 1.8 | 1.9 | 1.6 |  1.6 |
| 4   | 0.9 | 3   |  0.5 |

10. (a) Derive the normal equation for finding the least-squares linear fit through the origin y = Ax.
2. Derive the normal equation for finding the least-squares power fit y = Ax?.
3. (c) Derive the normal equations for finding the least-squares parabola y = Ax? + B.
11. Consider the construction of a least-squares line for each of the sets of data points determined by SN = 1#. (A))E where N = 2, 3. 4,.... Note that, for each value of N the points in Sy all lie on the graph of f(x) = x? over the closed interval 10, 1]. Let IN and IN be the means for the given data points (see Exercise 4). Let f ›e the mean of the values of x in the interval [0, 1], and let y be the mean (average value of f(x) = x? over the interval [0, 1]
5. (a) Show limN →00 IN = F.
6. (b) Show limN→00 IN = j.
12. Consider the construction of a least-squares line for each of the sets of data points:

or N = 2,3, 4,.... Assume that y = f(x) is an integrable function over the close iterval [a, b]. Repeat parts (a) and (b) from Exercise 1:

## Algorithms and Programs

1. Hooke's law states that F = kx, where F is the force (in ounces) used to stretch a spring and x is the increase in its length (in inches). Use Program 5.1 to find an approximation to the spring constant k for the following data.
2. Write a program to find the gravitational constant g for the following sets of data. Us. the power fit that was shown in Example 5.3.

| (a)   |                 | (b)   | Joke   | Fix             |
|-------|-----------------|-------|--------|-----------------|
| 0.2   | 3.6             |       | 0.2    | 5.3             |
| 0.4   | 7.3             |       |        | 0.4 &#124; 10.6 |
|       | 0.6 10.9        |       |        | 0.6 &#124; 15.9 |
| 0.8   | 14.5            |       | 0.8    | 21.2            |
|       | 1.0 &#124; 18.2 |       |        | 1.0 &#124; 26.4 |

(a)

|   Time, ik |   Distance, dk |   (b) Time, Ik |   Distance, dk |
|------------|----------------|----------------|----------------|
|        0.2 |         0.196  |            0.2 |         0.1965 |
|        0.4 |         0.7835 |            0.4 |         0.7855 |
|        0.6 |         1.763  |            0.6 |         1.7675 |
|        0.8 |         3.1345 |            0.8 |         3.142  |
|        1   |         4.8975 |            1   |         4.9095 |

3. The following data give the distances of the nine planets from the sun and their side real period in days.

| Planet   |   Distance from sun (km x 106) | Sidereal period (days)   |
|----------|--------------------------------|--------------------------|
| Mercury  |                          57.59 | 87.99                    |
| Venus    |                         108.11 | 224.70                   |
| Earth    |                         149.57 | 365.26                   |
| Mars     |                         227.84 | 686.98                   |
| Jupiter  |                         778.14 | 4,332.4                  |
| Saturn   |                        1427    | 10,759                   |
| Uranus   |                        2870.3  | 30,684                   |
| Neptune  |                        4499.9  | 60.188                   |
| Pluto    |                        5909    | 90,710                   |

\_\_-

Modify your program from Problem 2 to also calculate Ez(f). Use it to find the power fit of the form y = Cx 3/2 for (a) the first four planets and (b) all nine planets.

4. (a) Find the least-squares line for the data points/(x)) where xx= (0.1) and ye = xx + cos(k /2).
2. (b) Calculate Ez(f).
3. (c) Plot the set of data points and the least-squares line on the same coordinate system.

## 5.2 Curve Fitting

## Data Linearization Method for y = CeAx

Suppose that we are given the points (21, V1), (x2, y2),.... (XN, YN) and want to fit an exponential curve of the form

<!-- formula-not-decoded -->

The first step is to take the logarithm of both sides:

<!-- formula-not-decoded -->

Then introduce the change of variables:

<!-- formula-not-decoded -->

This results in a linear relation between the new variables X and Y:

<!-- formula-not-decoded -->

The original points (*k- yk) in the xy-plane are transformed into the points (Xx, Yk) = (Ix, In(yk)) in the XY-plane. This process is called data linearization. Then the leastsquares line (4) is fit to the points ((Xx, Yx)). The normal equations for finding A and

<!-- formula-not-decoded -->

After A and B have been found, the parameter C in equation (I) is computed:

<!-- formula-not-decoded -->

Example 5.4. Use the data linearization method and find the exponential fit y = CeAx for the five data points (0, 1.5), (1, 2.5), (2, 3.5), (3, 5.0), and (4,7.5). Apply the transformation (3) to the original points and obtain

<!-- formula-not-decoded -->

These transformed points are shown in Figure 5.4 and exhibit a linearized form. The equa tion of the least-squares line Y = AX + B for the points (7) in Figure 5.4 is

<!-- formula-not-decoded -->

<!-- image -->

Table 5.4 Obtaining Coefficients of the Normal Equations for the Transformed Data Points

|                     |             |                     | Ук = In (yk)      |                      | XXYK                                         |
|---------------------|-------------|---------------------|-------------------|----------------------|----------------------------------------------|
| 2.0 1.0 2.0 3.0 4.0 | 1.5 2.5 3.5 | 0.0 1.0 2.0 3.0 4.0 | 0.405465 0.916291 | 0.0 1.0 4.0 9.0 16.0 | 0.000000 0.916291 2.505526 4.828314 8.059612 |
|                     |             | 10.0 =[Xk           | 6.198860 =[Yk     | - 202                | 16.309743                                    |

Calculation of the coefficients for the normal equations in (5) is shown in Table 5.4. The resulting linear system (5) for determining A and B is

<!-- formula-not-decoded -->

The solution is A = 0.3912023 and B = 0.457367. Then C is obtained with the calculation C = e0.457361 = 1.579910, and these values for A and C are substituted into equation (1) to obtain the exponential fit (see Figure 5.5):

<!-- formula-not-decoded -->

...

<!-- image -->

## Nonlinear Least-squares Method for y = CeAx

Suppose that we are given the points (21, YI), (X2, Y2), .... (XN, YN) and want to fit an exponential curve:

<!-- formula-not-decoded -->

The nonlinear least-squares procedure requires that we find a minimum of

<!-- formula-not-decoded -->

The partial derivatives of E(A, C) with respect to A and Care

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

When the partial derivatives in (13) and (14) are set equal to zero and then simplified, the resulting normal equations are

<!-- formula-not-decoded -->

The equations in (15) are nonlinear in the unknowns A and C and can be solved using Newton's method. This is a time-consuming computation and the iteration involved requires good starting values for A and C. Many software packages have a built-in minimization subroutine for functions of several variables that can be used to minimize E(A, C) directly, For example, the Nedler-Mead simplex algorithm can be used to minimize (12) directly and bypass the need for equations (13) through (15).

Example 5.5. Use the least-squares method and determine the exponential fit y = CeA for the five data points (0, 1.5), (1, 2.5), (2, 3.5), (3, 5.0), and (4, 7.5).

For this solution we must minimize the quantity E(A, C), which is

<!-- formula-not-decoded -->

We use the fmina command in MATLAB to approximate the values of A and C that n..r. mize E(A, C). First we define E(A, C) as an M-file in MATLAB.

```
function z-E(u) z= (C-1.5). (C-1.5). (C.*exp(A)-2.5). (C.*exp(A)-2.5).~2+(C.*exp(2+A)-3.5).-2t... (C. *exp (3*A)-5.0). "2+ (C.*exp(4*A)-7.5). "2;
```

Using the fmins command in the MATLAB Command Window and the initial values A = 1.0 and C = 1.0, we find

```
»Imins ('E', [1 1]) ans = 0. 38357046980073 1.61089952247928
```

Thus the exponential fit to the five data points is

<!-- formula-not-decoded -->

A comparison of the solutions using data linearization and nonlinear least squares is given in Table 5.5. There is a slight difference in the coefficients. For the purpose ot interpolation it can be seen that the approximations differ by no more than 2% over the interval [0, 4] (see Table 5.5 and Figure 5.6). If there is a normal distribution of the errors in the data, (17) is usually the preferred choice. When extrapolation beyond the range of the data is made, the two solutions will diverge and the discrepancy increases to about t', when x = 10.

## Transformations for Data Linearization

The technique of data linearization has been used by scientists to fit curves such is y = CelAx), y = A In(x) + B, and y = A/x + B. Once the curve has been chosen. a suitable transformation of the variables must be found so that a linear relation is

...

Table 5.5 Comparison of the Two Exponential Fits

|    |     |   1.5799e0.39120x | 1.6109, 0.38357x   |
|----|-----|-------------------|--------------------|
|  0 |     |            1.5799 | 1.6109             |
|  1 |     |            2.3363 | 2.3640             |
|  2 | 3.5 |            3.4548 |                    |
|  3 | 5.0 |            5.1088 |                    |
|  4 | 7.5 |            7.5548 |                    |
|  5 |     |           11.1716 | 10.9644            |
|  6 |     |           16.5202 | 16.0904            |
|  7 |     |           24.4293 | 23.6130            |
|  8 |     |           36.125  | 34.6527            |
|  9 |     |           53.4202 | 50.8535            |
| 10 |     |           78.9955 | 74.6287            |

<!-- image -->

obtained. For example, the reader can verify that y = D/(x + C) is transformed ino a linear problem Y = AX + B by using the change of variables (and constants) x = xy, Y' = y, C = -1/A, and D = -B/A. Graphs of several cases of the possibilities for the curves are shown in Figure 5.7, and other useful transformations

## Linear Least Squares

The linear least-squares problem is stated as follows. Suppose that N data points (all and a set of M linear independent functions {f; (x)) are given. We want

Figure 5.7 Possibilities for the curves used in "data linearization".

<!-- image -->

Table 5.6 Change of Variable(s) for Data Linearization

| Function, y = f (I)                                                                                     | Linearized form, Y = At + B                                                                                                                 | Change of variable(s) and constants                                                                                                                                                               |
|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| y= * + B y =- I+C y=Ax+B y=Ax+B y = A In(x) + B y = CeAx y = C*A y = (Ax + B)-2 y = Cxe-Dx L y= I+ Cetx | Y=AL • + B 1= Ax+B =A- +B y = A In(x) +B In(y) = Ax + In(C) In(y) = A In(x) + In(C) y-1/2 = Ax + B I (") = - Dx + In(C) 1 - 1) = Ax + In(C) | X = xy, Y = y C = - A•D=-B X=x,Y=. 1 y X= In(x), Y = y X =x, Y = In(y) C= eB X = In(x), Y = In (y) C=eB X =x, Y = y-1/2 x =x, X = In (f C= eB, D=-A C = eB and L is a constant that must be given |

to find M coefficients (cj) so that the function f(x) given by the linear combination

<!-- formula-not-decoded -->

will minimize the sum of the squares of the errors

<!-- formula-not-decoded -->

For E to be minimized it is necessary that each partial derivative be zero (i.e., aE/ac; = 0 for i = 1,2,..., M), and this results in the system of equations

<!-- formula-not-decoded -->

Interchanging the order of the summations in (20) will produce an M1 × M system of linear equations where the unknowns are the coefficients (c). They are called the normal equations:

<!-- formula-not-decoded -->

## The Matrix Formulation

Although (21) is easily recognized as a system of M linear equations in M unknowns, one must be clever so that wasted computations are not performed when writing the system in matrix notation. The key is to write down the matrices F and F' as follows:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Consider the product of F' and the column matrix Y:

<!-- formula-not-decoded -->

The element in the ith row of the product F'Y in (22) is the same as the ith element in he column matrix in equation (21); that is,

<!-- formula-not-decoded -->

Now consider the product F' F, which is an M × M matrix:

F'F=

<!-- formula-not-decoded -->

The element in the ith row and jth column of t' F is the coefficient of cj in the ith row in equation (21); that is,

<!-- formula-not-decoded -->

When M is small, a computationally efficient way to calculate the linear least-squares coefficients for (18) is to store the matrix F, compute F'F, and F'Y and then solve the linear system

<!-- formula-not-decoded -->

## Polynomial Fitting

When the foregoing method is adapted to using the functions (Jj (x) = x/-1) and the index of summation ranges from j = 1 to j = M + 1, the function f(x) will be a polynomial of degree M:

<!-- formula-not-decoded -->

We now show how to find the least-squares parabola, and the extension to a polynomial of higher degree is easily made and is left for the reader.

Theorem 5.3 (Keast-squares Parabola). Suppose that |(xk, Jk)|, are N points, where the abscissas are distinct. The coefficients of the least-squares parabola

<!-- formula-not-decoded -->

are the solution values A, B, and C of the linear system

<!-- formula-not-decoded -->

Table 5.7 Obtaining the Coefficients for the Least-Squares Parabola of Example 5.6

|    |     |    |     |     | **Ук   | 72 УК   |
|----|-----|----|-----|-----|--------|---------|
| -3 | - w |  9 | -27 |  81 | ob     | 27      |
|  0 |     |  0 |     |   0 |        |         |
|  2 | 1   |  4 | 8   |  16 | 2      | 4       |
|  4 | 3   | 16 | 64  | 256 | 12     | 48      |
|  3 | 8   | 29 | 45  | 353 | 5      | 79      |

Proof. The coefficients A, B, and C will minimize the quantity:

<!-- formula-not-decoded -->

The partial derivatives dE/dA, AE/aB, and dE/aC must all be zero. This results in

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Using the distributive property of addition, we can move the values A, B, and C outside the summations in (30) to obtain the normal equations that are given in (28)..

Example 5.6. Find the least-squares parabola for the four points (-3, 3), (0, 1), (2. 1), and (4, 3).

The entries in Table 5.7 are used to compute the summations required in the linear system (28).

The linear system (28) for finding A, B, and C becomes

<!-- formula-not-decoded -->

The solution to the linear system is A = 585/3278, B = -631/3278, and C = 1394/1639, and the desired parabola is (see Figure 5.8)

<!-- formula-not-decoded -->

<!-- image -->

## Polynomial Wiggle

It is tempting to use a least-squares polynomial to fit data that is nonlinear. But if the data do not exhibit a polynomial nature, the resulting curve may exhibit large oscillahigher-degree polynomials. For this reason we seldom use a polynomial of degree 6 or

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

is shown in Figure 5.9(a) through (d). Notice that P3(x), Pa(x), and Ps(x) exhibit a large wiggle in the interval [2, 5]. Even though Ps(x) goes through the six points, it produces the worst fit. If we must fit a polynomial to these data, P2(x) should be the lion Ce following program uses the max vie enties ,le) = si tron qua.

Figure 5,9 (a) Using P2 (*) to fit data. (b) Using Ps (x) to fit data, (c) Using PA(x) to fit data. (d) Using Ps(x) to fit data.

<!-- image -->

Program 5.2 (Least-squares Polynomial). To construct the least-squares polynomial of degree M of the form

<!-- formula-not-decoded -->

that fits the N data points ((Xx-k)) -1.

```
function C = Ispoly (X,Y,M) %Input - X is the 1xn abscissa vector - Y is the 1xn ordinate vector - M is the degree of the least-squares polynomial % Output - C is the coefficient list for the polynomial n=length (X) ; B=zeros (1:M+1) ; F=zeros (n,M+1) ; %Fill the colunns of F with the powers of X for k=1 :M+1 F(:,K) =X'."(k-1) ; end %Solve the linear system from (25)
```

A=F' *F;

B=F' *Y';

C=A\B;

C=flipud (C) ;

## Exercises for Curve Fitting

1. Find the least-squares parabola f(x) = Ax' + Bx + C for each set of data.

(a)

|    | Ук   |   Xk |   Ук |
|----|------|------|------|
| -3 | 15   |   -3 |   -1 |
| -1 | 5    |   -1 |   25 |
|    |      |    1 |   25 |
|    |      |    3 |    1 |

2. Find the least-squares parabola f(x) = Ax? + Bx + C for each set of data.
3. For the given set of data, find the least-squares curve:
3. (a) f(x) = Cett, by using the change of variables X = x, Y = In(y), and C = eB, from Table 5.6, to linearize the data points.
4. ) f(x) = CxA, by using the change of variables X = In(x), Y = In(y), an = eB, from Table 5.6, to linearize the data point
5. (e) Use Ez (f) to determine which curve gives the best fit.

|    | Ук    |    |       |    |    |
|----|-------|----|-------|----|----|
| -2 | -18   | -2 |  2.8  | -2 | 10 |
| -1 |       |    |  2.1  | -1 |    |
|    | 3.8   |    |  3.25 |    |    |
| -N | 3.3   |    |  6    | 1  | 2  |
|    | - 1.5 | 2  | 11.5  | 2  | 9  |

|         | Ук                   |
|---------|----------------------|
| 2 3 4 5 | 0.6 1.9 4.3 7.6 12.6 |

4. For the given set of data, find the least-squares curve:
2. (a) f(x) = Cear, by using the change of variables X = *, Y = In(y), and C = e° roma Table 5.6, to linearize the data points.
3. (b) f(x) = 1/(Ax +B), by using the change of variables X = x and Y = 1/3 from Table 5.6, to linearize the data points.
4. (e) Use Ez(f) to determine which curve gives the best fit.

|          | Ук                       |
|----------|--------------------------|
| -1 1 2 3 | 6.62 3.94 2.17 1.35 0.89 |

## 5. For each set of data, find the least-squares curve:

- (a) f(x) = CeAx, by using the change of variables X = x, Y = In(y), and C = e" from Table 5.6, to linearize the data points.
- f(x) = (Ax +B)-?, by using the change of variables X= x and Y= y from Table 5.6, to linearize the data points.
- (c) Use Ez(f) to determine which curve gives the best fit.
6. Logistic population growth. When the population P(f) is bounded by the limiting value L, it follows a logistic curve and has the form P(1) = L/(1 + Cell), Find i and C for the following data, where L is a known value.
- (a) (0,200), (1, 400), (2, 650), (3, 850), (4, 950), and L = 1000.
- (b) (0,500), (1, 1000), (2, 1800), (3, 2800), (4, 3700), and L = 5000.
7. Use the data for the U.S. population and find the logistic curve P(t). Estimate the population in the year 2000.
- (a) Assume that L = 8 x 108
- (b) Assume that L = 8 × 108
- n Exercises 8 through 15, carry out the indicated change of variables in Table 5.6, and lerive the linearized form for each of the following functions.
- A 8. y = . -+B
- 1 10. y = Ax + B
12. y = A In(x) + B
14. y = (Ax + 1) -2
- D * +C

|    |    Ук |    |    Ук |
|----|-------|----|-------|
| -1 | 13.45 | -1 | 13.65 |
|    |  3.01 |    |  1.38 |
|    |  0.67 |    |  0.49 |
|    |  0.15 | 3  |  0.15 |

| Year               | ik             | Year      | ix                           | PK   |
|--------------------|----------------|-----------|------------------------------|------|
| 1800 1850 1900 -10 | 5.3 76.1 152.3 | 2         | 76.1 106.5 132.6 180.7 226.5 |      |
| - 5                | 23.2           | 1900      |                              |      |
|                    |                | 1920 1940 | 4                            |      |
| 1950               | 5              | 1960      | 6                            |      |
|                    |                | 1980      | 8                            |      |

11. y = A+Bx

13. y = CrA
15. y = Cxe-Dx
3. It. (a) Follow the procedure outlined in the proof of Theorem 5.3 and derive the normal equations for the least-squares curve f(x) = A cos(x) + B sin(x).
4. (b) Use the results from part (a) to find the least-squares curve / (x) = A cos(x) + B sin(x) for the following data:
17. The least-squares plane z = Ax + By + C for the N points (x1, Y1, 21), ... (XN, YN, ZN) is obtained by minimizin

|                   | Ук                            |
|-------------------|-------------------------------|
| -3.0 -1.5 0.0 1.5 | -0.1385 -2.1587 0.8330 2.2774 |

<!-- formula-not-decoded -->

Derive the normal equations:

18. Find the least-squares planes for the following data.
2. (a) (1, 1, 7), (1, 2, 9), (2, 1, 10), (2, 2, 11), (2, 3, 12)
3. (b) (1, 2, 6), (2, 3, 7), (1, 1, 8), (2, 2, 8), (2, 1, 9)
4. (с) (3, 1, - 3), (2, 1, -1), (2, 2, 0), (1, 1, 1), (1, 2, 3)

## 19. Consider the following table of data

|                         | Ук                              |
|-------------------------|---------------------------------|
| 1.0 2.0 5.0 &#124; 26.0 | 3.0 &#124; 10.0 4.0 &#124; 17.0 |

When the change of variables X = ry and Y = 1/y are used with the func

<!-- formula-not-decoded -->

When the change of variables X = x and Y = 1/y are used with the function 1/(Ax + B), the transformed least-squares fit is

<!-- formula-not-decoded -->

Determine which fit is best and why one of the solutions is completely absurd.

## Algorithms and Programs

1. The temperature cycle in a suburb of Los Angeles on November 8 is given in accompanying table below. There are 24 data points.
2. (a) Follow the procedure outlined in Example 5.5 (use the fmins command) to the least-squares curve of the form f(x) = A cos(Bx) +C sin(x) for the g set of data.

-..

- (b) Determine E2(f).
- (c) Plot the data and the least-squares curve from part (a) on the same coordinate system.

| Time, p.m.   | Degrees   | Time, a.m.   |   Degrees |
|--------------|-----------|--------------|-----------|
| 1            | 66        |              |        58 |
| 2            | 66        |              |        58 |
| 3            | 65        | 3            |        58 |
| 4            | 64        | 4            |        58 |
| 5            | 63        | 5            |        57 |
| 6            | 63        | 6            |        57 |
| 7            | 62        |              |        57 |
| 8            | 61        | 8            |        58 |
| 9            | 60        | 9            |        60 |
| 10           | 60        | 10           |        64 |
| 11           | 59        | 11           |        67 |
| Midnight     |           | Noon         |        68 |

## 53 Interpolation by Spline Functions

Poly nomial interpolation for a set of N + 1 points (x, Jk)) \_o is frequently unsatislictory. As discussed in Section 5.2, a polynomial of degree N can have N - I relative marima and minima, and the graph can wiggle in order to pass through the points. ·nother method is to piece together the graphs of lower-degree polynomials Sk (x) and inter polate between the successive nodes (k, yk) and (Xk+1, Yk+1) (see Figure 5.10).

Figure 5.10 Piecewise polynomial interpolation.

<!-- image -->

Figure 5.11 Piecewise linear interpolation (a linear spline).

<!-- image -->

The two adjacent portions of the curve y = S* (x) and y = Sk+1(x), which lie above (xk, Xk+1] and [xk+1, Xk+2], respectively, pass through the common knos (**+1, Yk+1) The two portions of the graph are tied together at the knot (xx+1, Ук+ 1), and the set of functions {Sk (x)} forms a piecewise polynomial curve, which is denoted by S(x).

## Piecewise Linear Interpolation

The simplest polynomial to use, a polynomial of degree 1, produces a polygonal path that consists of line segments that pass through the points. The Lagrange polynomial from Section 4.3 is used to represent this piecewise linear curve:

<!-- formula-not-decoded -->

The resulting curve looks like a broken line (see Figure 5.11).

An equivalent expression can be obtained if we use the point-slope formula for a line segment:

<!-- formula-not-decoded -->

where dk = (yk+1 - yk)/(xx+1-xk). The resulting linear spline function can be written in the form

<!-- formula-not-decoded -->

The form of equation (2) is better than equation (1) for the explicit calculation of S(.11. It is assumed that the abscissas are ordered 20 &lt; x1 &lt; ... &lt; XN-1 &lt; xN. For a fixed value of r, the interval [xx. Xk+1] containing x can be found by successively computing the differences x - xy,...,x - **, x - Xx+1 until k t 1 is the smallest integer such that * - xk+1 &lt; O. Hence we have found k so that ** ≤ x ≤ *k+1, and the value of the spline function S(x) is

<!-- formula-not-decoded -->

These techniques can be extended to higher-order polynomials. For example, if an nda number of nodes xo, x1,..., x2m is given, then a piecewise quadratic polynomal can be constructed on each subinterval [X2k, Xzk+2), for k = 0, 1,..., M - 1. A hortcoming of the resulting quadratic spline is that the curvature at the even nodes ta changes abruptly, and this can cause an undesired bend or distortion in the graph. The second derivative of a quadratic spline is discontinuous at the even nodes. If we use piecewise cubic polynomials, then both the first and second derivatives can be made continuous.

## Piecewise Cubic Splines

are not subject to error. Traditionally, it was common to use a french curve or an architect's spline and subjectively draw a curve that looks smooth when viewed by the eye. Mathematically, it is possible to construct cubic functions Sk (x) on each interval [k, Xk+1] so that the resulting piecewise curve y = S(x) and its first and second derivatives are all continuous on the larger interval (x0, Xx]. The continuity of S' (x) means that the graph y = S(x) will not have sharp corners. The continuity of S" (x) means that the radius of curvature is defined at each point.

Definition 5.1 (Cubic Spline Interpolant). Suppose that |(x. Ix)|o are N + 1 points, where a = xn &lt; xi ≤ ... &lt; IN = b. The function S(x) is called a cubic spline if there exist N cubic polynomials Sk (x) with coefficients sx.0, Sk,1, Sk,2, and

<!-- formula-not-decoded -->

Property I states that S(x) consists of piecewise cubics. Property II states that th piecewise cubics interpolate the given set of data points. Properties Ill and TV requir that the piecewise cubics represent a smooth continuous function. Property V state. that the second derivative of the resulting function is also continuous.

## Existence of Cubic Splines

Let us try to determine if it is possible to construct a cubic spline that satisfies properties I through V. Each cubic polynomial Sk (x) has four unknown constants (sk. 0, Sk.1. Sk.2, and Sk.3); hence there are 4N coefficients to be determined. Loosely speaking. we have 4N degrees of freedom or conditions that must be specified. The data point, supply N + 1 conditions, and properties III, IV, and V each supply N- I conditions Hence, N + 1 + 3(N - 1) = 4N - 2 conditions are specified. This leaves us two addiDeace This leaves tional degrees of freedom. We will call them end-point constraints: they will involve either S' (x) or S" (x) at xo and an and will be discussed later. We now proceed with the construction.

Since S(x) is piecewise cubic, its second derivative S" (x) is piecewise linear on [xo, xN]. The linear Lagrange interpolation formula gives the following representation for S" (x) = S| (x):

<!-- formula-not-decoded -->

Usemx=S"(x), mx+1=S"(Xx+1), and hk = xx+1 - Xx in (4) to get

<!-- formula-not-decoded -->

for xx ≤ * ≤ *x+i and k = 0, 1,..., N - 1. Integrating (5) twice will introduce tv constants of integration, and the result can be manipulated so that it has the form

Substituting x, and xk+1 into equation (6) and using the values yk = Sk(xx) and yk+1 = Sx(xk+I) yields the following equations that involve pr and qk, respectively:

<!-- formula-not-decoded -->

These two equations are easily solved for pr and qk, and when these values are substituted into equation (6), the result is the following expression for the cubic function Sk (x):

<!-- formula-not-decoded -->

Notice that the representation (8) has been reduced to a form that involves only the unknown coefficients (mk). To find these values, we must use the derivative of (8), which is

<!-- formula-not-decoded -->

Evaluating (9) at *k and simplifying the result yield

Similarly, we can replace k by k - 1 in (9) to get the expression for St- (x) and evaluate it at xx to obtain

<!-- formula-not-decoded -->

Now use property IV and equations (10) and (11) to obtain an important relation involving mk-1, mk, and mk+1:

<!-- formula-not-decoded -->

where ux = 6 (dx - dk-1) for k = 1,2,..., N - 1.

## Construction of Cubic Splines

Observe that the unknowns in (12) are the desired values (mk), and the other terms are constants obtained by performing simple arithmetic with the data points {(xk, k)). therefore, in reality system (12) is an underdetermined system of N - 1 linear equations involving N + 1 unknowns. Hence two additional equations must be supplied. They ire used to eliminate mo from the first equation and my from the (N- 1)st equation in system (12). The standard strategies for the end-point constraints are summarized in Table 5.8.

Consider strategy (v) in Table 5.8. If mo is given, then homo can be computed, and the first equation (when k = 1) of (12) is

<!-- formula-not-decoded -->

Similarly, if my is given, then hN-Imy can be computed, and the last equation (when K = N - 1) of (12) is

<!-- formula-not-decoded -->

Table 5.8 End-point Constraints for a Cubic Spline

|       | Description of the strategy                                                                      | Equations involving mo and mu                        |
|-------|--------------------------------------------------------------------------------------------------|------------------------------------------------------|
| (i)   | Clamped cubic spline: spec- ify S' (zo), 5'(an) (the "best choice" if the derivatives are known) | 10 = my = hN-1 - (S (XN) - dN-1) - MN-1              |
| (ii)  | Natural cubic spline (a "relaxed curve")                                                         | то = 0,mN = 0                                        |
| (ili) | Extrapolate S" (x) to the endpoints                                                              | то = ms - по(mz -m)), mN =mN-1+ hN-1(MN-1-MN-2) hN-2 |
|       | (iv) S" (x) is constant near the endpoints                                                       | mо=m1,mN=mN-1                                        |
| (v)   | Specify s" (X) at each endpoint                                                                  | mo=S" (xp), mN =S" (xN)                              |

Equations (13) and (14) with (12) used for k = 2, 3, ..., N - 2 form N- 1 Imes

<!-- formula-not-decoded -->

The linear system in (15) is strictly diagonally dominant and has a unique solution (see Chapter 3 for details). After the coefficients (my) are determined, the spline coefficients (sk. j) for Sk (x) are computed using the formulas

<!-- formula-not-decoded -->

Each cubic polynomial Sk (x) can be written in nested multiplication form for efficient computation:

<!-- formula-not-decoded -->

and Sx (x) is used on the interval xx 5x ≤ Xx+1.

Equations (12) together with a strategy from Table 5.8 can be used to construct a cubic spline with distinctive properties at the end points. Specifically, the values for mo and mn in Table 5.8 are used to customize the first and last equations in (12) and form the system of N - 1 equations given in (15). Then the tridiagonal system is solved for the remaining coefficients my, m2,.., mN-,. Finally, the formulas in (16) are used to determine the spline coefficients. For reference, we now state how the equations must Be prepared for each different type of spline.

## End-point Constraints

The following five lemmas show the form of the tridiagonal linear system that must be solved for each of the different endpoint constraints in Table 5.8.

There exists a unique cubic spline with the first

Proof. Solve the linear system

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Remark. The clamped spline involves slope at the ends. This spline can be visualized as the curve obtained when a flexible elastic rod is forced to pass through the data points, and the rod is clamped at each end with a fixed slope. This spline would be useful to a draftsman for drawing a smooth curve through several points.

Lemma 5.2 (Natural Spline). There exists a unique cubic spline with the free boundary conditions S" (a) = 0 and S" (b) = 0.

Proof. Solve the linear system

<!-- formula-not-decoded -->

Remark. The natural spline is the curve obtained by forcing a flexible elastic roc through the data points, but letting the slope at the ends be free to equilibrate to the position that minimizes the oscillatory behavior of the curve. It is useful for fitting i curve to experimental data that are significant to several significant digits.

Lemma 5.3 (Extrapolated Spline). There exists a unique cubic spline that use: extrapolation from the interior nodes at xy and x2 to determine S" (a) and extrapolatior from the nodes at xN-1 and xN-2 to determine S" (b).

Proof. Solve the linear system

<!-- formula-not-decoded -->

Remark. The extrapolated spline is equivalent to assuming that the end cubic is an extension of the adjacent cubic; that is, the spline forms a single cubic curve over the interval [xo, x2] and another single cubic over the interval [xN-2, xN].

Lemma 5.4 (Parabolically Terminated Spline). There exists a unique cubic spline that uses S" (x) = 0 on the interval [xo, x1] and S" (x) = 0 on [xN-1, Xl.

Proof. Solve the linear system

<!-- formula-not-decoded -->

Remark. The assumption that S"(x) = 0 on the interval [xn. x1l forces the cubic ta degenerate to a quadratic over [xo. xil. and a similar situation occurs over [x~-1. KN

Lemma 5.5 (End-point Curvature-adjusted Spline). There exists a unique cubic spline with the second derivative boundary conditions S" (a) and S"(b) specified.

Proof: Solve the linear system

<!-- formula-not-decoded -->

Remark. Imposing values for S"(a) and S"(b) permits the practitioner to adjust the curvature at each endpoint.

The next five examples illustrate the behavior of the various splines. It is possible to mix the end conditions to obtain an even wider variety of possibilities, but we leav these variations to the reader to investigate

Example 5.7. Find the clamped cubic spline that passes through (0, O), (1, 0.5), (2, 2.0), and (3, 1.5) with the first derivative boundary conditions S' (0) = 0.2 and S' (3) = -1. First, compute the quantities

<!-- formula-not-decoded -->

Then use Lemma 5.1 and obtain the equations

<!-- formula-not-decoded -->

when these equations are simplified and put in matrix notation, we have

fina straightforward task to compute the solution my = 2.25 and mz = -3.72 Now appty the equations in (i) of Table 5.810 determine the cofficients mo and ma:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Figure 5.12 The clamped cubic spline with derivative boundary conditions: S'(0) = 0.2 and S'(3) = - 1

<!-- image -->

Figure 5.13 The natural cubic spline with S" (0) = 0 and S" (3) = 0.

<!-- image -->

Next, the values mo = -0.36, my = 2.25, mz = -3.72, and m3 = 0.36 are substurd into the equations (16) to find the spline coefficients. The solution is

<!-- formula-not-decoded -->

This clamped cubic spline is shown in Figure 5.12.

•

Example 5.8. Find the natural cubic spline that passes through (0, 0.0), (1, 0.5), (2, 2.0), use Lemma s and ban the equations 14z) that were compued i Example 5.7. Thes

<!-- formula-not-decoded -->

The matrix form of this linear system is

<!-- formula-not-decoded -->

It is easy to find the solution my = 2.4 and mz = -3.6. Since mo= S"(0) = 0 and m3 = S"(3) = O, when equations (16) are used to find the spline coefficients, the result is

<!-- formula-not-decoded -->

This natural cubic spline is shown in Figure 5.13.

Example 5.9. Find the extrapolated cubic spline through (0, 0.0), (1, 0.5), (2, 2.0), and (3, 1.5).

<!-- formula-not-decoded -->

The matrix form is

<!-- formula-not-decoded -->

and it is trivial to obtain my = 1.0 and mz = -2.0. Now apply the equations in (ill) of Table 5.8 to compute mo and my:

<!-- formula-not-decoded -->

Finally, the values for (mk) are substituted in equations (16) to find the spline coefficients. The solution is

<!-- formula-not-decoded -->

The extrapolated cubic spline is shown in Figure 5.14.

Example 5.10. Find the parabolically terminated cubic spline through (0, 0.0), (1, 0.5), (2.2.0), and (3,1.5).

Use (hk), Idk), and (uk) from Example 5.7 and then apply Lemma 5.4 to obtain

<!-- image -->

<!-- formula-not-decoded -->

The matrix form is

<!-- formula-not-decoded -->

and the solution is my = 1.75 and mz = -2.75. Since S"(x) = 0 on the subinterval at each end, formulas (iv) in Table 5.8 imply that we have mo = my = 1.75, and m3 = ni: -2.75. Then the values for (mk) are substituted in equations (16) to get the solutior

<!-- formula-not-decoded -->

This parabolically terminated cubic spline is shown in Figure 5.15.

Example 5.11. Find the curvature-adjusted cubic spline through (0,0.0), (1,0.51 (2,2.0), and (3, 1.5) with the second derivative boundary conditions 5" (0) = -0.3.ind S" (3) = 3.3.

<!-- formula-not-decoded -->

The matrix form is

<!-- image -->

<!-- image -->

and the solution is my = 2.7 and m2 = -4.5. The given boundary conditions are used o determine mo = S"(0) = -0.3 and m3 = S"(3) = 3.3. Substitution of (mal i quations (16) produces the solutior

<!-- formula-not-decoded -->

This curvature-adjusted cubic spline is shown in Figure 5.16.

## Suitability of Cubic Splines

A practical feature of splines is the minimum of the oscillatory behavior that they possess. Consequently, among all functions f(x) that are twice continuously differentiable on [a, b] and interpolate a given set of data points |(x, Jk))N, the cubic spline has less wiggle. The next result explains this phenomenon.

Theorem 5.4 (Minimum Property of Cubic Splines). Assume that f € Ca, b] and S(x) is the unique cubic spline interpolant for f(x) that passes through the points ((*K, f(x)) İk=o and satisfies the clamped end conditions S' (a) = f'(a) and S'(b) = f'(b). Then

<!-- formula-not-decoded -->

Proof. Use integration by parts and the end conditions to obtain

<!-- formula-not-decoded -->

Since S''' (x) = 6sk.3 on the subinterval [xx, *k+1], it follows that

fork = 0,1,..., N - 1. Hence Ja S"(x)(f" (x) - S"(x)) dx = O, and it follows thin

<!-- formula-not-decoded -->

Since O ≤ (f"(x) - S" (x))?, we get the integral relationship

<!-- formula-not-decoded -->

Now the result in (24) is substituted into (25) and the result is

This is easily rewritten to obtain the relation (23) and the result is proved.

The following program constructs a clamped cubic spline interpolant for the dat:! points ((xx. Jk))E=o. The coefficients, in descending order, of Sk(x), for k = 0, 1 ..., N - 1, are found in the (k - 1)st row of the output matrix S. In the exercises the reader will be asked to modify the program for the other end-point constraints listed in Table 5.8 and described in Lemmas 5.2 through 5.5.

Program 5.3 (Clamped Cubic Spline). To construct and evaluate a clamped cubic spline interpolant S(x) for the N + 1 data points ((Jk. 3k)) /o.

function Sacsfit (X, Y, dx0, dxn)

```
YInput - X is the 1xn abscissa vector % - Y is the 1xn ordinate vector % - dx0 = S'(x0) first derivative boundary condition % - dxn = S'(xn) first derivative boundary condition YOutput - S: rows of S are the coefficients, in descending % order, for the cubic interpolants N=length (X) - 1; H=diff (X) ; D=diff (Y) . /H; A=H (2:N-1); B=2* (H (1:N-1) +H(2: N)) ; C=H (2: N) ; U=6*diff (D) ; %Clamped spline endpoint constraints B (1) =B (1)-H (1) /2; U(1)=U (1)-3* (D(1)-dx0) ; B(N-1) =B (N-1) -H (N) / 2; U(N-1)=U(N-1) -3* (dxn-D(N)) ; for k=2:N-1 temp=A (k-1)/B(k-1) ; B(k) =B(k)-temp*C(k-1) ; U(k)=U(k)- temp*U(k-1) ; end M (N) =U(N-1)/B(N-1) ; for k=N-2: -1:1 M(k+1)= (U(K)-C(k)*M(k+2))/B(k) ; end M(1)=3* (D(1)-dx0) /H(1)-M(2)/2; M(N+1) =3* (dxn-D(N)) /H(N) -M(N) /2; for k=0: N-1 S(k+1, 1) = (M(k+2)-M(k+1))/(6*H(k+1)); S(k+1,2)=M(k+1)/2; S(k+1,3)=D(k+1)-H(k+1)* (2*M(k+1)+M(k+2)) /6; S(k+1,4) =Y (k+1) ; end
```

- Example 5.12. Find the clamped cubic spline that passes through (0, 0.0), (1. 0 5) (2, 2.0), and (3, 1.5) with the first derivative boundary conditions S' (0) = 0.2 and S' (31 =

## In MATLAB:

```
>>X=[0 1 2 3]; Y= [O 0.5 2.0 1.5]; dx0=0.2; dxn=-1; >>5=csfit (X, Y, dx0, dxn) $ = 0.4800 -0.1800 0.2000 0 -1.0400 1. 2600 1.2800 0.5000 0.6800 -1.8600 0.6800 2.0000
```

Notice that the rows of S are precisely the coefficients of the cubic spline interpolant - in equation (18) in Example 5.7. The fo 'owing commands show how to plot the cubis spline interpolant using the polyval command. The resulting graph is the same as Figure 5.1?

&gt;&gt;x1=0:.01:1; y1=polyval(S(1,:),x1-X(1)) ;

&gt;&gt;x2=1:. 01:2; y2=polyval (S(2, :),x2-X (2)) ;

&gt;&gt;×3=2:. 01:3; y3-polyval(S(3, :),x3-X(3)) ;

»›plot (x1, y1, x2, y2, x3, y3, X,Y,'.")

## Exercises for Interpolation by Spline Functions

1. Consider the polynomial 5(x) = ao+ a1x + a2x2 + a3x3.
2. (a) Show that the conditions S(1) = 1, S'(1) = 0, S(2) = 2, and S' (2) = 0 produce the system of equations

<!-- formula-not-decoded -->

- Solve the system in part (a) and graph the resulting cubic polynomial
2. Consider the polynomial S(x) = a0 + aix + azx? + азx3.
- (a) Show that the conditions S(1) = 3, S'(1) = -4, S(2) = 1, and S'(2) - 2 produce the system of equations

<!-- formula-not-decoded -->

- (b) Solve the system in part (a) and graph the resulting cubic polynomial.
3. Determine which of the following functions are cubic splines. Hint. Which, if any, of the five parts of Definition 5.1 does a given function f(x) not satisfy?

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

4. Find the clamped cubic spline that passes through the points (-3, 2), (-2, 0), (1, 3), and (4, I) with the first derivative boundary conditions S' (-3) = -1 and S' (4) = 1.
5. Find the natural cubic spline that passes through the points (-3, 2), (-2, O), (1, 3), and (4, 1) with the free boundary conditions S" (-3) = 0 and S" (4) = 0
6. Find the extrapolated cubic spline that passes through the points (-3, 2), (-2, 0), (1,3), and (4, I).
7. Find the parabolically terminated cubic spline that passes through the points (-3, 2), (-2, 0), (1, 3), and (4, 1).
8. Find the curvature-adjusted cubic spline that passes through the points (-3, 2), (-2. 0), (1, 3), and (4, 1) with the second derivative boundary conditions S" (-3) = - 1 and S" (4) = 2.
9. (a) Find the clamped cubic spline that passes through the points (*1. f(x)) (x)))2=0. on the graph of f(x) = * + ÷, using the nodes x0 = 1/2, x1 = 1, x2 = 3/2 and x3 = 2. Use the first derivative boundary conditions S' (x) = f'(xn) and S(x3) = f'(x3). Graph f and the clamped cubic spline interpolant on the same coordinate system.
7. Find the natural cubic spline that passes through the points ((xx. f(x))) =0, on the graph of f(x) =x+3, using the nodes xo= 1/2, x1 = 1x2 = 3/2, and x3 = 2. Use the free boundary conditions S"(x) = 0 and S"(x3) = O. Graph § and the natural cubic spline interpolant on the same coordinate system.
8. Find the clamped cubic spline that passes through the points ((*к, f(x))) =0, on the graph of f(x) = cos(x), using the nodes xo = 0,x1 = ~л/2,x2 = 3л/2, and x3 = 5m/2. Use the first derivative boundary conditions S' (xo) = f'(xo) and S'(x3) = f'(x3). Graph f and the clamped cubic spline interpolant on the same coordinate system.
9. (b) Find the natural cubic spline that passes through the points ((Xx, f(xk)))=о: on the graph of f(x) = cos(x), using the nodes x0 = 0,x1 = J/2, x2 = 3л/2, and x3 = 5л/2. Use the free boundary conditions S" (x0) = 0 an

- S"(X3) = 0. Graph S and the natural cubic spline interpolant on the sam‹ coordinate system.

## 11. Use the substitutions

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

to show that when equation (8) is expanded into powers of (xx - x), the coefficients are those given in equations (16).

12. Consider each cubic function Sk (x) over the interval [x, x*+1].

Then evaluate (73 S(x) dx in part (a) of

- (a) Give a formula for Sixt' Sk (x) dx.
- (b) Exercise 10
- (c) Exercise 11
13. Show how strategy (i) in Table 5.8 and system (12) are combined to obtain the equations in Lemma 5.1.
14. Show how strategy (iii) in Table 5.8 and system (12) are combined to obtain the equation in Lemma 5.3.
15. (a) Using the nodes xo = -2 and x1 = 0, show that f(x) = x3 - x is its own clamped cubic spline on the interval 1-2. O1.
- (b) Using the nodes xo = -2, x1 = 0, and x2 = 2, show that f(x) = x3 - 1 i its own clamped cubic spline on the interval [-2, 2]. Note. f has an inflectior point at x1. (
- Use the out as and to to who tampedy bic die any dosed, interval [a, b]
- (d) What, if anything, can be said about the other four types of cubic splines described in Lemmas 5.2 through 5.5?

## Algorithms and Programs

1. The distance dk that a car traveled at time ik is given in the follwoing table. Use and ran say vamped arbie spine for he pary conditions 5(0) = 0 and 5(8) = 98
2. Modify Program 5.3 to find the (a) natural, (b) extrapolated, (c) parabolically terminated, or (d) end-point curvature-adjusted cubic splines for a given set of points.
3. Use your programs from Problem 2 to find the five different cubic splines for the points (0, 1), (1, 0), (2, 0), (3, I), (4, 2), (5, 2), and (6, 1), where S' (0) = -0.6, S' (6) = -1.8, S"(0) = 1, and S" (6) = - 1. Plot the five cubic splines and the points on the same coordinate system.
4. Use your programs from Problem 2 to find the five different cubic splines for the points (0, 0), (I, 4), (2,8), (3,9), (4,9), (5, 8) and (6, 6), where S' (0) = 1, S' (6) = -2, S" (0) = 1, and S" (6) = -1. Plot the five cubic splines and the points on the same coordinate system.
5. The accompanying table gives the hourly temperature readings (Fahrenheit) during a 12-hour period in a suburb of Los Angeles. Find the natural cubic spline for the data. Graph the natural cubic spline and the data on the same coordinate system. Use the natural cubic spline and the results of part (a) of Exercise 12 to approximate the average temperature during the 12-hour period.
6. Approximate the graph of f(x) = * - cos(*3) over the interval [-3. 3) using a clamped cubic spline.

| Time, #      |   2 |   4 |   6 |     |
|--------------|-----|-----|-----|-----|
| Distance, dk |  40 | 160 | 300 | 480 |

| Time, a.m.   |   Degrees | Time, a.m.   |   Degrees |
|--------------|-----------|--------------|-----------|
|              |        58 | 7            |        57 |
| NM           |        58 | 8            |        58 |
|              |        58 | 9            |        60 |
| 4            |        58 | 10           |        64 |
|              |        57 |              |        67 |
|              |        57 | Noon         |        68 |

## 54 Fourier Series and Trigonometric Polynomials

Scientists and engineers often study physical phenomena, such as light and sound, that have a periodic character. They are described by functions f(x) that are periodic,

<!-- formula-not-decoded -->

The number P is called a period of the function.

It will suffice to consider functions that have period 2J. If g(x) has period P, then f(x) = 8(Px/27t) will be periodic with period 2t. This is verified by the observation

<!-- formula-not-decoded -->

Figure 5.17 A continuous function f(x) with period 2T.

<!-- image -->

Figure 5.18 A piecewise continuous function over [a, b].

<!-- image -->

Henceforth in this section we shall assume that f(x) is a function that is periodie 1 th period 2J, that is,

<!-- formula-not-decoded -->

The graph y = f(x) is obtained by repeating the portion of the graph in any interval. of length 2m, as shown in Figure 5.17.

Examples of functions with period 2m are sin(jx) and cos(jx), where j is an integer. This raises the following question: Can a periodic function be represented by the sum of terms involving aj cos(jx) and bj sin(ix)? We will soon see that the answer is yes.

Definition 5.2 (Piecewise Continuous). The function f(x) is said to be piecewise continuous on [a, b] if there exist values to, n,..,tk with a = to &lt; 1 &lt; ... I* = b such that f(x) is continuous on each open interval ti-| &lt; x &lt; t; for i = 1,. ...K, and f(x) has left- and right-hand limits at each of the points fi. The situation is illustrated in Figure 5.18.

Definition 5.3 (Fourier Series). Assume that f(x) is periodic with period 2m and that f(x) is piecewise continuous on [-T, t). The Fourier series S(x) for f(x) is

<!-- formula-not-decoded -->

where the coefficients a; and bj are computed with Euler's formulas:

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

The factor f in the constant term ao/2 in the Fourier series (4) has been introduced for conveniencé so that ao could be obtained from the general formula (5) by setting i = O. Convergence of the Fourier series is discussed in the next result.

Theorem 5.5 (Fourier Expansion). Assume that S(x) is the Fourier series for f(x) over |-T, M]. If f'(x) is piecewise continuous on [-T, T] and has both a left- and right-hand derivative at each point in this interval, then S(x) is convergent for all * E i-t. r]. The relation

<!-- formula-not-decoded -->

holds at all points * € [-T, ], where f(x) is continuous. If x = a is a point of discontinuity of f, then

<!-- formula-not-decoded -->

Where f(a) and f(at) denote the left- and right-hand limits, respectively. With this understanding, we obtain the Fourier expansion:

<!-- formula-not-decoded -->

A brief outline of the derivation of formulas (5) and (6) is given at the end of the section.

xample 5.13. Show that the function f(x) = x/2 for - &lt; x &lt; r, extended periodi ally by the equation J (* + 2x) = J(x), has the Fourier series representatio

<!-- formula-not-decoded -->

Using Euler's formulas and integration by parts, we get

<!-- formula-not-decoded -->

for j = 1,2, 3, ..., and

<!-- formula-not-decoded -->

for j = 1,2, 3,.... The coefficient ap is obtained by a separate calculation:

<!-- formula-not-decoded -->

These calculations show that all the coefficients of the cosine functions are zero The graph of f(x) and the partial sums

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

are shown in Figure 5.19.

We now state some general properties of Fourier series. The proofs are lefi as exercises.

Theorem 5.6 (Cosine Series). Suppose that f(x) is an even function; that is, suppose f(-x) = f(x) holds for all x. If f(x) has period 27 and if f(x) and f'(x) are piecewise continuous, then the Fourier series for f(x) involves only cosine terms:

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

Figure 5.19 The function f(x) = x/2 over |-T, I) and its trigono. metric approximation S2(x), S3(x) and Sa(x).

<!-- image -->

Theorem 5.7 (Sine Series). Suppose that f(x) is an odd function; that is, f(x) = - f(x) holds for all i. If f(x) has period 2m and if f(x) and f'(x) are piecewise continuous, then the Fourier series for f(x) involves only the sine terms:

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

Example 5.14. Show that the function f(x) = |x| for -n &lt; x &lt; m, extended periodically by the equation f(* + 2J) = f(x), has the Fourier cosine representation

<!-- formula-not-decoded -->

The function f(x) is an even function, so we can use Theorem 5.6 and need only to compute the coefficients (a;):

- -

<!-- formula-not-decoded -->

Since ({-1)' - 1) = 0 when j is even, the cosine series will involve only the odd terms. The odd coefficients have the pattern

<!-- formula-not-decoded -->

The coefficient ao is obtained by the separate calculation

<!-- formula-not-decoded -->

Therefore, we have found the desired coefficients in (12). ·

Proof of Euler's Formulas for Theorem 5.5. The following heuristic argument assumes the existence and convergence of the Fourier series representation. To determine ao, we can integrate both sides of (7) and get

<!-- formula-not-decoded -->

Justification for switching the order of integration and summation requires a detailed treatment of uniform convergence and can be found in advanced texts. Hence we have shown that

<!-- formula-not-decoded -->

To determine am, we let m &gt; O be a fixed integer, multiply both sides of (7) by cos(mx), and integrate both sides to obtain

(15)

<!-- formula-not-decoded -->

Equation (15) can be simplified by using the orthogonal properties of the trigonometric functions, which are now stated. The value of the first term on the right hand side of (15) is

<!-- formula-not-decoded -->

The value of the term involving cos (jx) cos(mx) is found by using the trigonometric identity

<!-- formula-not-decoded -->

When j # m, then (17) is used to get

<!-- formula-not-decoded -->

When j = m, the value of the integral is

<!-- formula-not-decoded -->

The value of the term on the right side of (15) involving sin(j x) cos(mx) is found by using the trigonometric identity

<!-- formula-not-decoded -->

For all values of j and m in (20), we obtain

<!-- formula-not-decoded -->

Therefore, using the results of (16), (18), (19), and (21) in equation (15), we conclude

<!-- formula-not-decoded -->

Euler's formula (6) is proved Therefore, Euler's formula (5) is established. similarly.

## Trigonometric Polynomial Approximation

Definition 5.4 (Trigonometric Polynomial). A series of the form

<!-- formula-not-decoded -->

is called a trigonometric polynomial of order M.

Theorem 5.8 (Discrete Fourier Series), Suppose that (x). y)Io are N+ 1 poun where yj = f(x), and the abscissas are equally spaced:

<!-- formula-not-decoded -->

If f(x) is periodic with period 2m and 2M &lt; N, then there exists a trigonometric polynomial TM (x) of the form (23) that minimizes the quantity

<!-- formula-not-decoded -->

The coefficients a j and by of this polynomial are computed with the formulas

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Although formulas (26) and (27) are defined with the least-squares procedure, they can also be viewed as numerical approximations to the integrals in Euler's formulas (5) and (6). Euler's formulas give the coefficients for the Fourier series of a continuous function, whereas formulas (26) and (27) give the trigonometric polynomial coefficients for curve fitting to data points. The next example uses data points generated by the tunction f(x) = x/2 at discrete points. When more points are used, the trigonometric polynomial coefficients get closer to the Fourier series coefficients.

Example 5.15. Use the 12 equally spaced points xx = —л + kл/б, for k = 1,2,..., 12, and find the trigonometric polynomial approximation for M = 5 to the 12 data points =l, where f(x) = x/2. Also compare the results when 60 and 360 points are used and with the first five terms of the Fourier series expansion for f(x) that is given

Since the periodic extension is assumed, at a point of discontinuity, the function value f () must be computed using the formula

<!-- formula-not-decoded -->

The function f(x) is an odd function; hence the coefficients for the cosine terms are all zero (i.e., aj = 0 for all j). The trigonometric polynomial of degree M = 5 involves only the sine terms, and when formula (27) is used with (28), we get

<!-- formula-not-decoded -->

Figure 5.20 The trigonometric polynomial Ts(x) of degree M = 5, based on 12 data points that lie on the line y = x/2.

<!-- image -->

Table 5.9 Comparison of Trigonometric Polynomial Coefficients for Approximations to f(x) = x/2 over (-7, 7)

|             | Trigonometric polynomial coefficients                    | Trigonometric polynomial coefficients                     | Trigonometric polynomial coefficients                     | Fourier series                |
|-------------|----------------------------------------------------------|-----------------------------------------------------------|-----------------------------------------------------------|-------------------------------|
|             | 12 points                                                | 60 points                                                 | 360 points                                                | coefficients                  |
| bi b2 b3 bs | 0.97704862 -0.45344984 0.26179939 -0.15114995 0.07014893 | 0. 99908598 -0.49817096 0.33058726 -0.24633386 0.19540972 | 0.99997462 -0.49994923 0.33325718 -0.24989845° 0.19987306 | 1.0 -0.5 0.33333333 -0.25 0.2 |

The graph of Ts (x) is shown in Figure 5.20.

The coefficients of the fifth-degree trigonometric polynomial change slightly when the number of interpolation points increases to 60 and 360. As the number of points increases. they get closer to the coefficients of the Fourier series expansion of f(x). The results are

The following program constructs matrices A and B that contain the coefficients a; and b;, respectively, of the trigonometric polynomial (23) of order M.

## Program 5.4 (Trigonometric Polynomials). To construct the trigonometric polynomial of order M of the form

<!-- formula-not-decoded -->

based on the N equally spaced values x*=-*+2k/N, fork = 1,2,....N. The construction is possible provided that 2M + 1 ≤ N.

## function [A,B]=tpcoeft (X,Y,M)

```
%Input - X is a vector of equally spaced abscissas in [-pi, pil - Y is a vector of ordinates - M is the degree of the trigononetric polynomial %Dutput - A is a vector containing the coefficients of cos (jx) % - B is a vector containing the coefficients of sin(jx) N=length (X) -1; max1-fix ((N-1)/2); if M>max1 M=max1; end A=zeros (1,M+1) ; B=zeros (1,M+1) ; Yends= (Y (1) +Y (N+1)>/2; Y(1) = Yends; Y (N+1) =Yends; A (1) =sum (Y) ; for j=1:M A (j+1)=cos (j*X)*Y'; B(j+1)=sin(j*X)*Y'; end A=2*A/N; B=2*B/N; A (1) =A (1) /2;
```

The following short program will evaluate the trigonometric polynomial P(x) of order M from Program 5.4 at a particular value of x.

```
function z=tp(A,B, x,M) Z=A (1) ; for j= 1:M 2=Z+A ( j+1)*cos (j*x) +B(j+1)*sin (j*x); end
```

window wimpre toe a gravi analegunce of ure 520ds in the MATLAB comman

```
»x=-pi: 01:pi; >>y=tp(A,B, x,M) ; ›plot(x,y,X,Y,'0')
```

## Exercises for Fourier Series and Trigonometric Polynomials

- In Exercises 1 through 5, find the Fourier series representation of the given function Hint. Follow the procedures outlined in Examples 5.13 and 5.14. Graph each function and the partial sums S2(x), S3(x), and Sa(x) of its Fourier series representation on the

<!-- formula-not-decoded -->

8. Find the Fourier cosine series representation for the periodic function whose definition on one period is f(x) = x'/4 where-s ≤ * &lt; r.
9. Suppose that f(x) is a periodic function with period 2P; that is, f(x + 2P) = f(x) for all x. By making an appropriate substitution, show that Euler's formulas (5) and (6) for f are

<!-- formula-not-decoded -->

In Exercises 10 through 12, use the results of Exercise 9 to find the Fourier series ref resentation of the given function. Graph f(x), S4(*), and S6(x) on the same coordinat system.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

13. Prove Theorem 5.6.
14. Prove Theorem 5.7.

## Algorithms and Programs

1. Use Program 5.4 with N = 12 points and follow Example 5.15 to find the trigono metric polynomial of degree M = 5 for the equally spaced points { (xx, (xk))|/21· where f(x) is the function in (a) Exercise 1, (b) Exercise 2, (c) Exercise 3, and (d) Exercise 4. In each case, produce a graph of f(x), Ts(x), and | (xx, f(x)) |21 on the same coordinate system.
2. Use Program 5.4 to find the coefficients of Ts(x) in Example 5.15 when first 60 and then 360 equally spaced points are used.
3. Modify Program 5.4 so that it will find the trigonometric polynomial of period 2P = b - a when the data points are equally spaced over the interval [a, b].
4. Use Program 5.4 to find Ts(x) for (a) f(x) in Exercise 10, using 12 equally spaced data points, and (b) f(x) in Exercise 12, using 60 equally spaced data points. In eacl case, graph Ts(x) and the data points on the same coordinate system.
5. The temperature cycle (Fahrenheit) in a suburb of Los Angeles on November 8 i: given in Table 5.10. There are 24 data points.
6. (a) Find the trigonometric polynomial F(x).
7. (b) Graph T7(x) and the 24 data points on the same coordinate system.
8. (c) Repeat parts (a) and (b) using temperatures from your locale.
6. The yearly temperature cycle (Fahrenheit) for Fairbanks, Alaska, is given in Ta ble 5.11. There are 13 equally spaced data points, which correspond to a measuremen every 28 days.
10. (a) Find the trigonometric polynomial T6 (x).
11. (b) Graph T6(x) and the 13 data points on the same coordinate system.

<!-- formula-not-decoded -->

.\_.

Table 5.10 Data for Problem 5

| Time, p.m.   |   Degrees | Time, a.m.   | Degrees           |
|--------------|-----------|--------------|-------------------|
| 1            |        66 |              | 58 58 57 57 57 58 |
| 2            |        66 | 2            |                   |
| 3            |        65 |              |                   |
| 4            |        64 | 4            |                   |
| 5            |        63 | 5            |                   |
| 6            |        63 |              |                   |
| 7            |        62 |              |                   |
| 8            |        61 |              |                   |
|              |        60 |              | 60                |
| 10           |        60 | ∞ a °        | 64                |
| 11           |        59 | 11           | 67                |
| Midnight     |        58 | Noon         | 68                |

Table 5.11 Data for Problem 6

| Calendar date                                                                                       | Average degrees    |
|-----------------------------------------------------------------------------------------------------|--------------------|
| Jan. i Jan. 29 Feb. 26 Mar. 26 Арт. 23 May 21 June 18 July 16 Aug. 13 Sept. 10 Oct. 8 Nov. 5 Dec. 3 | -14 -9 2 15 12 - 5 |

<!-- image -->

## Numerical Differentiation

Formulas for numerical derivatives are important in developing algorithms for solving boundary value problems for ordinary differential equations and partial differential equations (see Chapters 9 and 10). Standard examples of numerical differentiation often use known functions so that the numerical approximation can be compared with the exact answer. For illustration, we use the Bessel function J, (x), whose tabulated values can be found in standard reference books. Eight equally spaced points over [0, 7] are (0, 0.0000), (1, 0.4400), (2, 0.5767), (3, 0.3391), (4, - 0.0661)).

Figure 6.1 (a) The tangent to pz(x) at (2, 0.5767) with slope p'½(2) = -0.0505. (b) The tangent to p4(x) at (2, 0.5767) with slope P4(2) = -0.0618.

<!-- image -->

## 6.1 Approximating The Derivative

## The Limit of the Difference Quotient

We now turn our attention to the numerical process for approximating the derivative of f(x):

<!-- formula-not-decoded -->

The method seems straightforward; choose a sequence (hk) so that hk → 0 and compute the limit of the sequence:

<!-- formula-not-decoded -->

The reader may notice that we will only compute a finite number of terms D1, D2, .... Dy in the sequence (2), and it appears that we should use Dy for our answer. The following question is often posed: Why compute Di, D2, .., DN-1? Equivalently, we could ask: What value hy should be chosen so that Dy is a good approximation to the derivative f'(x)? To answer this question, we must look at an example to see why there is no simple solution.

For example, consider the function f(x) = et and use the step sizes h = 1, 1/2, and 1/4 to construct the secant lines between the points (0, 1) and (h, f (h)). respectivelv. As h gets small. the secant line approaches the tangent line as shown in Figure 6.2. Although Figure 6.2 gives a good visualization of the process described in (!), we must make numerical computations with h = 0.00001 to get an acceptable numerical answer, and for this value of h the graphs of the tangent line and secant line would be indistinguishable.

Figure 6.2 Several secant line for y=e*

<!-- image -->

Table 6.1 Finding the Difference Quotients Dr = (elthe - e)/hr

|                                                                                                |                                                                                                                         | 5k - e                                                                                                                  |                                                                                                                         |
|------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| 41=0.1 h2 = 0.01 73=0.001 h4 = 0.0001 hs = 0.00001 n6=10-6 h7=10-7 h8=10-8 hg = 10-9 h10=10-10 | 3.004166024 2.745601015 2.721001470 2.718553670 2.718309011 2.718284547 2.718282100 2.718281856 2.718281831 2.718281828 | 0.285884196 0.027319187 0.002719642 0.000271842 0.000027183 0.000002719 0.000000272 0.000000028 0.000000003 0.000000000 | 2.858841960 2.731918700 2.719642000 2.718420000 2.718300000 2.719000000 2.720000000 2.800000000 3.000000000 0.000000000 |

Example 6.1. Let f(x) = e" and x = 1. Compute the difference quotients Dk using the step sizes hk = 10-* fork = 1,2,..., 10. Carry out nine decimal places in all calculations. A table of the values f(1 + hx) and (f(1 + hk) - f(1))/hx that are used in the computation of Dy is shown in Table 6.1.

The largest value hy = 0.1 does not produce a good approximation D, ~ f'(1), because the step size hi is too large and the difference quotient is the slope of the secant line through two points that are not close enough to each other. When formula (2) is used with a fixed precision of nine decimal places, ho produced the approximation Do = 3 and hio produced Din = O. If hk is too small, then the computed function values f(x + hk) and f(x) are very close together. The difference f(x + hx) - f(x)

In Example 6.1 the mathematical value for the limit is f'(1) ~ 2.718281828. Observe

## The Central-difference Formulas

If the function f(x) can be evaluated at values that lie to the left and right of x, then the best two-point formula will involve abscissas that are chosen symmetrically on both sides of x.

Theorem 6.1 (Centered Formula of Order O(h?)). Assume that f e C3[a, b] and that x- h, x, x + he la, b]. Then

<!-- formula-not-decoded -->

Furthermore, there exists a number c = c(x) € [a, b] such that

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

The term E(f, h) is called the truncation error.

Proof. Start with the second-degree Taylor expansions f(x) = Pz(x) + E2(x), ahout x, for f(x + h) and f(x - h):

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

After (6) is subtracted from (5), the result is

<!-- formula-not-decoded -->

Since f(3) (x) is continuous, the intermediate value theorem can be used to find a value c so that

<!-- formula-not-decoded -->

This can be substituted into (7) and the terms rearranged to yield

<!-- formula-not-decoded -->

The is ero the right sade of pris the central difference formula (3), the second uppose that the value of the third derivative f (3) (c) does not change too rapidly hen the truncation error in (4) goes to zero in the same manner as h?, which is er pressed by using the notation O(h2), When computer calculations are used, it is not desirable to choose h too small. For this reason it is useful to have a formula for approximating f'(x) that has a truncation error term of the order O(ht).

Theorem 6.2 (Centered Formula of Order O (h$). Assume that f € CLa, b] and that x - 2h, x - h, x, x th, t + 2h e [a, b]. Then

<!-- formula-not-decoded -->

Furthermore, there exists a number c = c(x) € [a, b] such that

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

Proof. One way to derive formula (10) is as follows. Start with the difference betv con the fourth-degree Taylor expansions f(x) = P4(x) + E4(x), aboutx, of f(x + h) and f(x - h):

<!-- formula-not-decoded -->

Then use the step size 2h, instead of h, and write down the following approximation:

<!-- formula-not-decoded -->

Next multiply the terms in equation (12) by 8 and subtract (13) from it. The terms involving f(3)(x) will be eliminated and we get

<!-- formula-not-decoded -->

If f(S) (x) has one sign and if its magnitude does not change rapidly, we can find a value c that lies in [x - 2h, x + 2h] so that

<!-- formula-not-decoded -->

After (15) is substituted into (14) and the result is solved for f'(x), we obtain

The first term on the right side of (16) is the central-difference formula (10), and the second term is the truncation error, the theorem is proved.

Suppose that | f (5) (c)| is bounded for c € [a, b]; then the truncation error in (11) goes to zero in the same manner as ht, which is expressed with the notation O (ht). Now we can make a comparison of the two formulas (3) and (10). Suppose that f(x) has five continuous derivatives and that If (3)(c)| and If (5) (c)) are about the same. Then the truncation error for the fourth-order formula (10) is O(h4) and will go to zero faster than the truncation error O(h2) for the second-order formula (3). This permits the use of a larger step size.

## Example 6.2. Let f(x) = cos(x)

- (a) Use formulas (3) and (10) with step sizes h = 0.1, 0.01, 0.001, and 0.0001, and calculate approximations for f'(0.8). Carry nine decimal places in all the calculations.
- (b) Compare with the true value f'(0.8) = - sin(0.8).
- (a) Using formula (3) with h = 0.01, we get

<!-- formula-not-decoded -->

Using formula (10) with h = 0.01, we get

<!-- formula-not-decoded -->

= -0.717356108.

Table 6.2 Numerical Differentiation Using Formulas (3) and (10)

|   Step size |   pproximation b ormula (3 |   Error using formula (3) | proximation I rmula (I   |   Error using formula (10) |
|-------------|----------------------------|---------------------------|--------------------------|----------------------------|
|      0.1    |                  -0.716161 |               -0.001195   | -0.717353703             |                 -2.389e-05 |
|      0.01   |                  -0.717344 |               -1.1941e-05 | -0.717356108             |                  1.7e-08   |
|      0.001  |                  -0.717356 |               -9.1e-08    | - 0.717356167            |                  7.6e-08   |
|      0.0001 |                  -0.71736  |               -3.909e-06  | -0.717360833             |                  4.742e-06 |

(b) The error in approximation for formulas (3) and (10) turns out to be - 0.000011941 and 0.000000017, respectively, In this example, formula (10) gives a better approximation to f'(0.8) than formula (3) when h = 0.01. The error analysis will illuminate this example and show why this happened. The other calculations are summarized in Table 6.2.

## Error Analysis and Optimum Step Size

An important topic in the study of numerical differentiation is the effect of the computer's round-off error. Let us examine the formulas more closely. Assume that al computer is used to make numerical computations and that

<!-- formula-not-decoded -->

where f(x0 - h) and f(xo + h) are approximated by the numerical values y-| and yı and e-i and el are the associated round-off errors, respectively. The following resul indicates the complex nature of error analysis for numerical differentiation.

Corollary 6.1 (a). Assume that f satisfies the hypotheses of Theorem 6.1 and use the computational formula

<!-- formula-not-decoded -->

The error analysis is explained by the following equations:

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

where the total error term E(f, h) has a part due to round-off error plus a part due !' truncation error.

Corollary 6.1(b). Assume that f satisfies the hypotheses of Theorem 6.1 and that numerical computations are made. Ifle-1| ≤€, leil ≤ 6, and M = maxasx=blIf 3)(x)I).

<!-- formula-not-decoded -->

and the value of h that minimizes the right-hand side of (19) is

<!-- formula-not-decoded -->

When h is small, the portion of (19) involving (el - e-i)/2h can be relatively large. In Example 6.2, when h = 0.0001, this difficulty was encountered. The roundoff errors are

<!-- formula-not-decoded -->

The truncation error term is

<!-- formula-not-decoded -->

The error term E(S, h) in (19) can now be estimated:

<!-- formula-not-decoded -->

Indeed, the computed numerical approximation for the derivative usingh = 0.0001 is found by the calculation

<!-- formula-not-decoded -->

and a loss of about four significant digits is evident. The error is - 0.000003909 and

When formula (21) is applied to Example 6.2, we can use the bound | f (3) (x)! | sin(x)| ≤ 1 = M and the value € = 0.5 x 10-9 for the magnitude of the round

<!-- image -->

'orollary 6.2(a). Assume that f satisfies the hypotheses of Theorem 6.2 and ust It omputational formu

<!-- formula-not-decoded -->

The error analysis is explained by the following equations:

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

where the total error term E(f, h) has a part due to round-off error plus a part due to truncation error.

Corollary 6.2(b). Assume that f satisfies the hypotheses of Theorem 6.2 and that numerical computations are made. If lek| ≤ € and M = maxasxsbllf (5) (x)I), ther

<!-- formula-not-decoded -->

and the value of h that minimizes the right-hand side of (25) is

<!-- formula-not-decoded -->

Figure 6.4 Finding the optimum step size h = 0.022388475 when formula (26) is applied to f(x) = cos(x) in Example 6.2.

<!-- image -->

When formula (25) is applied to Example 6.2, we can use the bound |f (5) (x)| ≤ | sin(x)| ≤ 1 = M and the value € = 0.5 × 10-9 for the magnitude of the roundoff error. The optimal value for h is easily calculated: h = (22.5 × 10-9/4)1/5 = 0.022388475. The step size h = 0.01 was closest to the optimal value 0.022388475, and it gave the best approximation to f'(0.8) among the four choices involving for-

We should not end the discussion of Example 6.2 without mentioning that numerical differentiation formulas can be obtained by an alternative derivation. They can he derived by differentiation of an interpolation polynomial. For example, the Lagrange form of the quadratic polynomia! p2(x) that passes through the three points i0.7, cos(0.7)), (0.8, cos(0.8)), and (0.9, cos(0.9)) is

<!-- formula-not-decoded -->

I! polynomial can be expanded to obtain the usual form:

<!-- formula-not-decoded -->

A nilar computation can be used to obtain the quartic polynomial p4(x) that passes thigh the points (0.6, cos(0.6)), (0.7, cos(0.7)), (0.8, cos(0.8)), (0.9, cos(0.9)), and

<!-- formula-not-decoded -->

...

Figure 6.5 (a) The graph of y = cos(x) and the interpolating polynomial p2(x) usc:! to estimate f'(0.8) = p,(0.8) =-0.716161095. (b) The graph of y = cos(i) and the interpolating polynomial pa (x) used to estimate f'(0.8) = p4(0.8) = -0.717353703.

<!-- image -->

When these polynomials are differentiated, they produce p', (0.8) = -0.716161045 and p' (0.8) = -0.717353703, which agree with the values listed under h = 0.1 in Table 6.2. The graphs of pz(x) and pa(x) and their tangent lines at (0.8, cos(0.8) are shown in Figure 6.5(a) and (b), respectively.

## Richardson's Extrapolation

In this section we emphasize the relationship between formulas (3) and (10). Li fe = f(xx) = f(xo + kh), and use the notation Do(h) and Do (2h) to denot. the approximations to f'(x) that are obtained from (3) with step sizes h and 2h, respec tively:

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

If we multiply relation (27) by 4 and subtract relation (28) from this product. then the terms involving C cancel and the result is

<!-- formula-not-decoded -->

Next solve for f'(xo) in (29) and get

<!-- formula-not-decoded -->

The last expression in (30) is the central-difference formula (10).

Example 6.3. Let f(x) = cos(x). Use (27) and (28) with h = 0.01, and show how the linear combination (4Do(1) - Do (24)) /3 in (30) can he used to obtain the approximation o f (0.8) given in (10). Carry nine decimal places in all the calculations and

Ise (27) and (28) with h = 0.01 to ge

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Now the linear combination in (30) is computed:

<!-- formula-not-decoded -->

This is exactly the same as the solution in Example 6.2 that used (10) directly to approx:mnse f'(0.8). ·

The method of obtaining a formula for f'(x) of higher order from a formula of lower order is called extrapolation. The proof requires that the error term for (3) can e expanded in a series containing only even powers of h. We have already seen hov o use step sizes h and 2h to remove the term involving h?. To see how ht is removes

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Suppose that f(5) (x) has one sign and does not change too rapidly; then the assumpand cha, 05) he res 1%(e2) can be used to eliminate the terms involving h* in (3i)

<!-- formula-not-decoded -->

The general patter for improving calculations is stated in the next result.

Theorem 6.3 (Richardson's Extrapolation). Suppose that two approximations of order O (h2*) for f'(xo) are Dx-1(h) and Dk-, (2h) and that they satisfy

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Then an improved approximation has the form

<!-- formula-not-decoded -->

The following program implements the centered formula of order O(h2), equalion (3), to approximate the derivative of a function at a given point. A sequence «i pproximations (Dx) is generated, where the centered interval for Dk+1 is one-tenth a ong as the centered interval for De. The output is a matrix L=CH' D'E'l. where is a vector containing the step sizes, D is a vector containing the approximations to the derivative, and E is a vector containing the error bounds. Note. The function f needto be input as a string; that is, 'f'.

## Program 6.1 (Differentiation Using Limits). To approximate f'(x) numerically by generating the sequence

<!-- formula-not-decoded -->

until | Dnt1 - Drl ≥ ID, - Da-ll or |Dn - Da-Il &lt; tolerance, which is an attempt : to find the best approximation f(x) = Dn.

function [L, n]=difflim(f,*,toler)

```
%Input - I is the function input as a string 'f' % - * is the differentiation point % - toler is the tolerance for the error %Output-L*[H' D' E']: % H is the vector of step sizes % D is the vector of % approximate derivatives E is the vector of error bounds % - n is the coordinate of the ''best approximation': max1=15; h=1; H(1)=h; D(1) =(feval (f,xth)-feval (f,x-h))/ (2*h) ;
```

Program 6.2 implements Theorem 6.3 (Richardson's extrapolation). Note that, the expression for the elements in row j is algebraically equivalent to formula (36).

```
E (1) =0; R (1) =0; for 1=1:2 h=b/10; H (a+1) =h; D(n+1) = (feval (f, x+b) - feval (f, x-b)) / (2*h) ; E(n+1)=abs(D(n+1)-D(n)) ; R (1+1)=2*E(I+1) * (abs(D(a+1))+abs(D(x))teps); end n=2; while((E(n)>E(nt1))&(R(n)>toler)) &n<max1 H (n+2) =h; D(1+2) = (feval (f,xth)-feval (f,x-b))/ (2*h) ; E(n+2) =abs (D(n+2)-D(n+1)) ; R (1+2)=2*E(n+2)*(abs(D(n+2))+abs(D(a+1))teps) ; n=n+1; end n=length (D) -1; I=[H' D'E'];
```

Program 6.2 (Differentiation Using Extrapolation). To approximate f'(x) nulower-triangular matrix. The first column is

<!-- formula-not-decoded -->

and the elements in row j are

<!-- formula-not-decoded -->

function [D, err, relerr, a]=diffext (f, x, delta, toler)

%Input -f is the function input as a string 'f'

%

- delta is the tolerance for the erIOI

%

- toler is the tolerance for the relative error

Output - D is the matrix of approximate derivatives

- err is the error bound

```
% - relert is the relative error bound - I is the coordinate of the ''best approximation'' err=1; · relerr=1; n=1; j=1; D (1, 1) = (feval (f,xth)-feval (f,x-h))/(2*h) ; while relerr>toler & err>delta &j<12 h=h/2; D (j+ 1, 1) = (feval (f,xth) -feval (f,x-b))/ (2*h) ; for k=1: j D(j+1,k+1)=D(j+1,k)+(D(j+1, k)-D(j, k))/((4"k)-1); err=abs(D(j+1, j+1)-D(j,j)) ; relerr=2*err/(abs(D(j+1,j+1))+abs(D(j,j))teps) ; j=j+1; end [n, n] = size (D) ;
```

## Exercises for Approximating The Derivative

1. Let f(x) = sin(x), where x is measured in radians.
2. (a) Calculate approximations to f'(0.8) using formula (3) with h = 0.1, 4 = 0.01, and h = 0.001. Carry eight or nine decimal places.
3. (b) Compare with the value f'(0.8) = cos(0.8).
4. (c) Compute bounds for the truncation error (4). Use

<!-- formula-not-decoded -->

for all cases.

2. Let f(x) = ex.
2. (a) Calculate approximations to f'(2.3) using formula (3) with h = 0.1, h = ( and h = 0.001. Carry eight or nine decimal places.
3. (b) Compare with the value f'(2.3) = e23.
4. (c) Compute bounds for the truncation error (4), Use

<!-- formula-not-decoded -->

for all cases.

3. Let f(x) = sin(x), where x is measured in radians.
2. (a) Calculate approximations to J' (0.8) using formula (10) with h = 0.1 and h = 0.01, and compare with f'(0.8) = cos (0.8).
3. (c) Compute bounds for the truncation error (11). Use
4. (b) Use the extrapolation formula in (29) to compute the approximations to f'(0.8) in part (a).

<!-- formula-not-decoded -->

for both cases.

4. Let f(x) = e*.
2. (b) Use the extrapolation formula in (29) to compute the approximations to f'(2.3) in part (a).
3. (a) Calculate approximations 10 f'(2.3) using formula (10) with h = 0.1 and h = 0.01, and compare with f'(2.3) = e23
4. (c) Compute bounds for the truncation error (11). Use

<!-- formula-not-decoded -->

for both cases.

5. Compare the numerical differentiation formulas (3) and (10). Let f(x) = x3 and find approximations for f'(2).
2. (b) Use formula (10) with h = 0.05.
3. (a) Use formula (3) with h =0.05.
4. (c) Compute bounds for the truncation errors (4) and (11).
6. (a) Use Taylor's theorem to show that

<!-- formula-not-decoded -->

- (b) Use part (a) to show that the difference quotient in equation (2) has error of order 0(h) = -hf(2)(c)/2.
- (c) Why is formula (3) better to use than formula (2)?
- Partial difierentiation formulas. The partial derivative Jo(x. y) of f(x. y) with re larly, fy (x, y) is found by holding × fixed and differentiating with respect to y. Formula (3) can be adapted to partial derivatives

<!-- formula-not-decoded -->

- (a)Letf(x,y) = xy/(x + y). Calculate approximations to fx (2, 3) and fy (2, 3) using the formulas in (i) with h = 0.1, 0.01, and 0.001. Compare with the values obtained by differentiating f(x. y) partially.

- (b) Letz = f(x, y) = arctan(y/x) where z is in radians. Calculate approximations to fx (3, 4) and fy (3, 4) using the formulas in (i) with h = 0.1, 0.01, and 0.001. Compare with the values obtained by differentiating f(x, y) partially.
8. Complete the details that show how (33) is obtained from equations (31) and (33›
9. (a) Show that (21) is the value of h that minimizes the right-hand side of (20).
- (b) Show that (26) is the value of h that minimizes the right-hand side of (25)
10. The voltage E = E(t) in an electrical circuit obeys the equation E(t) = L(dI/dr i R/ (t), where R is resistance and L is inductance. Use L = 0.05 and R = 3 and values for I(t) in the table following.
- (a) Find I'(1.2) by numerical differentiation, and use it to compute E(1.2).
11. The distance D = D(1) traveled by an object is given in the table following.
- (b) Compare your answer with I (t) = 10e 1/10 sin(21).
- (a) Find the velocity V (10) by numerical differentiation.
2. Let f(x) be given by the table following. The inherent round-off error has the boun ek| ≤ 5 × 10-%. Use the rounded values in your calculation.
- (b) Compare your answer with D(1) =-70+71+70e-1/10.

|     |   1(t) |
|-----|--------|
| 1   | 8.2277 |
| 1   | 7.2428 |
| 1.2 | 5.9908 |
| 1.3 | 4.526  |
| 1.4 | 2.9122 |

| D(1)                                               |
|----------------------------------------------------|
| 17.453 9.0 27.453 10.0 &#124; 25.752 &#124; 30.301 |
| 11.0 12.0&#124;35.084                              |

|                                           | * 5(x) = cOS(x)                                          |
|-------------------------------------------|----------------------------------------------------------|
| 1.100 1.190 1.199 1.200 1.201 1.210 1.300 | 0.45360 0.37166 0.36.329 0.36236 0.36143 0.35302 0.26750 |

-

- (a) Find a = roximations for f'(1.2) using formula (17) with h = 0.1. h = 0.01.
- (b) Compare with f'(1.2) = - sin(1.2) = -0.93204.
- (c) Find the total error bound (19) for the three cases in part (a).
13. Let f(x) be given by the table following. The inherent round-off error has the bound lexl ≤ 5 x 10-6. Use the rounded values in your calculations.
- (a) Find approximations for f'(3.0) using formula (17) with h = 0.1, h = 0.01. and h = 0.001.
- (b) Compare with f'(3.0) = | = 0.33333.
- (c) Find the total error bound (19) for the three cases in part (a).
14. Suppose that a table of the function f(xx) is computed where the values are rounded off to three decimal places and the inherent round-off error is 5 × 10-4. Also, assume
- (a) Find the best step size h for formula (17).
- (b) Find the best step size h for formula (22).
15. Let f(x) be given by the table following. The inherent round-off error has the bound lex| ≤ 5 × 10-6. Use the rounded values in your calculations.
- (a) Approximate f'(1.2) using (22) with h = 0.1 and h = 0.001.
- (b) Find the total error bound (24) for the two cases in part (a).

|                                     | f(x) = In(x)                                            |
|-------------------------------------|---------------------------------------------------------|
| 2.900 2.990 2.999 3.000 3.001 3.010 | 1.06471 1.09527 1.09828 1.09861 1.09895 1.10194 1.13140 |
| 3.100                               |                                                         |

|       |   f(x) = cOs(x) |
|-------|-----------------|
|       |         0.5403  |
|       |         0.4536  |
|       |         0.36422 |
|       |         0.36329 |
|       |         0.36236 |
|       |         0.36143 |
|       |         0.36049 |
|       |         0.2675  |
| 1.400 |         0.16997 |

16. Let f(x) be given by the table following. The inherent round-off error has the bound lexi ≤ 5 × 10-%. Use the rounded values in your calculations.
2. (a) Approximate f'(3.0) using (22) with h = 0.1 and h = 0.001.
3. (b) Find the total error bound (24) for the two cases in part (a).

|       |   f(x) = In(x) |
|-------|----------------|
| 2.8   |        1.02962 |
| 2.9   |        1.06471 |
| 2.998 |        1.09795 |
| 2.999 |        1.09828 |
| 3     |        1.09861 |
| 3.001 |        1.09895 |
| 3.002 |        1.09928 |
| 3.1   |        1.1314  |
| 3.2   |        1.16315 |

## Algorithms and Programs

1. Use Program 6.1 to approximate the derivatives of each of the following functions at the given value of t. Approximations should be accurate to 13 decimal places. Note. It may be necessary to change the values of max1 and the initial value of h in the program.
2. ) f(x) = tan i cos!. Y5 + sin(x)):* = 1+v5 3 (c) f(x) = sin(cos(1/x)); x = 1/N2 (d) f(x) = sin(x3- 7x" +6x+8):x= 1-v5 (e) f(x) =x**; x = 0.0001
3. f(X)=60x45-32x33+233x517x2-77:X =1/N3
2. Modify Program 6.1 to implement the centered formula (10) of order O (h*). Use this program to approximate the derivatives of the functions given in Problem 1. Again. approximations should be accurate to 13 decimal places.
3. Use Program 6.2 to approximate the derivatives of the functions given in Problem 1 Again, approximations should be accurate to 13 decimal places. Note. It may be necessary to change the initial values of err, relerr, and h.

## 6.2 Numerical Differentiation Formulas

## More Central-difference Formulas

The formulas for f'(x) in the preceding section required that the function can be computed at abscissas that lie on both sides of x, and they were referred to as centraldifference formulas. Taylor series can be used to obtain central-difference formulas for the higher derivatives. The popular choices are those of order O(h2) and O(ht) and are given in Tables 6.3 and 6.4. In these tables we use the convention that jk = f(xo+kh) fork = -3, -2, - 1, 0, 1, 2, 3.

For illustration, we will derive the formula for f" (x) of order O(12-) in Table 6.3 Start with the Taylor expansions

<!-- formula-not-decoded -->

Table 6.3 Central-difference Formulas of Order 0(42)

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Table 6.4 Central-difference Formulas of Order O (h*)

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Adding equations (1) and (2) will eliminate the terms involving the odd derivatives f'(x), j(3)(x), f15)(x),...:

<!-- formula-not-decoded -->

Solving equation (3) for f" (x) yields

<!-- formula-not-decoded -->

If the series in (4) is truncated at the fourth derivative, there exists a value , that lies in Ix - h, t + hI so that

<!-- formula-not-decoded -->

This gives us the desired formula for approximating f" (x):

<!-- formula-not-decoded -->

Example 6.4. Let f(x) = cos(x).

- (a) Use formula (6) with h = 0.1, 0.01, and 0.001 and find approximations to (" (0.8). Carry nine decimal places in all calculations.

(a) The calculation for h = 0.01 is

- (b) Compare with the true value f"(0.8) = - cos(0.8).

<!-- formula-not-decoded -->

(b) The error in this approximation is -0.000016709. The other calculations are sumn..rized in Table 6.5. The error analysis will illuminate this example and show why h = 0.01 was best.

Table 6.5 Numerical Approximations to f'"(x) for Example 6.4

| Step size               | Approximation by formula (6)           | Error using formula (6)                |
|-------------------------|----------------------------------------|----------------------------------------|
| h= 0.1 h= 0.01 h= 0.001 | -0.696126300 -0.696690000 -0.696000000 | -0.000580409 -0.000016709 -0.000706709 |

## Error Analysis

Let fk = yk + ex, where ek is the error in computing f(x), including noise in measurement and round-off error. Then formula (6) can be written

<!-- formula-not-decoded -->

The error term E(h, f) for the numerical derivative (7) will have a part due to roundoff error and a part due to truncation error:

<!-- formula-not-decoded -->

If it is assumed that each error ek is of the magnitude €, with signs that accumulate enors, and that | f (x)| ≤ M, then we get the following error bound:

<!-- formula-not-decoded -->

If h is small, then the contribution 4€/ h' due to round-off error is large. When h i large, the contribution Mh?/12 is large. The optimum step size will minimize the quantity

<!-- formula-not-decoded -->

Setting g'(h) = 0 results in -8€/h3 + Mh/6 = O, which yields the equation ii = 48€/M, from which we obtain the optimal value:

<!-- formula-not-decoded -->

I hen formula (11) is applied to Example 6.4, use the bound |/ (4) (x)I ≤ | cos(x)! = 1 = M and the value € = 0.5 × 10-9. The optimal step size is h = (24 × 10-9/1)V4 = 11.01244666, and we see that h = 0.01 was closest to the optimal value.

Since the portion of the error due to round off is inversely proportional to the square of h, this term grows when h gets small. This is sometimes referred to as the step-size dilemma. One partial solution to this problem is to use a formula of higher order so that a larger value of h will produce the desired accuracy. The formula for f"(x) of order O(h*) in Table 6.4 is

<!-- formula-not-decoded -->

The error term for (12) has the form

<!-- formula-not-decoded -->

where c lies in the interval [x - 2h, x + 2h]. A bound for |E (f, h)| is

<!-- formula-not-decoded -->

where | f (6) (x)| ≤ M. The optimal value for h is given by the formula

<!-- formula-not-decoded -->

Example 6.5. Let f(x) = cos(x).

- (a) Use formula (12) with h = 1.0, 0.1, and 0.01 and find approximations to f"(0.8). Carry nine decimal places in all the calculations.
- (b) Compare with the true value f" (0.8) = - cos(0.8).
- (c) Determine the optimal step size.
- (a) The calculation for h = 0.1 is

<!-- formula-not-decoded -->

- (b) The error in this approximation is - 0.000000751. The other calculations are summarized in Table 6.6.
- (c) When formula (15) is applied, we can use the bound | f(6) (x)| &lt; | cos(x)! &lt; | = M and the value 6 = 0.5 × 10-9. These values give the optimal step size h = (120 × 10-9/11/6 = 0.070231219

Table 6.6 Example 6 Numerical Approximations to f"(x) For

| Step size           | Approximation by formula (12)          | Error using formula (12)               |
|---------------------|----------------------------------------|----------------------------------------|
| h=1.0 h= 0.1 h=0.01 | -0.689625413 -0.696705958 -0.696690000 | -0.007081296 -0.000000751 -0.000016709 |

Table 6.7 Forward- and Backward-difference Formulas of Order O(h2)

<!-- formula-not-decoded -->

Generally, if numerical differentiation is performed, only about half the accuracy of which the computer is capable is obtained. This severe loss of significant digits will almost always occur unless we are fortunate to find a step size that is optimal. Hence we must always proceed with caution when numerical differentiation is performed. The difficulties are more pronounced when working with experimental data, where the function values have been rounded to only a few digits. If a numerical derivative must be obtained from data, we should consider curve fitting, by using least-squares techniques, and differentiate the formula for the curve.

## Differentiation of the Lagrange Polynomial

If the function must be evaluated at abscissas that lie on one side of xo, the centra difference formulas cannot be used. Formulas for equally spaced abscissas that lie t, the right (or left) of xo are called forward (or backward) difference formulas. Thes. formulas can be derived by differentiation of the Lagrange interpolation polynomia.. Some of the common forward- and backward-difference formulas are given in Ta

Example 6.6. Derive the formula

<!-- formula-not-decoded -->

Start with the Lagrange interpolation polynomial for f(t) based on the four points xo. *1, X2. and x3.

<!-- formula-not-decoded -->

Differentiate the products in the numerators twice and get

<!-- formula-not-decoded -->

Then substitution of t = xo and the fact that x; - xj = (i - j)h produces

<!-- formula-not-decoded -->

and the formula is established.

## Example 6.7. Derive the formula

<!-- formula-not-decoded -->

Start with the Lagrange interpolation polynomial for f(t) based on the five points xo. x1,x2, x3, and x4.

<!-- formula-not-decoded -->

Differentiate the numerators three times, then use the substitution x; - xj = (i - j)h in the denominators and get

<!-- formula-not-decoded -->

Then substitution of t = xo in the form 1 - x; = x0 - xy = - jh produces

<!-- formula-not-decoded -->

and the formula is established.

## Differentiation of the Newton Polynomial

In this section we show the relationship between the three formulas of order O(h') for approximating f'(x), and a general algorithm is given for computing the numeri..i derivative. In Section 4.3 we saw that the Newton polynomial P(t) of degree N = 2 that approximates f(t) using the nodes to, f1, and t2 is

<!-- formula-not-decoded -->

where ao = f(to), a1 = (f(1) - f(10))/(11 - 10), and

<!-- formula-not-decoded -->

The derivative of P(t) is

<!-- formula-not-decoded -->

and when it is evaluated at t = to, the result is

<!-- formula-not-decoded -->

Observe that the nodes (ik) do not need to be equally spaced for formulas (16) through (18) to hold. Choosing the abscissas in different orders will produce difference formulas for approximating f'(x).

Case (i): Ifto =x,11=x+h, and t2 = x + 2h, then

<!-- formula-not-decoded -->

When these values are substituted into (18), we get

<!-- formula-not-decoded -->

This is simplified to obtain

<!-- formula-not-decoded -->

which is the second-order forward-difference formula for f(x).

Case (ii): If to = x, 11 = x +h, and 12 = x - h, then

<!-- formula-not-decoded -->

I hen these values are substituted into (18), we get

This is simplified to obtain

<!-- formula-not-decoded -->

minich is the second-order central-difference formula for f'(x).

Case (iii): If to = x, 11= x - h, and tz = x - 2h, then

<!-- formula-not-decoded -->

These values are substituted into (18) and simplified to get

<!-- formula-not-decoded -->

which is the second-order backward-difference formula for f'(x).

The Newton polynomial P(1) of degree N that approximates f (t) using the nodes In. :1,..., IN iS

<!-- formula-not-decoded -->

The derivative of P(t) is

<!-- formula-not-decoded -->

When P'(r) is evaluated at t = to, several of the terms in the summation are zero. and P'(to) has the simpler form

<!-- formula-not-decoded -->

The kth partial sum on the right side of equation (24) is the derivative of the Newtor. polynomial of degree k based on the first k nodes. If

forms a set of N + 1 equally spaced points on the real axis, the kth partial sum is an approximation to f'(to) of order O (hk-1).

The following program is an extension of Program 4.2 and can be used to implement formula (24). Note that the nodes do not need to be equally spaced. Also, it computes the derivative at only one point f'(*o).

Suppose that N = 5. If the five nodes are t = x + hk fork = 0, 1, 2, 3, and 4. then (24) is an equivalent way to compute the forward-difference formula for f'(x) o order O(h*). If the five nodes (t) are chosen to be 10 = x, 1 = * + h, 12 = * - h 13 = x + 2h, and 14 = x - 2h, then (24) is the central-difference formula for f'(x) ol order O(h4). When the five nodes are ik = x-kh, then (24) is the backward-difference formula for f'(x) of order O (h4).

Program 6.3 (Differentiation Based on N + 1 Nodes). To approximate f'(x) numerically by constructing the Nth-degree Newton polynomial and using f'(x) = P'(x) as the final answer. The method must be used at xo The points can be rearranged (xx, X0,... xx-1, Xk+1,..., xN} to compute f'(xx) = P' (xx).

```
function [A, df]=diffnew (X,Y) %Input - X is the 1xn abscissa vector % - Y is the 1xn ordinate vector /Output - A is the 1xn vector containing the coefficients of the Nth-degree Newton polynomial - df is the approximate derivative A=Y; N= length (X); for j=2: N for *=N: -1: 1 A (k) = (A(k)-A(k-1))/(X(k)-X(k-j+1)) ; end end xO=X (1) : df=A (2) : prod=1;
```

```
11=length (A) -1; for k=2: n1 prod-prod* (X0-X (k)) ; df=df+prod*A(k+1) ; end
```

## Exercises for Numerical Differentiation Formulas

1. Letf(x) = In(x) and carry eight or nine decimal places.
2. (a) Use formula (6) with h = 0.05 to approximate f" (5).
3. (b) Use formula (6) with h = 0.01 to approximate f" (5).
4. (d) Which answer, (a), (b), or (c), is most accurate?
5. (e) Use formula (12) with / = O.1 to approximate f"(5).
2. Letf (x) = cos(x) and carry eight or nine decimal places.
7. (b) Use formula (6) with h = 0.01 to approximate f"'(1).
8. (a) Use formula (6) with h = 0.05 to approximate f"(1).
9. (c) Use formula (12) with h = 0.1 to approximate f"(1).
3. Consider the table for f(x) = In(x) rounded to four decimal places.
11. (d) Which answer, (a), (b), or (c), is most accurate?
4. Consider the table for f(x) = cos(x) rounded to four decimal places.

|                          | * f(x) = In(x)                     |
|--------------------------|------------------------------------|
| 4.90 4.95 5.00 5.05 5.10 | 1.5892 1.5994 1.6094 1.6194 1.6292 |

```
(a) Use formula (6) with h = 0.05 to approximate f'(5). (b) Use formula (6) with h = 0.01 to approximate f"(5). (c) Use formula (12) with 4 = 0.05 to approximate f" (5) (d) Which answer, (a), (b), or (c), is most accurate?
```

|      | f(x) = cos(x) i   |
|------|-------------------|
| 0.90 | 05816             |
| 0.95 |                   |
| 1.00 | 0.5403            |
| 1.05 | 0.4976            |
|      | 0.4536            |

1.10

- Use formula (6) with h =: 0.05 to approximate f"(1).
- Use formula (6) with h = 0.01 to approximate f"(1).
- Use formula (12) with h = 0.05 to approximate f"(1).
- Which answer, (a), (b), or (c), is most accurate?
5. Use the numerical differentiation formula (6) and h = 0.01 to approximate f" (1) for
- (a) f(x)=x"
- (b) f(x) = x*
6. Use the numerical differentiation formula (12) and h = 0.1 to approximate f"(1) for the functions
- (a) f(x) = x"
- (b) f(x) = x6
7. Use the Taylor expansions for f(x + h), f(x - h), f(x + 2h), and f(x - 2h) am! derive the central-difference formula:

<!-- formula-not-decoded -->

8. Use the Taylor expansions for f(x + 1), f(x - h), f(x + 2h), and f(x - 2h) and derive the central-difference formula:

<!-- formula-not-decoded -->

9. Find the approximations to f'(x) of.order O(h?) at each of the four points in the

|         | 5(x)                                |
|---------|-------------------------------------|
| 0.2 0.3 | 0.989992 0.999135 0.998295 0.987480 |

## 10. Use the approximations

|            | J(x)                                  |
|------------|---------------------------------------|
| 80 0.2 0.3 | 0.141120 0.041581 -0.058374 -0.157746 |

<!-- formula-not-decoded -->

and derive the approximation

- I1. Use formulas (16) through (18) and derive a formula for f'(x) based on the absciss:. 0=x.M1=x+h, and 12=x + +3h.
12. Use formulas (16) through (18) and derive a formula for f'(x) based on the abscissus 10=x.1=x-h, andr = x + 2h.
13. The numerical solution of a certain differential equation requires an approximation to f'"(x) + f(x) of order 0(h2).
- (a) Find the central-difference formula for f" (x) + f'(x) by adding the formulas for f'(x) and f" (x) of order O (h2).
- (b) Find the forward difference formula for f" (x) + f'(x) by adding the formulas for f'(x) and f" (x) of order 0(h2).
- (0) formula for a of order (ula for '(t) of order lt were added to a
14. Critique the following argument. Taylor's formula can be used to get the representations

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Adding these quantities results in

<!-- formula-not-decoded -->

which can be solved to obtain an exact formula for f" (x):

<!-- formula-not-decoded -->

## Algorithms and Programs

1. Modify Program 6.3 so that it will calculate P' (xM) for M = 1,2,.... N + 1.

<!-- image -->

## Numerical Integration

solid involves the following function;

<!-- formula-not-decoded -->

Since there is no analytic expression for $(x), numerical integration must be used to obtain approximate values. For example, the value $(5) is the area under the curve

<!-- image -->

Table 7 Vales of 8(4)

|   1.0 |
|-------|
|     2 |
|     3 |
|     4 |
|     5 |
|     6 |
|     7 |
|     8 |
|     9 |
|    10 |

y= f(1) = 13/(é' - 1) for 0 ≤ 1 ≤ 5 (see Figure 7.1). The numerical approximation for Ф (5) is

<!-- formula-not-decoded -->

Each additional value of $(x) must be determined by another numerical integration Table 7.1 lists several of these approximations over the interval [1, 10].

The purpose of this chapter is to develop the basic principles of numerical integration. In Chapter 9, numerical integration formulas are used to derive the predictorcorrector methods for solving differential equations.

## 7.1 Introduction to Quadrature

of sample points.

Definition 7.1. Suppose that a = X0 &lt; x1 &lt;... &lt; xM = b. A formula of the form

<!-- formula-not-decoded -->

With the property that

<!-- formula-not-decoded -->

is called a numerical integration or quadrature formula. The term EIf] is called thi truncation error for integration. The values {**)lLo are called the quadrature nodes and {well-o are called the weights.

Depending on the application, the nodes (k) are chosen in various ways. For the trapezoidal rule, Simpson's rule, and Boole's rule, the nodes are chosen to be equaliy spaced. For Gauss-Legendre quadrature, the nodes are chosen to be zeros of certair Legendre polynomials. When the integration formula is used to develop a predicto formula for differential equations, all the nodes are chosen less than b. For all applica tions, it is necessary to know something about the accuracy of the numerical solution.

Definition 7.2. The degree of precision of a quadrature formula is the positive integer n such that EL Pil = 0 for all polynomials Pi (x) of degree i ≤ n, but for which E[ P"+1] # 0 for some polynomial Pn+1 (x) of degree n + 1.

The form of E[Pi] can be anticipated by studying what happens when f(x) is a polynomial. Consider the arbitrary polynomial

of degree i. If i ≤ n, then p(nt) (x) = 0 for all x, and P(rt" (x) = (n + I)lan-1 for all x. 'Thus it is not surprising that the general form for the truncation error term is

<!-- formula-not-decoded -->

where K is a suitably chosen constant and n is the degree of precision. The proof of this general result can be found in advanced books on numerical integration.

The derivation of quadrature formulas is sometimes based on polynomial interpolation. Recall that there exists a unique polynomial PM (x) of degree ≤ M passing through the M + 1 equally spaced points ((*k. Jk)I/Lo. When this polynomial is used to approximate f(r) over [a, bl, and then the integral of f(x) is approximated by the integral of PM (x), the resulting formula is called a Newton-Cotes quadrature formula (see Figure 7.2). When the sample points xo = a and x = b are used, it is called a closed Newton-Cotes formula. The next result gives the formulas when approximating polynomials of degree M = 1, 2, 3, and 4 are used.

Theorem 7.1 (Closed Newton-Cotes Quadrature Formula). Assume that xx = xo + kh are equally spaced nodes and f. = f(xx). The first four closed Newton-Cotes

<!-- image -->

(d)

Figure 7.2 (a) The trapezoidal rule integrates y = PI (x) over [xo, x1) = [0.0, 0.5] (b) Simpson's rule integrates y = P2 (x) over [xo, x1] = [0.0, 1.0]. (c) Simpson's § rul inera. = (.) over (ko, x 1 = 1(0.0. 1.5). (d) Boole's rule integrates = Pace)

quadrature formulas are

<!-- formula-not-decoded -->

Corollary 7.1 (Newton-Cotes Precision). Assume that / (x) is sufficiently differentiable; then ELf] for Newton-Cotes quadrature involves an appropriate higher derivative. The trapezoidal rule has degree of precision n = 1. If f € C'la, b], then

<!-- formula-not-decoded -->

Simpson's rule has degree of precision n = 3. If f € C*la, b], then

<!-- formula-not-decoded -->

Simpson's 3 rule has degree of precision n = 3. If f E C*[a, b], then

<!-- formula-not-decoded -->

Boole's rule has degree of precision n = 5. If f € C°la, b], then

<!-- formula-not-decoded -->

roof of Theorem 7.1. Start with the Lagrange polynomial PM (x) based on x0, x .. *m that can be used to approximate f(x

<!-- formula-not-decoded -->

here fk = f(xx) for k = 0, 1 vained by replacing fo integrand / (x) With he polynomina Pm 4)r this is ne l in ord rethod for obtaining a Newton-Cotes integration formula:

<!-- formula-not-decoded -->

The details for the general proof of (13) are tedious. We shall give a sample proof of Simpson's rule, which is the case M = 2. This case involves the approximation polynomial

<!-- formula-not-decoded -->

Since fo, fi, and f2 are constants with respect to integration, the relations in (13) lead

<!-- formula-not-decoded -->

We introduce the change of variable × = to + ht with dx = hat to assist with the evaluation of the integrals in (15). The new limits of integration are from t = 0 to t = 2. The equal spacing of the nodes xx = xo + kh leads to xx - x; = (k - j)h and * - xx = h(1 - k), which are used to simplify (15) and get

<!-- formula-not-decoded -->

and the proof is complete. We postpone a sample proof of Corollary 7.1 until Secton 7.2.

fe = 1.13390. Apply the various quadrature formulas (4) through (7).

The step size is h = 0.5, and the computations are

<!-- formula-not-decoded -->

It is important to realize that the quadrature formulas (4) through (7) applied in the above illustration give approximations for definite integrals over different intervals. The graph of the curve y = f(x) and the areas under the Lagrange polynomials y = , (x), y = P2(x), y = P3(x), and y = P4(x) are shown in Figure 7.2(a) through (d) respectively.

In Example 7.1 we applied the quadrature rules with h = 0.5. If the end points of the interval la, b] are held fixed, the step size must be adjusted for each rule. The step sizes are h = b- a, h = (b- a)/2, h = (b- a)/3, and h = (b- a)/4 for the trapezoidal rule, Simpson's rule, Simpson's § rule, and Boole's rule, respectively. The next example illustrates this point.

Example 7.2. Consider the integration of the function f(x) = 1 + e-* sin(4x) over the fixed interval [a, b] = [0, I]. Apply the various formulas (4) through (7).

For the trapezoidal rule, h = 1 and

<!-- formula-not-decoded -->

For Simpson's rule, h = 1/2, and we get

<!-- formula-not-decoded -->

For Simpson's 3 rule, h = 1/3, and we obtain

<!-- formula-not-decoded -->

<!-- image -->

(d)

figure 7.3 (a) The trapezoidal rule used over [O, 1] yields the approximation 0.86079 (b) Simpson's rule used over [O, I] yields the approximation 1.32128. (c) Simpson' rule used over f0, 1] yields the approximation 1.31440. (d) Boole's rule used over [0. 1 yields the approximation 1.30859

For Boole's rule, h = 1/4, and the result is

<!-- formula-not-decoded -->

The true value of the definite integral is

<!-- formula-not-decoded -->

and the approximation 1.30859 from Boole's rule is best. The area under each of the Lagrange polynomials Pi(x), P(x), P(x), and Pa (x) is shown in Figure 7.3(a) through (d).

To make a fair comparison of quadrature methods, we must use the same number of function evaluations in each method. Our final example is concerned with comparing

integration over a fixed interval [a, b] using exactly five function evaluations fk = f(xk), fork = 0. 1,.... 4 for each method. When the trapezoidal rule is applied on the four subintervals [ro, xi], [x), x2), [x2, x3], and [x3, x4], it is called a composite trapezoidal rule:

<!-- formula-not-decoded -->

Simpson's rule can also be used in this manner. When Simpson's rule is applied on the two subintervals [xo, x2] and [xz, x4], it is called a composite Simpson's rule:

<!-- formula-not-decoded -->

The next example compares the values obtained with (17), (18), and (7).

composite trapezoidal rule, composite Simpson rule, and Boole's rule.

The uniform step size is h = 1/4. The composite trapezoidal rule (17) produces

<!-- formula-not-decoded -->

Using the composite Simpson's rule (18), we get

<!-- formula-not-decoded -->

We have already seen the result of Boole's rule in Example 7.2:

<!-- formula-not-decoded -->

<!-- image -->

(b)

Figure 7.4 (a) The composite trapezoidal rule yields the approximation 1.28358. (b) The composite Simpson rule yields the approximation 1.30938.

The true value of the integral is

<!-- formula-not-decoded -->

and the approximation 1.30938 from Simpson's rule is much better than the value 1.28358 obtained from the trapezoidal rule. Again, the approximation 1.30859 from Boole's rule is closest. Graphs for the areas under the trapezoids and parabolas are shown in Figure 7.4(a) and (b), respectively.

## Example 7.4. Determine the degree of precision of Simpson's § rule.

It will suffice to apply Simpson's § rule over the interval [0, 3] with the five test functions f(x) = 1, x, x?, x?, and x4. For the first four functions. Simpson's 3 rule is exact.

<!-- formula-not-decoded -->

the function f(x) = ** is the lowest power of x for which the rule is not exact.

<!-- formula-not-decoded -->

Therefore, the degree of precision of Simpson's 3 rule is n = 3.

## Exercises for Introduction to Quadrature

1. Consider integration of f(x) over the fixed interval [a, b] = [0, 1]. Apply the v: 45 quadrature formulas (4) through (7). The step sizes are h = 1, h = 5,4 = 9
2. h = ¿ for the trapezoidal rule, Simpson's rule, Simpson's § rule, and Boole's respectively.
3. (a) f(x) = sin(7X)
4. (b) f(x) = 1+ e-"cos(4x)
5. (c) f(x) = sin(x)

Remark. The true values of the definite integrals are (a) 2/ = 0.636619772367 ..., (b) (18e - cos(4) + 4 sin(4))/(17e) = 1.007459631397.., and (c) 2(sin(1) cos(1)) = 0.602337357879 .... Graphs of the functions are shown in Figures 7.5(a) through (c), respectively.

2. Consider integration of f(x) over the fixed interval [a, b] = [0, 1]. Apply the various quadrature formulas: the composite trapezoidal rule (17), the composite Simpson', rule (18), and Boole's rule (7). Use five furiction evaluations at equally spaced nodes. The uniform step size is h = 4.
2. (a) f(x) = sin(Jx)
3. (b) f(x) = 1+ ecos(4x)
4. (c) f(x) = sin(x)
3. Consider a general interval [a, b]. Show that Simpson's rule produces exact results for the functions f(x) = x'and f(x) = x3; that is,
6. (a) 5 x= dx = 3 -3 (b) 5ä x3 dx =
4. Integrate the Lagrange interpolation polynomial

<!-- formula-not-decoded -->

over the interval [xo, xi] and establish the trapezoidal rule.

Figure 7.5 (a) y = sin(rx), (b) y = 1 +e-"cos(4x), (C) y = sin(x).

<!-- image -->

<!-- formula-not-decoded -->

- 5 Determine the degree of precision of the trapezoidal rule. It will suffice to apply the trapezoidal rule over [O, 1] with the three test functions f(x) = 1, x, and x?.
- o. Determine the degree of precision of Simpson's rule. It will suffice to apply Simpson's rule over [0, 2] with the five test functions f(x) = 1, x, x?, x3, and *4. · Contrast your result with the degree of precision of Simpson's § rule.
7. Determine the degree of precision of Boole's rule. It will suffice to apply Boole's rule over [0, 4] with the seven test functions f(x) = 1,x, x7, 2', xt, r', and io
8. The intervals in Exercises 5, 6, and 7 and Example 7.4 were selected to simplify the calculation of the quadrature nodes. But, on any closed interval [a, b] over which the function f is integrable, each of the four quadrature rules (4) through (7) has the degree of precision determined in Exercises 5, 6, and 7 and Example 7.4, respectively. A quadrature formula on the interval [a, b] can be obtained from a quadrature formula on the interval [c, d] by making a change of variables with the linear function

<!-- formula-not-decoded -->

- (a) Verify that x = g(t) is the line passing through the points (c, a) and (d, b).
- (b) Verify that the trapezoidal rule has the same degree of precision on the interval [a, b] as on the interval [0, I].
- Verify that Simpson's rule has the same degree of precision on the interval (a. b) as on the interval [0, 2].
- (d) Verify that Boole's rule has the same degree of precision on the interval [a, b] as on the interval [0, 4).
9. Derive Simpson's - rule using Lagrange polynomial interpolation. Hint. After changing the variable, integrals similar to those in (16) are obtained:

<!-- formula-not-decoded -->

101. Derive the closed Newton-Cotes quadrature formula, based on a Lagrange approximating polynomial of degree 5, using the 6 equally spaced nodes I = xo + kh. where * = 0, 1,....

11. In the proof of Theorem 7.1, Simpson's rule was derived by integrating the seconddegree Lagrange polynomial based on the three equally spaced nodes xo, x1, and x2 Derive Simpson's rule by integrating the second-degree Newton polynomial based or the three equally spaced nodes xo. x1, and xz.

## 7.2 Composite Trapezoidal and Simpson's Rule

An intuitive method of finding the area under the curve y = f(x) over la, b] is by approximating that area with a series of trapezoids that lie above the intervals ([ xx. Хк+1)).

Theorem 7.2 (Composite Trapezoidal Rule). Suppose that the interval la, bl is subdivided into M subintervals [**, Xk+1l of width h = (b-a)/ M by using the equally spaced nodes x = a + kh, for k = 0, 1, ..., M. The composite trapezoidal rule for M subintervals can be expressed in any of three equivalent ways:

<!-- formula-not-decoded -->

or

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

This is an approximation to the integral of f(x) over [a, b], and we write

<!-- formula-not-decoded -->

Proof. Apply the trapezoidal rule over each subinterval [xk-], Xx] (see Figure 7.6). Use the additive property of the integral for subintervals:

<!-- formula-not-decoded -->

intermediate terms in (1b) that are multiplied by 2.

<!-- image -->

Approximating f(x) = 2 + sin(2x) with piecewise linear polynomials results in places where the approximation is close and places where it is noi. To achieve accuracy the composite trapezoidal rule must be applied with many subintervals. In the next example we have chosen to numerically integrate this function over the interval [1, 6]. Investigation of the integral over 10, 1) is left as an exercise.

Example 7.5. Consider f(x) = 2 + sin(2x). Use the composite trapezoidal rule with

11 sample points to compute an approximation to the integral of f(x) taken over [1, 6] To generate 11 sample points, we use M = 10 and h = (6 - 1)/10 = 1/2. Using

<!-- formula-not-decoded -->

Theorem 7.3 (Composite Simpson Rule), Suppose that [a, b] is subdivided into, 2M subintervals [x, *k+ 1] of equal width h = (b-a)/(2M) by using ** = a + kh for ‹ = 0. 1..... 2M. The composite Simpson rule for 2M subintervals can be expressed

in any of three equivalent ways:

<!-- formula-not-decoded -->

or

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

This is an approximation to the integral of f(x) over [a, b), and we write

<!-- formula-not-decoded -->

Proof. Apply Simpson's rule over each subinterval [x 2k-2, x2k] (see Figure 7.7). Use the additive property of the integral for subintervals:

<!-- formula-not-decoded -->

Since h/3 is a constant, the distributive law of addition can be applied to obain (4a). Formula (4b) is the expanded version of (4a). Formula (4c) groups a he intermediate terms in (4b) that are multiplied by 2 and those that are multiplies

Approximating f(x) = 2 + sin(2x) with piecewise quadratic polynomials produces places where the approximation is close and places where it is not. To achieve

Example 7.6. Consider f(x) = 2 + sin(2Vx). Use the composite Simpson rule with 11

<!-- image -->

sample points to compute an approximation to the integral of f(x) taken over [1, 6]. To generate 11 sample points, we must use M = 5 and h = (6 - 1)/10 = 1/2. Using formula (4c), the computation is

<!-- formula-not-decoded -->

## Error Analysis

The significance of the next two results is to understand that the error terms E(f, h) and Es(f, h) for the composite trapezoidal rule and composite Simpson rule are of he order 0(h?) and O (h4), respectively. This shows that the error for Simpson' ule converges to zero faster than the error for the trapezoidal rule as the step size i decreases to zero. In cases where the derivatives of f(x) are known, the formulas

<!-- formula-not-decoded -->

can be used to estimate the number of subintervals required to achieve a specified accuracy.

Corollary 7.2 (Trapezoidal Rule: Error Analysis). Suppose that [a, b] is subdivided into M subintervals [x. *k+1] of width h = (b - a) /M. The composite trape. zoidal rule

<!-- formula-not-decoded -->

is an approximation to the integral

<!-- formula-not-decoded -->

tem Er i) as th or, b), there exists a value c with a &amp; &lt; b so that thi: ey

<!-- formula-not-decoded -->

Proof. We first determine the error term when the rule is applied over [xo, x1]. Integrating the Lagrange polynomial P1 (x) and its remainder yields

<!-- formula-not-decoded -->

he term (x - xo)(x - x1) does not change sign on [xo. xil. and f(2) (c(x)) is contir ous. Hence the second Mean Value Theorem for integrals implies that there exists value cy so that

<!-- formula-not-decoded -->

U'se the change of variable x = xo + hr in the integral on the right side of (11):

<!-- formula-not-decoded -->

Now we are ready to add up the error terms for all of the intervals (k, *k+ 1]:

<!-- formula-not-decoded -->

The first sum is the composite trapezoidal rule T (f, 4). In the second term, one factor of h is replaced with its equivalenth = (b - a)/M, and the result is

and the proof of Corollary 7.2 is complete.

Corollary 7.3 (Simpson's Rule: Exror Analysis). Suppose that la, b] is subdivided into 2M subintervals [xk, Xk+1] of equal width h = (b - a)/(2M). The composite

<!-- formula-not-decoded -->

is an approximation to the integral

<!-- formula-not-decoded -->

Furthermore, if f e C*[a, b], there exists a value c with a « c « b so that the error term Es (f.h) has the form

<!-- formula-not-decoded -->

Table 7.2 The Composite Trapezoidal Rule for 5(x) = 2 + sin(2x) over [1, 6]

|   M |         |   T(S.h) |   Er (f.h) = 0(17) |
|-----|---------|----------|--------------------|
|  10 | 0.5     |  8.19385 |        -0.0103754  |
|  20 | 0.25    |  8.18605 |        -0.00257006 |
|  40 | 0.125   |  8.18412 |        -0.00064098 |
|  80 | 0.0625  |  8.18364 |        -0.00016015 |
| 160 | 0.03125 |  8.18352 |        -4.003e-05  |

Table 7.2 shows the approximations T (f, h). The antiderivative of f(x) is

<!-- formula-not-decoded -->

and the true value of the definite integral is

<!-- formula-not-decoded -->

This value was used to compute the values Er (f, 4) = 8.1834792077 - T(f. h) in Table 7.2. It is important to observe that when h is reduced by a factor of the successive errors Er (f. 1) are diminished by approximately 4. This confirms that the order is O (hZ)

Consider f(x) = 2 + sin(2x). Investigate the error when the composite Simpson rule is used over [1, 6] and the number of subintervals is 10, 20, 40, 80, and 160. Table 7.3 shows the approximations S(f, h). The true value of the integral is 8.1834792077, which was used to compute the values Es (J, 4) = 8.1834792077 - S(f. h) in Table 7.3. It is important to observe that when h is reduced by a factor of ; the successive errors Es(f. h) are diminished by approximately 1. This confirms that the order is O (44).

Example 7.9. Find the number M and the step size h so that the error Er (f, h) for the composite trapezoidal rule is less than 5 x 10-9 for the approximation f2 dx /x = T (f, h). The integrand is f(x) = 1/x and its first two derivatives are f'(x) = -1/x' and f12)(x) = 2/x'. The maximum value of |f (2) (x)| taken over [2, 7] occurs at the end point * = 2, and thus we have the bound If 2)(c)I ≤ I (2) (2)1 = 4, for 2 ≤ c ≤ 7. This is used with formula (9) to obtain

<!-- formula-not-decoded -->

Table 7.3 The Composite Trapezoidal Rule for f(x) = 2 + sin(21) over [1, 6]

|               |                               | s(f.h)                                                 | Es(f,h) = 0(44)                                        |
|---------------|-------------------------------|--------------------------------------------------------|--------------------------------------------------------|
| 5 10 20 40 80 | 0.5 0.25 0.125 0.0625 0.03125 | 8.18301549 8.18344750 8.18347717 8.18347908 8.18347920 | 0.00046371 0.00003171 0.00000204 0.00000013 0.00000001 |

The step size h and number M satisfy the relation h = 5/M, and this is used in (17) to get the relation

<!-- formula-not-decoded -->

Now rewrite (18) so that it is easier to solve for M:

<!-- formula-not-decoded -->

Solving (19), we find that 22821.77 ≤ M. Since M must be an integer, we choose M = 22.822, and the corresponding step size is h = 5/22,822 = 0.000219086640. When the composite trapezoidal rule is implemented with this many function evaluations, there is i possibility that the rounded-off function evaluations will produce a significant amount of error. When the computation was performed, the result was

<!-- formula-not-decoded -->

which compares favorably with the true value dx/x= In(x)|[=2 = 1.252762968. The error is smalier than predicted because the bound | for if 2)(c)| was used. Experimentation shows that it takes about 10,001 function evaluations to achieve the desired accuracy of 5 × 10-9, and when the calculation is performed with M = 10,000, the result is

<!-- formula-not-decoded -->

The composite trapezoidal rule usually requires a large number of function eva lations to achieve an accurate answer. This is contrasted in the next example wit Simpson's rule, which will require significantly fewer evaluations.

Example 7.10. Find the number Mi and the step size h so that the error Es(f, h) for th

If (4) (2)| = § for 2 ≤ c ≤ 7. This is used with formula (16) to obtain

<!-- formula-not-decoded -->

The step size h and number M satisfy the relation h = 5/(211), and this is used in (20) tr get the relation

<!-- formula-not-decoded -->

Now rewrite (21) so that it is easier to solve for M:

<!-- formula-not-decoded -->

Solving (22), we find that 112.95 ≤ M. Since M must be an integer, we chose M = 113 and the corresponding step size is h = 5/226 = 0.02212389381. When the composite Simpson rule was performed, the result was

<!-- formula-not-decoded -->

which agrees with fdx/x = In(x)|:=] = 1.252762968. Experimentation shows that it takes about 129 function evaluations to achieve the desired accuracy of 5 × 10-°, and when the calculation is performed with M = 64, the result is

<!-- formula-not-decoded -->

So we see that the composite Simpson rule using 229 evaluations of f(x) and the composite trapezoidal rule using 22, 823 evaluations of f(x) achieve the same accuracy. In Example 7.10, Simpson's rule required about do the number of function evaluations.

## Program 7.1 (Composite Trapezoidal Rule). To approximate the integral

by sampling f(x) at the M + 1 equally spaced points xx = a + kh, for 4 = 0, 1, 2, ....M. Notice that xo = a and xm = h.

function straprl (f, a,b, M)

```
Input - I is the integrand input as a string 'f' a and b are upper and lower limits of integration - M is the number of subintervals %Output - s is the trapezoidal role sum h= (b-a) /M; 5=0; for k=1: (M-1) x=ath*k; s=s+feval (f,x); end s=h* (feval(I, a) +feval (I,b))/2+h*s;
```

## Program 7.2 (Composite Simpson Rule). To approximate the integral

<!-- formula-not-decoded -->

by sampling f(x) at the 2M + 1 equally spaced points xic = a + kh, for k = 0, 1, 2...., 2M. Notice that x0 = a and xzм = b.

```
function s=simpr1(f,a, b,M) %Input - I is the integrand input as a string 'f % · a and b are upper and lower limits of integratio % - M is the number of subintervals % Output -s is the simpson rule sum 1= (b-a) / (2*M) ; 31=0; 82=0; for k=1:M 'y=a+h* (2*k~1); 51=81+ feval (f,x); end for k=1: (M-1)
```

x=ath*2*kc; $2=s2+feval (f,x) ; end. s=h* (feval (f', a) †feval (I, b) +4*81+2*s2)/3;

## Exercises for Composite Trapezoidal and Simpson's Rule

- (i) Approximate each integral using the composite trapezoidal rule with M = 10.
- (il) Approximate each integral using the composite Simpson rule with M = 5.
- (a) J,(1+ x2)-'dx
- (d) Jo x2e: dx
- (b) Jo (2+ sin(2X)) dx (c) Jazsd/vx
- (1) Só sin(2x)e-" dx
- (e) J, 2x cos(x) dx
2. Length of a curve. The are length of the curve y = f(x) over the interval a 5x x sl is

<!-- formula-not-decoded -->

- (i) Approximate the arc length of each function using the composite trapezoidal rule with M = 10.
- (ii) Approximate the arc length of each function using the composite Simpson rule with M = 5.
3. Surface area. The solid of revolution obtained by rotating the region under the y = f(x), where a ≤ x ≤ h, about the x-axis has surface area given by

- (a) f(x) = x3

for 05 x≤1

- (b) f(x) == sin(x)

for 0≤x 7/4

- (c) f(x) = ex

for 0 ≤ × ≤1

- (i Approximate the surface area using the composite trapezoidal rule with M =
- (i) Approximate the surface area using the composite Simpson rule with M = 5.
- Verify that the trapezoidal rule (M = 1, h = 1) is exact for polynomials of degree ≤ 1 of the form f(x) = cit + co over [O, 11.
- Use the integrand f(x) = czx? and verify that the error term for the trapezoidal rule (M = 1, h = 1) over the interval [O, I] is

- (a) f(x) = *3

for

0 ≤ × ≤ |

- (b) f (x) = sin(x)

for

0≤ X≤11/4

- (c) f (x) = ex

for

0 ≤ * &lt; 1

<!-- formula-not-decoded -->

5. (a) Verify that Simpson's rule (M = 1, h = 1) is exact for polynomials of degree ≤ 3 of the form J (x) = czx? + czx? + cit + co over [0, 2].
2. (b) Use the integrand f(x) = cax* and verify that the error term for Simpson's rule (M = 1, h = 1) over the interval [0, 2] is

<!-- formula-not-decoded -->

6. Derive the trapezoidal rule (M = 1, h = 1) by using the method of undetermined coefficients.
2. (a) Find the constants wo and wy so that fo g(t) di = wog(0) + W1g(1) is exact for the two functions g(r) = 1 and g(t) = t

Hint for part (a). You will get a linear system involving the two unknowns wo and ay.

- (b) Use the relation j (xo + ht) = g(1) and the change of variable x = xo + ht and dx = h dt to translate the trapezoidal rule over [0, 1] to the interval [x0, *1].
7. Derive Simpson's rule (M = 1, h = I) by using the method of undetermined coefficients.
- (b) Use the relation f(xo + ht) = g(r) and the change of variable x = xo + ht and dx = hdt to translate the trapezoidal rule over [0, 2] to the interval [xo, x2].
- (a) Find the constants wo, wi, and w2 so that f0 8(1) at = wog (0) + W18(1) + W2g(2) is exact for the three functions g(t) = 1, g(r) = 1, and g(t) = 12

Hint for part (a). You will get a linear system involving the three unknowns wo, w1. and w2.

8. Determine the number M and the interval width h so that the composite trapezoidal 5 x for My subinervals can be used to compute the given integral with an accuracy of
2. 1 (6) 5-x - dx
3. (e) | xe-dx
9. Determine the number M and the interval width h so that the composite Simpson rule for 2M subintervals can be used to compute the given integral with an accuracy of

Hint for part (c). 12)(x) = (x- 2)e-x.

- (b) 5-x - dx

Hint for part (c). f(4)(x) = (x-4)e-x.

10. Consider the definite integral (Lo., cos(x)dx = 2 sin(0.1) = 0.1996668.333. The following table gives approximations using the composite trapezoidal rule. Calciuliate Er (J, h) = 0.199668 - T (f, h) and confirm that the order is O(h?).
- II. Consider the definite integral /0,75 cos(x) dx = 2 sin(0.75) = 1.363271520. The following table gives approximations using the composite Simpson rule. Calculate Es(f, 1) = 1.3632775 - S(J, h) and confirm that the order is O (h").
12. Midpoint rule. The midpoint rule on [xo, x1] is

| M   | h      | S(f.h)     | ET(f.h) = 0(h2)   |
|-----|--------|------------|-------------------|
|     |        | 0.1990008  |                   |
|     |        | 0. 1995004 |                   |
|     | 0.05   | 0.1996252  |                   |
|     | 0.025  | 0.1996564  |                   |
| 16  | 0.0125 | 0.1996642  |                   |

| M   |           |   S(f.h) | Es(J,h) = 0(h4)   |
|-----|-----------|----------|-------------------|
|     | 0.75      |  1.36584 |                   |
|     | 0.375     |  1.36343 |                   |
| 4   | 0.1875    |  1.36329 |                   |
|     | 8 0.09375 |  1.36328 |                   |

<!-- formula-not-decoded -->

- Expand F(x), the antiderivative of f(x), in a Taylor series about x0 + h/2 and establish the midpoint rule on [xo, xI].
- Use part (a) and show that the composite midpoint rule for approximating the integral of f(x) over [a, b] is

<!-- formula-not-decoded -->

This is an approximation to the integral of f(x) over [a, b], and we write

<!-- formula-not-decoded -->

- (c) Show that the error term Em (f, h) for part (b) is

<!-- formula-not-decoded -->

13. Use the midpoint rule with M = 10 to approximate the integrals in Exercise 1. 14. Prove Corollary 7.3

## Algorithms and Programs

- For each integral in Exercise I, compute M and the interval width h so that the composite trapezoidal rule can be used to compute the given integral with an accuracy of nine decimal places. Use Program 7.1 to approximate each integral.
- (b) For each integral in Exercise 1, compute M and the interval width h so that the composite Simpson's rule can be used to compute the given integral with an accuracy of nine decimal places. Use Program 7.2 to approximate each integral.
2. Use Program 7.2 to approximate the definite integrals in Exercise 2 with an accuracy of 11 decimal places.
3. The composite trapezoidal rule can be adapted to integrate a function known only at a set of points. Adapt Program 7.1 to approximate the integral of a function over an interval [a, b] that passes through M given points. (Note. The nodes need not be equally spaced.) Use this program to approximate the integral of a function that passes through the points (VE + I, k' 'so
4. The composite Simpson's rule can be adapted to integrate a function known only at a set of points. Adapt Program 7.2 to approximate the integral of a function over an interval [a, b] that passes through M given points. (Note. The nodes need no ae equally spaced.) Use this program to approximate the integral of a function tha passes through the poins (R + T. T. Loo
5. Modify Program 7.1 so that it uses the composite midpoint rule (Exercise 12) to demic means in Exercise wit an acua, yof in decimal in to aproximate the
- Obtain approximations to each of the following definite integrals with an accuracy o en decimal places. Use any of the programs from this sectio

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

7. The following example shows how Simpson's rule can be used to approximate the solution of an integral equation. The equation (x) = x? + 0.1 Jo' (x° + 1)u(1) di is 1o be solved using Simpson's rule with h= 1/2. Let to = 0, 4 = 1/2, and 12 = 1; then

<!-- formula-not-decoded -->

Let

<!-- formula-not-decoded -->

Substituting xo = 0, x1 = 1/2, and xz = 1 into equation (1) yields the system of

linear equations:

<!-- formula-not-decoded -->

Substituting the solution of system (2) (vo = 0.0273, v1 = 0.2866, a2 = 1.0646) into equation (1) and simplifying yields the approximation

<!-- formula-not-decoded -->

- (a) As a check, substitute the solution into the right-hand side of the integral equation, integrate and simplify the right-hand side, and compare the result with the approximation in (3).
- (b) Use the composite Simpson rule with h = 0.5 to approximate the solution of the integral equation

<!-- formula-not-decoded -->

Use the procedure outlined in part (a) to check your solution.

## 7.3 Recursive Rules and Romberg Integration

In this section we show how to compute Simpson approximations with a special linear combination of trapezoidal rules. The approximation will have greater accuracy if one uses a larger number of subintervals. How many should we choose? The sequential process helps answer this question by trying two subintervals, four subintervals, and so on, until the desired accuracy is obtained. First, a sequence (T (J)| of trapezoidal rule approximations must be generated. As the number of subintervals is doubled, the number of function values is roughly doubled, because the function must be evaluatert at all the previous points and at the midpoints of the previous subintervals (see Figure 7.8). Theorem 7.4 explains how to eliminate redundant function evaluations and additions.

Theorem 7.4 (Successive Trapezoidal Rules). x. = a + khi subdivide la. bl into 25 ules) Supinse as of equan dehe poin=: (b - a)/2. The trapezoidal rules T(f, 4) and T (f. 2h) obey the relationship

<!-- formula-not-decoded -->

Figure 7.8 (a) T(O) is the area under 2° = 1 trapezoid. (b) T(1) is the area under 2' = 2 trapezoids. (c) I'(2) is the area under 22 = 4 trapezoids. (d) T (3) is the area under 23 = 8 trapezoids.

<!-- image -->

Definition 7.3 (Sequence of Trapezoidal Rules). Define T(0) = (h/2)(f (a) + f(b)), which is the trapezoidal rule with step size h = b - a. Then for each J ≥ 1 define I(J) = T(f. h), where T (f. h) is the trapezoidal rule with step size h = (b- a)/2'

Corollary 7.4 (Recursive Trapezoidal Rule). Start with T(0) = (h/2)(f (a) + (f(b)). Then a sequence of trapezoidal rules (T (J)) is generated by the recursive formula

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Proof. For the even nodes xo &lt; x2 &lt; ... &lt; X2M-2 &lt; X2M, we use the trapezoidal rule with step size 2h:

<!-- formula-not-decoded -->

for all of the nodes *0 &lt; 11 &lt; *2 &lt; ... &lt; X2M-| &lt; X2M, we use the trapezoidal rule

with step size h:

<!-- formula-not-decoded -->

Collecting the even and odd subscripts in (4) yields

<!-- formula-not-decoded -->

Substituting (3) into (5) results in T(J) = T(J-1)/2+hEk, fzk-1, and the proof of the theorem is complete.

Example 7.11. Use the sequential trapezoidal rule to compute the approximations T (f) T (1), T (2), and T (3) for the integral J, dx /x = In(5) - In(1) = 1.609437912.

Table 7.4 shows the nine values required to compute T(3) and the midpoints required to compute T (1), T (2), and T (3). Details for obtaining the results are as follows:

<!-- formula-not-decoded -->

Our next result shows an important relationship between the trapezoidal rule and Simpson's rule. When the trapezoidal rule is computed using step sizes 2h and ha the result is T (f, 2h) and T (f. h), respectively. These values are combined to obtain Simpson's rule:

<!-- formula-not-decoded -->

Theorem 7.5 (Recursive Simpson Rules). Suppose that (T (J)) is the sequence of trapezoidal rules generated by Corollary 7.4. If J ≥ 1 and S(J) is Simpson's rule for z' subintervals of [a. b], then S(J) and the trapezoidal rules T(J - I) and T(J) obey the relationship

<!-- formula-not-decoded -->

Table 7.4 The Nine Points Used to Compute T(3) and the Midpoints Required to Compute T(1), T (2), and T (3)

| ((x) =1             | End points for computing T(0)   | Midpoints for computing T(1)   | Midpoints for omputing T (2)   | Midpoints for computing T (3)   |
|---------------------|---------------------------------|--------------------------------|--------------------------------|---------------------------------|
| ,1.000000 19 0.0000 | 1.000000                        |                                |                                |                                 |
|                     |                                 |                                |                                | 0.666657                        |
| 2.0&#124;0.500000   |                                 |                                | 0.500000                       |                                 |
| 2.5/0.400000        |                                 |                                |                                | 0.400000                        |
| 3.0 /0.333333       |                                 | 0.333333                       |                                |                                 |
| 3.5 0.285714        |                                 |                                |                                | 0.285714                        |
| 4.0 0.250000        |                                 |                                | 0.250000                       |                                 |
| 4.5/0.222222        |                                 |                                |                                | 0.222222                        |
| 5.0 0.200000        | 0.200000                        |                                |                                |                                 |

Proof: The trapezoidal rule T (J) with step size h yields the approximation

<!-- formula-not-decoded -->

The trapezoidal rule T (J - 1) with step size 2h produces

<!-- formula-not-decoded -->

Multiplying relation (8) by 4 yields

<!-- formula-not-decoded -->

Now subtract (9) from (10) and the result is

<!-- formula-not-decoded -->

This can be rearranged to obtain

<!-- formula-not-decoded -->

The middle term in (12) is Simpson's rule S(J) = S(f, h) and hence the theorem is proved.

Example 7.12. Use the sequential Simpson rule to compute the approximations S(1), S(2), and S(3) for the integral of Example 7.11.

Using the results of Example 7.11 and formula (7) with J = 1,2, and 3, we compute

<!-- formula-not-decoded -->

In Section 7.1 the formula for Boole's rule was given in Theorem 7.1. It was obtained by integrating the Lagrange polynomial of degree 4 based on the nodes xo xI, x2, x3, and x4. An alternative method for establishing Boole's rule is mentioned When it is applied M tires over 4M equally spaced subintervals of [a, b] of step size h = (b - a)/(4M), we call it the composite Boole rule:

<!-- formula-not-decoded -->

The next result gives the relationship between the sequential Boole and Simpson rules.

Theorem 7.6 (Recursive Boole Rules). Suppose that (S(J)! is the sequence of Simpson's rules generated by Theorem 7.5. If J ≥ 2 and B(J) is Boole's rule for 2 subintervals of la, b], then B(J) and Simpson's rules S(J - 1) and S(J) obey the relationship

<!-- formula-not-decoded -->

Proof. The proof is left as an exercise for the reader.

•

Example 7.13. Use the sequential Boole rule to compute the approximations B(2) and B (3) for the integral of Example 7.11.

Using the results of Example 7.12 and formula (14) with J = 2 and 3, we compute

<!-- formula-not-decoded -->

The reader may wonder what we are leading up to. We will now show that for mulas (7) and (14) are special cases of the process of Romberg integration. Let us announce that the next level of approximation for the integral of Example 7.11 is

<!-- formula-not-decoded -->

and this answer gives an accuracy of five decimal places.

## Romberg Integration

In Section 7.2 we saw that the error terms E(f, h) and Es(f, h) for the composite

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

The palter for the remainders in (15) through (17) is extended in the following sense. Suppose that an approximation rule is used with step sizes h and 2h; then an algebraic manipulation of the two answers is used to produce an improved answer. Each successive level of improvement increases the order of the error term from O(h2N) to O(h2N+2), This process, called Romberg integration, has its strengths and weak-

The Newton-Cotes rules are seldom used past Boole's rule. This is because the weights are positive and the equally spaced abscissas are easy to compute.

A computational weakness of Romberg integration is that twice as many function evaluations are needed to decrease the error from O (h2N) to O(h2N+2). The use of the sequential rules will help keep the number of computations down. The development of Romberg integration relies on the theoretical assumption that, if f E C"la, bl for all N, then the error term for the trapezoidal rule can be represented in a series involving only even powers of h; that is,

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

A derivation of formula (19) can be found in Reference [153].

Since only even powers of h can occur in (19), the Richardson improvement prodess is used successively first to eliminate a 1, next to eliminate az, then to eliminate a3, and so on. This process generates quadrature formulas whose error terms have even

orders O(h4), 0(h°), O(h°), and so on. We shall show that the first improvement is Simpson's rule for 2M intervals. Start with I (f, 2h) and T (f, h) and the equations

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Multiply equation (21) by 4 and obtain

<!-- formula-not-decoded -->

Eliminate aj by subtracting (20) from (22). The result is

<!-- formula-not-decoded -->

Vow divide equation (23) by 3 and rename the coefficients in the series:

<!-- formula-not-decoded -->

As noted in (6), the first quantity on the right side of (24) is Simpson's rule S(f, h). This shows that Es(f. h) involves only even powers of h:

<!-- formula-not-decoded -->

To show that the second improvement is Boole's rule, start with (25) and ute down the formula involving S(f. 2h):

<!-- formula-not-decoded -->

When by is eliminated from (25) and (26), the result involves Boole's rule:

<!-- formula-not-decoded -->

The general pattern for Romberg integration relies on Lemma 7.1.

Lemma 7.1 (Richardson's Improvement for Romberg Integration). Given two approximations R(2h, K - 1) and R(h, K - 1) for the quantity &amp; that satisty

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

‹ll improved approximation has the form

<!-- formula-not-decoded -->

The proof is straightforward and is left for the reader.

Definition 7.4. Define the sequence (R(J, K) : J ≥ KI"=o of quadrature formulas for f(x) over [a, b] as follows

<!-- formula-not-decoded -->

which i taming ules. general are second imprehe ki. 2), We have already seen the patterns

<!-- formula-not-decoded -->

which are the rules in (24) and (27) stated using the notation in (31). The general rule for constructing improvements is

<!-- formula-not-decoded -->

Table 7.5 Romberg Integration Tableau

|     | R(J,0) Trapezoidal rule                                                    | R(J, I) Simpson's rule   | R(.1,2) Boole's rule   | R(J,3) Third improvement   | R(J,4) Fourth improvement   |
|-----|----------------------------------------------------------------------------|--------------------------|------------------------|----------------------------|-----------------------------|
| 2 4 | R (0, 0). R(1, 0). R (2, 0). R(3. 0). R (4, 0). R(1.1). R (2, 1). R(2, 2). | R(3, 1). R(4, 1).        | R(3, 2).. - R (4, 2).  | - R(3,3). = R (4,3).       | = R(4,4)                    |

Table 7.6 Romberg Integration Tableau for Example 7.14

|       | R(J, 0) Trapezoidal rule                                                                  | R(J, 1) Simpson's rule                                                     | R(J,2) Boole's rule                                         | R(1.3) Third improvement                     |
|-------|-------------------------------------------------------------------------------------------|----------------------------------------------------------------------------|-------------------------------------------------------------|----------------------------------------------|
| 1 2 5 | 0.785398163397 1.726812656758 1.960534166564 2.018793948078 2.033347341805 2.036984954990 | 2.040617487878 2.038441336499 2.038213875249 2.038198473047 2.038197492719 | 2.038296259740 2.038198711166 2.038197416234 2.038197427363 | 2.038197162776 2.038197426156 2.038197427064 |

For computational purposes, the values R(J, K) are arranged in the Romberg integra tion tableau given in Table 7.5.

Example 7.14. Use Romberg integration to find approximations for the definite integral

<!-- formula-not-decoded -->

The computations are given in Table 7.6. In each column the numbers are converging. o the value 2.038197427067 hahe value 203 192423067. 1 The valumin the Sis sople courgeonverge lane, to the right is faster than the adjacent column to the left.

down its rows. The errors E(J, 0) diminish by a factor of 1/4, the errors E(J, 1) diminist by a factor of 1/16, and so on. This can be observed by inspecting the entries {E(J, K)} in

Table 7.7 Romberg Error Tableau for Example 7.14

|    | h                      | E(1,0) = 0(12) &#124;   | E(J, 1) = 0(h*)   | E(J, 2) = 0(36)   | E(1,3) = 0(18)   |
|----|------------------------|-------------------------|-------------------|-------------------|------------------|
|    | b-a                    | - 1.252799263670        |                   |                   |                  |
|    | -0.311384770309        | 0.002420060811          |                   |                   |                  |
| 2  | -0.077663260503        | 0.000243909432          | 0.000098832673    |                   |                  |
| 3  | b - a -0.019403478989  | 0.000016448182          | 0.000001284099    | -0.000000264291   |                  |
| 4  | -0.004850085262        | 0.000001045980          | 0.000000019167    |                   | -0.000000000912  |
| 5  | b-a 32 -0.001212472077 | 0.000000065651          | 0.000000000296    |                   | -0.000000000003  |

Theorem 7.7 (Precision of Romberg Integration). Assume that f e C2K+2[a, b]. Then the truncation error term for the Romberg approximation is given in the formula

<!-- formula-not-decoded -->

where h = (b- a)/2', bk is a constant that depends on K, and cJ.K € [a, b]; see Reference [153], page 126.

Example 7.15. Apply Theorem 7.7 and show that

<!-- formula-not-decoded -->

The integrand is f(x) = 10x?, and f(10)(x) = 0. Thus the value K = 4 will make the error term identically zero. A numerical computation will produce R(4, 4) = 1024.

## Program 7.3 (Recursive Trapezoidal Rule). To approximate

by using the trapezoidal rule and successively increasing the number of subinterval of la, b]. The Ith iteration samples f(x) at 2! + I equally spaced point:

- # is the integrand input as a string 'f unction Tarctrap(t, a,b, n

```
and b are upper and lower limits of integration - I 1s the number of times for recursion %Dutput - I is the recursive trapezoidal rule list M=1; h=b-a; T=zeros (1,0+1); T(1) =h* (feval (I, a) +feval (1, b)) /2; for j=1:n M=2*M; h=h/2; $=0; for k=1:M/2 x=ath* (2*k-1); s=g+feval (f,x); end T(j+1) =T(j)/2+h*s; end Program 7.4 (Romberg Integration). To approximate the integral / 5(x) dx = R(J, 1) by generating a table of approximations R(J, K) for J > K and usine R(J + 1, J + 1) as the final answer. The approximations R(J, K) are stored in a special lower-triangular matrix. The elements R(J, O) of column 0 are computed using the sequential trapezoidal rule based on 2' subintervals of [a, b]; then R(J, K) is computed using Romberg's rule. The elements of row J are R(J, K) = R(J, K - 1) + : R(J,K - 1) - R(J- 1, K - 1) 4K - 1 for 1 ≤ K ≤ J. The program is terminated in the (J + 1)st row when IR(J, J) - R(J+1,J + 1)| < tol. function [R, quad, err, h] =romber (i, a, b, n, tol)
```

```
/Input - f is the integrand input as a string 'f' % % - n is the maximum number of lows in the table % - tol is the tolerance %Output - R is the Romberg table % % - quad is the quadrature value - err is the error estimate
```

```
- A is the smallest step size used h=b-a; R=zeros (4,4) ; R(1,1)=h* (feval (f, a) + feval (f, b)) / 2; while((ert>to1)&(J<n)) | (J<4) J=J+1; 2=h/2; 5=0; for p=1:M x=ath* (2*p-1); s=stfeval (f,x); end R(J+1,1) =R (J,1) /2+h*s; M=2*M; for K=1:J end R (J+1, K+1) =R (J+1, K) + (R(J+1, K)-R(J,K)) / (4"K-1) ; err=abs(R(J,J)-R(J+1, K+1)) ; end quad=R (J+1, J+1) ;
```

## Exercises for Recursive Rules and Romberg Integration

1. Farich with free ving definite integrals, construct (by hand) a ombeg abl
2. (a) fi+22dx =0.6717518616.
- (0) Jon Jadx = 1.6
4. (d) * + tdx = 4.4713993943...
5. (e) 1/(2л) sim )dx =1.114074912..

2. Assume that the sequential trapezoidal rule convergesto L (i.e., lim/→∞ T (J) = L).
- a) Show that the sequential Simpson rule converges to L (i.c., lim/→∞ S(J) = Li
- b) Show that the sequential Boole rule converges to L (i.e., lim →∞ B(J) = L
3. (a) Verify that Boole's rule (M = 1, h = 1) is exact for polynomials of degree ≤ 5 of the formf(x)=cs*+04x4+...+c1x+coover [0, 4].
5. (b) Use the integrand f(x) = cox" and verify that the error term for Boole's rule (M = 1, h = I) over the interval [0, 4] is

<!-- formula-not-decoded -->

4. Derive Boole's rule (M = 1, h = 1) by using the method of undetermined cucitcients: Find the constants wo, w1, w2, w3, and wa so that

<!-- formula-not-decoded -->

is exact for the five functions g(1) = 1, 1, 17, 1°, and i*. Hint. You will getthe ear

<!-- formula-not-decoded -->

5. Establish the relation B(J) = (16S(J) - S(J - 1))/16 for the case J = 2 Use the following information:

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

6. Simpson's § rule. Consider the trapezoidal rules over the closed interval [xu. sl T(f.3h) = (3h/2)(fo + f3) with step size 3h, and T(f.h) = (h/2)(fo+ 2f1+ 2 fr + fi) with step size h. Show that the linear combination (9T (f, h) - T (f, 3h))/e produces Simpson's-3 rule.
7. Use equations (25) and (26) to establish equation (27).
8. Use equations (28) and (29) to establish equation (30).
9. Determine the smallest integer for which
5. (b) 5611x10dx = 2048 = R(K, K).
6. (a) So 8x dx = 256 = R(K, K).
10. Romberg integration was used to approximate the integrals (i) Jo Vi dx and (ii) So 22 di, and the results are given in the following table:
8. (a) Use the change of variable * = 12 and dx = 2idt and show that the two integrals have the same numerical value.
9. (b) Discuss why convergence of the Romberg sequence is slower for integral (i) and faster for integral (il).
10. 1.1. Romberg integration based on the midpoint rule. The composite midpoint rule is competitive with the composite trapezoidal rule with respect to efficiency and the speed of convergence. Use the following facts about the midpoint rule: Ja f(x)dx = M(f, 1) + EM (J, 4). The rule M (f, h) and the error term Em (f, h) are given by

| Approximations for (i)                                                                            | Approximations for (ii)                                                                            |
|---------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| R(0, 0) = 0.5000000 R(1, 1) = 0.6380712 R(2.2) = 0.6577566 R(3,3) = 0.6636076 R(4, 4) = 0.6655929 | R (0,0) =1.0000000 R(L, 1) = 0.6666667 R(2,2) = 0.6666667 R(3, 3) = 0.6666667 /R (4,4) = 0.6666667 |

and

<!-- formula-not-decoded -->

- (a) Start with

<!-- formula-not-decoded -->

Develop the sequential midpoint rule for computing

b-a where he = 2.

- (b) Show how the sequential midpoint rule can be used in place of the sequential trapezoidal rule in Romberg integration.

## Algorithms and Programs

1. Use Program 7.4 to approximate the definite integrals in Exercise 1 with an accuracy of I1 decimal places.
2. .. Use Program 7.4 to approximate the following (wo definite integrals with an accurac) of 10 decimal places. The exact value of each definite integral is n. Explain an apparent differences in the rates of convergence of the two Romberg sequences.

<!-- formula-not-decoded -->

3. The normal probability density function is f(1) = (1/2)e? /2, and the cumu ative distribution is a function defined by the integral (x) = $ + → So e-112,.t. Compute values for Ф (0.5), Ф(1.0), Ф(1.5), Ф(2.0), Ф (2.5), Ф(3.0), Ф(3.5), and $ (4.0) that have eight digits of accuracy.
1. Modify Program 7.3 so that it will stop when consecutive values T (K - 1) and T(A) or the sequential trapezoidal rule differ by less than 5 × 10-6
5. Modify Program 7.3 so that it will also compute values for the sequential Simpson and Boole rules.
6. Modify Program 7.4 so that it uses the sequential midpoint rule to perform Romberg integration (use the results of Exercise 11). Use your program to approximate tl.e following integrals with an accuracy of 10 decimal places.

<!-- formula-not-decoded -->

- In Program 7.4 the approximations to a given definite integral are stored on the mar: liagonal of a lower-triangular matrix. Modify Program 7.4 so that the rows of th Comberg integration tableau are sequentially computed and stored in an × 1 matrix ence it saves space. Test your program on the integrals in Exercise

## 7.4 Adaptive Quadrature

The composite quadrature rules necessitate the use of equally spaced points. Typically, a small step size h was used uniformly across the entire interval of integration to ensure the overall accuracy. This does not take into account that some portions of the curve may have large functional variations that require more attention than other portions of he curve. It is useful to introduce a method that adjusts the step size to be smaller over portions of the curve where a larger functional variation occurs. This technique is

Simpson's rule uses two subintervals over [ax, bz]:

<!-- formula-not-decoded -->

where ck = (ak +bx) is the center of [ax, bk] and h = (bk - ax)/2. Furthermore. if fe c*[ak, bk), then there exists a value di E lax, ba} so that

<!-- formula-not-decoded -->

## Refinement

A composite Simpson rule using four subintervals of lak, bk) can be performed by bisecting this interval into two equal subintervals [axe, bk1] and [ak2, bkz] and applying formula (1) recursively over each piece. Only iwo additional evaluations of f(x) are needed, and the result is

<!-- formula-not-decoded -->

where ak1 = ak, bk1 = ax = ck. bx2 = bk, cky is the midpoint of [ax1, bkil, and ck2 is the midpoint of [ak2, bx2]. In formula (3) the step size is h/2, which accounts for the factors h/6 on the right side of the equation. Furthermore, if f e C*ia, b], there exists a value d2 € [ax, bx] so that

<!-- formula-not-decoded -->

Assume that f(4) (d1) = f(4) (dz); then the right sides of equations (2) and (4) are used to obtain the relation

<!-- formula-not-decoded -->

which can be written as

<!-- formula-not-decoded -->

Then (6) is substituted in (4) to obtain the error estimate:

<!-- formula-not-decoded -->

Because of the assumption f(4) (di) &amp; f(4) (dz), the fraction is is replaced with t on the right side of (7) when implementing the method. This justifies the following test.

## Accuracy Test

Assume that the tolerance ex &gt; 0 is specified for the interval [ax, bx]. If

<!-- formula-not-decoded -->

we infer that

<!-- formula-not-decoded -->

Thus the composite Simpson rule (3) is used to approximate the integral

<!-- formula-not-decoded -->

and the error bound for this approximation over [ax, bx] is ek.

Adaptive quadrature is implemented by applying Simpson's rules (1) and (3). Start with ([ao, bo], eo), where fo is the tolerance for numerical quadrature over [ao, bo]. The interval is refined into subintervals labeled [a01, boi] and [a02, boz]. If the accuracy test (8) is passed, quadrature formula (3) is applied to [ao, bol and we are done. If the test in (8) fails, the two subintervals are relabeled [a1, bi] and [a2, b2l, over which we use the tolerances ey = Leo and e2 = feo, respectively. Thus we have two intervals with their associated tolerances to consider for further refinement and testing: {lal. bil. ei) and (la2, b2], 62), where 61 + 62 = 6o. If adaptive quadrature must be continued, the smaller intervals must be refined and tested, each with its own associated

In the second step we first consider {[ai, bi], er) and refine the interval [a1, by] into [an. bun] and [a12, b12]. If they pass the accuracy test (8) with the tolerance € 1, quadrature formula (3) is applied to [a1, bi] and accuracy has been achieved over this interval. If they fail the test in (8) with the tolerance el, each subinterval a, br] and [a12, b12] must be refined and tested in the third step with the reduced tolerance 5€1. Moreover, the second step involves looking at ([a2, b2], 62) and refining [a2, ba] into [a21, bail and [a22, b22]. If they pass the accuracy test (8) with tolerance 62, quadrature formula (3) is applied to [a2, bz] and accuracy is achieved over this interval. If they fail the test in (8) with the tolerance €2, each subinterval [a21, b2ı] and [az2, b22] must be refined and tested in the third step with the reduced tolerance 462. Therefore, the second step produces either three or four intervals, which we relabel consecutively. The three intervals would be relabeled to produce ||[a1, bi], e1), ([a2, bz], f2), {[a3, b3], e3l), where E1 + E2 + €3 = €D. In the case of four intervals, we would obtain (([a1, bi], ei),

If adaptive quadrature must be continued, the smaller intervals must be tested, each with its own associated tolerance. The error term in (4) shows that each time a refinement is made over a smaller subinterval there is a reduction of error by about

Table 7.8 Adaptive Quadrature Computations for f(x) = 13(x - x")e-3x/2

|        | bike   | s(axl.bk1)+S(akz.bkz)       |   Error bound on the left side of (8) |   Tolerance EL for [ax. by] |
|--------|--------|-----------------------------|---------------------------------------|-----------------------------|
|        | 0.0625 | 0.02287184840 0.05948686456 |                           1.522e-08   |                  1.5625e-07 |
| 0.0625 | 0.125  |                             |                           1.316e-08   |                  1.5625e-07 |
| 0.125  | 0.1875 | 0.08434213630               |                           1.137e-08   |                  1.5625e-07 |
| 0.1875 | 0.25   | 0.09969871532               |                           9.81e-09    |                  1.5625e-07 |
| 0.25   | 0.375  | 0.21672136781               |                           2.5055e-07  |                  3.125e-07  |
| 0.375  | 0.5    | 0.20646391592               |                           1.8402e-07  |                  3.125e-07  |
| 0.5    | 0.625  | 0.17150617231               |                           1.3381e-07  |                  3.125e-07  |
| 0.625  | 0.75   | 0.12433363793               |                           9.611e-08   |                  3.125e-07  |
| 0.75   | 0.875  | 0.07324515141               |                           6.799e-08   |                  3.125e-07  |
| 0.875  | 1.0    | 0.02352883215               |                           4.718e-08   |                  3.125e-07  |
| 1.0    | 1.125  | -0.02166038952              |                           3.192e-08   |                  3.125e-07  |
| 1.125  | 1.25   | -0.06065079384              |                           2.084e-08   |                  3.125e-07  |
| 1.25   |        | -0.21080823822              |                           3.1714e-07  |                  6.25e-07   |
| 1.5    |        | -0.60550965007              |                           3.195e-08   |                  1.25e-06   |
| 2.0    | 2.25   | -0.31985720175              |                           8.106e-08   |                  6.25e-07   |
| 2,25   | 2.5    | -0.30061749228              |                           8.301e-08   |                  6.25e-07   |
| 2.5    | 2.75   | -0.27009962412              |                           7.071e-08   |                  6.25e-07   |
| 2.75   | 3.0    | -0.23474721177              |                           5.447e-08   |                  6.25e-07   |
| 3.0    | 3.5    | -0.36389799695              |                           1.03699e-06 |                  1.25e-06   |
| 3.5    | 4.0    | -0.24313827772              |                           4.1708e-07  |                  1.25e-06   |
| Totals | Totals | -1.54878823413              |                           2.96809e-06 |                  1e-05      |

a factor of 16. Thus the process will terminate after a finite number of steps. The each subinterval. The details are shown in Program 7.6.

Example 7.16. Use adaptive quadrature to numerically approximate the value of the definite integral Jô 13(x - x3)e-3x/2 dix with the starting tolerance eo = 0.00001.

is obtained by summing the Simpson rule approximations to get

<!-- formula-not-decoded -->

Figure 7.9 The subintervals of [O, 4] used in adaptive quadrature.

<!-- image -->

The true value of the integral is

<!-- formula-not-decoded -->

Therefore, the error for adaptive quadrature is

<!-- formula-not-decoded -->

which is smaller than the specified tolerance eo = 0.00001. The adaptive method involves 20 subintervals of [0, 4], and 81 function evaluations were used. Figure 7.9 shows the grach of y = f(x) and these 20 subintervals. The intervals are smaller where a larger functional variation occurs near the origin.

In the refinement and testing process in the adaptive method, the first four intervals were bisected into eight subintervals of width 0.03125. If this uniform spacing is continued throughout the interval [0, 4], M = 128 subintervals are required for the composite Simpson rule, which yields the approximation -1.54878844029, which is in error by the amount 0.00000006776. Although the composite Simpson method contains half the error of the adaptive quadrature method, 176 more function evaluations are required. This gain of accuracy is negligible; hence there is a considerable saving of computing effort with the adaptive method.

Program 7.5, srule, is a modification of Simpson's rule from Section 7.1. The output is a vector Z that contains the results of Simpson's rule on the interval [a0, bul. Program 7.6 calls srule as a subroutine to carry out Simpson's rule on each of the subintervals generated by the adaptive quadrature process.

## Program 7.5 (Simpson's Rule). To approximate the integral

by using Simpson's rule, where 0 = (a0 + 60)/2.

```
function Z=srule (I, a0, b0, to10) %Input - f is the integrand input as a string 'f' % al and bO are upper and lower limits of integration - tolo is the tolerance % Dutput - Z is a 1x6 vector [ao bo s $2 ert tol1] h=(b0-a0)/2; C=zeros (1,3) ; (=feval (f, [ao (a0+b0) /2 bo]) ; S=h* (C(1) +4*C(2) +C(3))/3; S2=S; tol1=to10; err=to10; 7= [a0 60 $ S2 er= tol1];
```

Program 7.6 produces a matrix SRmat, quad (adaptive quadrature approximation to definite integral) and err (the error bound for the approximation). The rows of SRmat consist of the end points, the Simpson's rule approximation, and the error bound on each subinterval generated by the adaptive quadrature process.

## Program 7.6 (Adaptive Quadrature Using Simpson's Rule). To approximate the integral

<!-- formula-not-decoded -->

The composite Simpson rule is applied to the 4M subintervals [xak-4, xak], where ..,4.

function [SRmat, quad, err]=adapt (f, a, b, tol)

%Input

- I is the integrand input as a string 'f'

%

- a and b are upper and lower limits of integration

- tol is the tolerance

*output - sonat is toleran of values

- quad is the quadrature value

%

- err is the error estimate

```
%Initialize values SRmat = zeros (30,6) ; iterating=0; done=1; SRvec=zeros (1,6) ; SAvec=srule(f, a, b, tol) ; SRmat (1, 1: 6) =SRvec; m=1; state=iterating; while(state==iterating) n=m; foI j=n: -1:1 P=j: SROvec=SRmat (p, :) ; err=SROvec (5) ; tol=SROvec (6) ; if (tol<=err) %Bisect interval, apply Simpson's rule %recursively, and determine error state=done; SR1 vec=SROvec; SR2veC=SROvec; a=SROvec (1) ; b=SROvec (2) ; c=(a+b) /2; eIT=SROvec (5) ; tol=SROvec (6) ; to12=to1/2; SR1vec=srule(f, a, c, to12) ; SR2vec=srule(f,c,b, to12) ; err=abs (SROvec (3) -SR1vec (3) -SR2vec (3)) /1 %Accuracy test if (err<tol) SRmat (p, :) =SROvec; SRmat (p, 4) = SR1vec (3) +SR2vec (3) ; SRmat (p, 5) =erT; else SRmat (p+1: m+1,:) =SRmat (p:m, :) ; m=m+1; SRmat (p, :) = SRIvec; Smat (p+1, :)=SR2vec; state=iterating; end
```

```
end end end quad-sum (SRnat (:,4)) ; err=gum (abs (SRmat (: ,5))) ; Smat=SRmat (1:m, 1:6) ;
```

## Algorithms and Programs

1. Use Program 7.6 to approximate the value of the definite integral. Use the starting tolerance co = 0.00001.

<!-- formula-not-decoded -->

2. Fre 179. Him. The first column or Sat ones ice and pian es or ,

## 7.5 Gauss-Legendre Integration (Optional)

We wish to find the area under the curve

<!-- formula-not-decoded -->

(1, f(1)). But if the graph of y = f(x) is concave down, the error in approximation s the entire region that lies between the curve and the line segment joining the point 'see Figure 7.10(a)).

the two points (x1, f(x1)) and (x2, f(xz)) crosses the curve, and the area under the hine

Figure 7.10 (a) Trapezoidal approximation using the abscissas - 1 and I. (b) Trapezoidal approximation using the abscissas x1 and x2.

<!-- image -->

more closely approximates the area under the curve (see Figure 7.10(b)). The equation of the line is

<!-- formula-not-decoded -->

and the area of the trapezoid under the line is

<!-- formula-not-decoded -->

Notice that the trapezoidal rule is a special case of (2). When we choose ×1 = - 1, x2 = 1, and h = 2, then

We shall use the method of undetermined coefficients to find the abscis...- x1. X2 and weights wi, wz so that the formula

<!-- formula-not-decoded -->

; exact for cubic polynomials (i.e., f(x) = a3x3 + ax? | a x + an). Since for efficients wi, w2, x1, and xz need to be determined in equation (3), we can sele four conditions to be satisfied. Using the fact that integration is additive, it will suffice to require that (3) be exact for the four functions f(x) = 1, x, x?, r3. The four integral conditions are

<!-- formula-not-decoded -->

Now solve the system of nonlinear equations

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

We can divide (8) by (6) and the result is

<!-- formula-not-decoded -->

Use (9) and divide (6) by xy on the left and - x2 on the right to get

<!-- formula-not-decoded -->

Substituting (10) into (5) results in w1 + wz = 2. Hence

<!-- formula-not-decoded -->

Now using (11) and (9) in (7), we write

<!-- formula-not-decoded -->

Finally, from (12) and (9) we see that the nodes are

<!-- formula-not-decoded -->

We have found the nodes and weights that make up the two-point Gauss-Legendre fouri derivative. A discussion of for eror em can be thund in Reference alive the

Theorem 7.8 (Gauss-Legendre Two-Point Rule). If | is continuous on [-1, 1]. then

<!-- formula-not-decoded -->

The Gauss-Legendre rule Gz(J) has degree of precision n = 3. If f e C*T-1, 1). then

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

Example 7.17. Use the two-point Gauss-Legendre rule to approximate

<!-- formula-not-decoded -->

and compare the result with the trapezoidal rule T(f, h) with h = 2 and Simpson's rule S(f.h) with h = 1.

Let G2(.f) denote the two-point Gauss-Legendre rule; then

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Gz(f) is about 61% of the size of the error for S(f, 1).

The general N-point Gauss-Legendre rule is exact for polynomial functions of degree ≤ 2N - 1, and the numerical integration formula is

<!-- formula-not-decoded -->

Table 7.9 Gauss-Legendre Abscissas and Weights

| N                                                                   | Abscissas, IN.k Weights, WN.k                       | Truncation error, EN(f)        |
|---------------------------------------------------------------------|-----------------------------------------------------|--------------------------------|
| -0.5773502692 0.5773502692                                          | 1.000000000 1.0000000000                            | [(4Y (c) 135                   |
| +0.7745966692 0.0000000000                                          | 0.5555555556 0.8888888888                           | 167(c) 15,750                  |
| 4 +0.8611363116 I0.3399810436                                       | 0.3478548451 0.6521451549                           | 11) (c) 3.472,875              |
| +0.9061798459 I0.5384693101 0.0000000000                            | 0.2369268851 0.4786286705 0.5688888888              | 11101(6) 1,237,732,650         |
| +0.9324695142 #0.6612093865 #0.2386191861                           | 0.1713244924 0.3607615730 0.4679139346              | 11D()213(614 (121)313!         |
| 109491079123 +0.7415311856 ‡0.4058451514 0.0000000000 Đ0.9602898565 | 0.1294849662 0.2797053915 0.3818300505 0.4179591837 | (141)315!                      |
| 8 #0.7966664774 ‡0.5255324099 I0.1834346425                         | 0.1012285363 0.2223810345 0.3137066459 0.3626837834 | 2116(6)2" (c)2"(814 (161) 317: |

dete he vishes in acy 7 9in genes gend easy repioneerion. This fact makes the ethod less attractive for humans to use when hand calculations are required. But on e values are stored in a computer it is easy to call them up when needed. The nod The nodes are 0 in a 0, am 06) 7, and For tortion in Naus are stre rule.

Theorem 7.9 (Gauss-Legendre Three-point Rule). If f is continuous on I-1, !;. then

<!-- formula-not-decoded -->

The Gauss-Legendre rule G3(f) has degree of precision n = 5. If f E CO-1, 11. then

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

Example 7.18. Show that the three-point Gauss-Legendre rule is exact for

<!-- formula-not-decoded -->

Since the integrand is f(x) = 5xt and f(6)(x) = O, we can use (19) to see that E(f) = 0. But it is instructive to use (17) and do the calculations in this case.

<!-- formula-not-decoded -->

The next result shows how to change the variable of integration so that the GaussLegendre rules can be used on the interval [a, b].

Theorem 7.10 (The Gauss-Legendre Translation). Suppose that the abscissas

<!-- formula-not-decoded -->

Then the relationship

<!-- formula-not-decoded -->

is used to obtain the quadrature formula

<!-- formula-not-decoded -->

Example 7.19. Use the three-point Gauss-Legendre rule to approximate

<!-- formula-not-decoded -->

and compare the result with Boole's rule B(2) with h = 1. Here a = 1 and b = 5, so the rule in (22) yields

<!-- formula-not-decoded -->

In Example 7.13 we saw that Boole's rule gave B(2) = 1.617778. The errors are 0.006744 and -0.008340, respectively, so that the Gauss-Legendre rule is slightly better in this case. Notice that the Gauss-Legendre rule requires three function evaluations an foole's rule requires five. In this example the size of the two errors is about the same

Gauss-Legendre integration formulas are extremely accurate, and they should be considered seriously when many integrals of a similar nature are to be evaluated. In this case, proceed as follows. Pick a few representative integrals, including some with the worst behavior that is likely to occur. Determine the number of sample points N that is needed to obtain the required accuracy. Then fix the value N, and use the Gauss-Legendre rule with N sample points for all the integrals.

For a given value of N. Program 7.7 requires that the abscissas and weights from Table 7.9 be saved in 1 x N matrices A and W, respectively. This can be done in given value of N, the matrices A and W would be submatrices of G. For example, if N = 3, then A-G(3: 5, 1) ' and W=G (3:5, 2);

Program 7.7 (Gauss-Legendre Quadrature). To approximate the integral

<!-- formula-not-decoded -->

by sampling f(x) at the N unequally spaced points (iN..)K-|. The changes of vari-

<!-- formula-not-decoded -->

are used. The abscissas (*N, It=, and the corresponding weights (wN.*) = must be obtained from a table of known values.

function quad-gauss (f, a, b,A,W)

```
%Input - I is the integrand input as a string 'f' % - a and b are upper and lover limits of integration - A is the 1 x N vector of abscissas from Table 7.9 - W is the 1 x N vector of weights from Table 7.9 %Output - quad is the quadrature value N=length (A) ; T=zeros (1,N) ; T=((atb) /2) + ((b-a) /2)*A; quad= ( (b-a) /2) *sum (W. *feval (f, I)) ;
```

## Exercises for Gauss-Legendre Integration (Optional)

In Exercises 1 through 4, show that the two integrals are equivalent and calculate G2 (f).

<!-- formula-not-decoded -->

6. Use Ev (f) in Table 7.9 and the change of variable given in Theorem 7.10 to find the smallest integer N so that Ev (f) = 0 for
2. (a) 508x'dx = 256 = GN (f).
3. (b) S3 11x1° dx = 2048 = GN (F).
7. Find the roots of the following Legendre polynomials and compare them with the abscissa in Table 7.9.
5. (a) P2(x) = (3x2 - 1)/2
6. (b) P3(x) = (5x3-3x)/2
7. (c) Pa(x) = (35x4\_30x2+3/8
8. The truncation error term for the two-point Gauss-Legendre rule on the closed interval [-1, 1] is f'"'(c1)/135. The truncation error for Simpson's rule on [a, b] is -hS j14) (c2)/90. Compare the truncation error terms when [a, b] = (-1, 1]. Which method do you think is best? Why?
9. The three-point Gauss-Legendre rule is

Show that the formula is exact for f(x) = 1, x, x?, x3, x4, x°. Hint. If f is an odd function (i.e., f(-x) = f(x)), the integral of f over [- 1, 1] is zero.

10. The truncation error term for the three-point Gauss-Legendre rule on the interval [-1, I] is f(6) (c1)/15, 750. The truncation error term for Boole's rule on [a, bj is - 8h7 f(6) (c2)/945. Compare the error terms when [a, b] = [-1, 1]. Which method is better? Why?
11. Derive the three-point Gauss-Legendre rule using the following steps. Use the fact that the abscissas are the roots of the Legendre polynomial of degree 3.

<!-- formula-not-decoded -->

Find the weights w1, w2, w3 so that the relation

is exact for the functions f(x) = 1, x, and x?. Hint. First obtain, and then solve the linear system of equations

<!-- formula-not-decoded -->

12. In practice, if many integrals of a similar type are evaluated, a preliminary analysis is nade to determine the number of function evaluations required to obrain the desirec Iccuracy. Suppose that 17 function evaluations are to be made. Compare the Romberg answer R(4, 4) with the Gauss- Legendre answer G17 (f).

## Algorithms and Programs

1. For each of the integrals in Exercises 1 through 5, use Program 7.7 to find Go(f). G-(f), and Ga(f).
2. (a) Modify Program 7.7 so that it will compute G1 (f), G2(f),..., G8(f) and stof when the relative error in the approximations GN--1 (f) and GN (f) is less thar the preassigned value to1, that is

<!-- formula-not-decoded -->

Hint. As discussed at the end of the section, save Table 7.9 in an M-file G as a 35 × 2 matrix G.

- (b) Use your program from part (a) to approximate the integrals in Exercises 1 through 5 with an accuracy of five decimal places.

## 398 CHAP. 7 NUMERICAL INTEGRATION

3. (a) Use the six-point Gauss-Legendre rule to approximate the solution of the inte gral equation

Substitute your approximate solution into the right-hand side of the integral equation and simplify.

- (b) Repeat part (a) using an eight-point Gauss-Legendre rule.

## 8

## Numerical Optimization

The two-dimensional wave equation is used in mechanical engineering to model vibrations in rectangular plates. If the plates have all four edges clamped, the sinusoidal vibrations are described with a double Fourier series. Suppose that at a certain instant

Figure 8.1 (a) The displacement z = f(x, y) of a vibrating plate. (b) The contour plot f(x,y) = C for a vibrating plate.

<!-- image -->

of time the height z = f(x, y) over the point (x, y) is given by the function

<!-- formula-not-decoded -->

Where are the points of maximum deflection located? Looking at the three-dimer sional graph and the companion contour plot in Figure 8.1(a) and (b), respectively, u see that there are two local minima and two local maxima over the square 0 ≤ × ≤ 1 0 ≤ y ≤ M. Numerical methods can be used to determine their approximate location

<!-- formula-not-decoded -->

are the local minima, and

<!-- formula-not-decoded -->

are the local maxima.

In this chapter we give a brief introduction to some of the basic methods for locat ing extrema of functions of one or several variables.

## Minimization of a Function

Definition 8.1 (Local Extremum). The function f is said to have a local minimum value at x = p, if there exists an open interval / containing p so that f (p) ≤ f(x) for all x e 1. Similarly, f is said to have a local maximum value at x = p if f(x) ≤ f(p) for all × e I. If f has either a local minimum or maximum value at x = p, it is said to have a local extremum at x = p.

Definition 8.2 (Increasing and Decreasing). Assume that f(x) is defined on the interval I.

- (i) If xy &lt; xz implies that f(xy) &lt; f(x2) for all xy, x2 € l, then f is said to be increasing on I.
- (ii) If xy &lt; xz implies that f(xy) » f(x2) for all x1, xz e 1, then f is said to be decreasing on I. A.

Theorem 8.1. Suppose that f(x) is continuous on / = [a. b] and is differentiable on (a.b).

```
(i) If f'(x) > 0 for all * € (a, b), then f(x) is increasing on 1. (ii) If f'(x) < 0 for all x € (a, b), then f(x) is decreasing on 1.
```

Theorem 8.2. Assume that f(x) is defined on | = (a, 6} and has a local extremum at an interior point p e (a, b). If f(x) is differentiable at x = p, then f'(p) = 0.

Theorem 8.3 (First Derivative Test). Assume that f(x) is continuous on | = [a, b]. Furthermore, suppose that f'(x) is defined for all x € (a, b), except possibly at x = p.

- (i) If f'(x) &lt; O on (a, p) and f'(x) &gt; 0 on (p, b), then f (p) is a local minimum.
- (ii) If f'(x) &gt; 0 on (a, p) and f'(x) &lt; 0 on (p. b), then f(p) is a local maximum.

Theorem 8.4 (Second Derivative Test). Assume that f is continuous on [a, b] and f' and f" are defined on (a, b). Also, suppose that p € (a, b) is a critical point where f'(p) = 0.

- (i) If f"(p) &gt; 0, then f (p) is a local minimum of f.
- (ii) If f" (p) &lt; O, then f (p) is a local maximum of f.
- (il) If f" (p) = 0, then this test is inconclusive.

Example 8.1. Use the second derivative test to classify the local extrema of f(x) = ×3 + x? - * + 1 on the interval [-2, 2].

Case (i): At x = 1/3 we find that f'(1/3) = 0 and f"(1/3) = 4 &gt; 0, so that f(x) has a local minimum at x = 1/3.

The first derivative is f(x) = 3x'+ 2x - 1 = (3x- 1)(x +1), and the second derivative is f" (x) = 6x + 2. There are two points where f'(x) = 0 (i.e., x = 1/3, - 1).

<!-- formula-not-decoded -->

## Search Method

Another method for finding the minimum of f(x) is to evaluate the function many times and search for a local minimum. To reduce the number of function evaluations, it is important to have a good strategy for determining where f(x) is evaluated. One of the most efficient methods is called the golden ratio search, which is named for the ratio's involvement in selecting the points.

## The Golden Ratio

Let the initial interval be [0, 1]. If 0.5 &lt; r &lt; 1, then 0 &lt; 1 - r &lt; 0.5 and the interval is divided into three subintervals [0, 1 - r], [l - r, r), and (r, 1]. A decision process is used to either squeeze from the right and get the new interval [O, r] or squeeze from the left and get [1 - r, 1]. Then this new subinterval is divided into three subintervals

We want to choose r so that one of the old points will be in the correct position with respect to the new interval as shown in Figure 8.2. This implies that the ratio (1 rr) : r be the same as r: 1. Hence r satisfies the equation 1 - y = r2, which can be expressed as a quadratic equation r? + r - 1 = 0. The solution r satisfying 0.5 &lt; r &lt; 1 is found to ber = (V5-1) 12.

To use the golden search for finding the minimum of f(x), a special condition must be met to ensure that there is a proper minimum in the interval.

Figure 8.2 The intervals involved in the golden ratio search.

<!-- image -->

Figure 8.3 The decision process for the golden ratio search.

<!-- image -->

Definition 8.3 (Unimodal Function). The function f(x) is unimodal on 1 = [a b], if there exists a unique number p e / such that

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

If f(x) is known to be unimodal on [a, b], it is possible to replace the interval with a subinterval on which f(x) takes on its minimum value. The golden search requires that two interior points c = a + (1 - r)(b - a) and d = a + r (b - a) be used, where r is the golden ration mentioned above. This results in a &lt; c &lt; d &lt; b. The condition that f(x) is unimodal guarantees that the function values f(c) and f(d) are less than max|f (a), f(b)). We have two cases to consider (see Figure 8.3).

If f(c) ≤ f(d), the minimum must occur in the subinterval [a, d and we replace 6 wirh d and continue the search in the new subinterval. If f(d) &lt; f(c), the minimum must occur in [c, b] and we replace a with c and continue the search. The next example compares the root-finding method with the golden search method.

Table 8.1 Secant Method for Solving f'(x) = 2x - cos(x) = 0

| Pk                                                          | 2p'k- cOS (px)                                                         |
|-------------------------------------------------------------|------------------------------------------------------------------------|
| 0.0000000 1.0000000 0.4065540 0.4465123 0.4502137 0.4501836 | - 1.00000000 1.45969769 -0.10538092 -0.00893398 0.00007329 -0.00000005 |

Tablle 8.2 Golden Search for the Minimum of f(x) = x? - sin(x)

|                     |                                                                                                     |                                                                                                    |                                                                                                       |                                                                                            | f(ck)                                                                                                                   | f (dx)                                                                                                       |
|---------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| -AM 4 ••. 21 22 2:3 | 0.0000000 0.0000000 0.2360680 0.3819660 0.3819660 0.3819660 0.4164079 0.4501574 0.4501730 0.4501827 | 0.3819660 0.2360680 0.3819660 0.4721360 0.4376941 0.4164079 0.4376941 0.4501730 0.4501827 04501886 | 0.6180340 0.3819660 0.4721360 0.5278640 0.4721360 0.4376941 0.4508497 : 0.4501827 0.4501886 0.4501923 | 0.61803400 0.6130340 0.6180340 0.5278640 0 4721360 0.4721360 0.4501983 0.4501983 0.4501983 | -0.22684748 -0.17815339 -0.22684748 -0.23187724 -0.23227594 -0.23108238 -0.23227594 -0.23246558 -0.23246558 -0.23246558 | -0.19746793 -0.22.684748 -0.23187724 -0.22504882 _0.23187724 -0.23227594 -0.23246503 -0.23246558 -0.23246558 |

Example 8.2. Find the minimum of the unimodal function f(x) = x' - sin(x) on (0, 1]. Solution by solving f'(x) = 0. A root-finding method can be used to determine where the derivative f'(x) = 2x - cos(x) is zero. Since f'(0) = -1 and f'(1) = 1.4596977, a rootof f'(x) lies in the interval (0, 1]. Starting with po = 0 and pr = 1, Table 8.1 shows

The conclusion from applying the secant method is that f'(0.4501836) = O. The second derivative is f (x) = 2 + sin(x) and we compute f"(0.4501836) = 2.435131 &gt; 0. Hence the minimum value is f(0.4501836) = -0.2324656.

Al the twenty-third iteration the interval has been narrowed down to [a23, b23] = [0.4501827, 0.4501983]. This interval has width 0.0000156. However, the computed function values at the end points agree to eight decimal places (i.e., f(023) = -0.23246558 = f (b23)); hence the algorithm is terminated. A problem in using search methods is that the function may be flat near the minimum, and this limits the accuracy that can be obtained.

Solution using the golden search. At each step, the function values f(c) and f(d) are compared and a decision is made as to whether to continue the search in [a, d| or ic, b]. Some of the computations are shown in Table 8.2.

The secant method was able to find the more accurate answer ps = 0.4501836. Although the golden search is slower in this example, it has the desirable feature that it can be applied in cases where f(x) is not differentiable.

## Finding Extreme Values of f(x, y)

Definition 8.I is easily extended to functions of several variables. Suppose that f(x. 1) is defined in the region

<!-- formula-not-decoded -->

The function f(x. y) has a local minimum at (p, q) provided that

<!-- formula-not-decoded -->

The function f(x, y) has a local maximum at (p, 4) provided that

<!-- formula-not-decoded -->

The second derivative test for an extreme value is an extension of Theorem 8.4.

Theorem 8.5 (Second Derivative Test). Assume that f(x, y) and its first- and second-order partial derivatives are continuous on a region R. Suppose that (p. q) € R is a critical point where both f: (p, q) = 0 and f(p, q) = 0. The higher-order partial derivatives are used to determine the nature of the critical point. 0=0. She his hero pe parin

- (i) If fxr(p. 9) fry(p. 9) - FRy(p, 9) = 0 and fxx (P. 9) &gt; 0, then f(p. q) is it local minimum of f.
- (1) If Sxx(P, 9) fry (P, 9) - fly (P, 4) = 0 and Sxx (p. 9) &lt; O, then f(p, 9) is it local maximum of f.
- (ili) If Sxx (p, 9) Jyx(p.q) - Sky(P, q) &lt; O, then f(x, y) does not not have a local extremum at (p, q).
- (iv) If fxx (p, 9)fyy(p, 4) - Sky (p, 9) = 0, this test is inconclusive.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Setting these partial derivatives equal to zero yields the linear system

<!-- formula-not-decoded -->

The solution to (7) is (x, y) = (3, The The second-order partial derivatives of f(x, y) are

<!-- formula-not-decoded -->

It is easy to see that we have case (i) of Theorem 8.5, that is

<!-- formula-not-decoded -->

Hence f(x, y) has a local minimum f(3, 2) = - 7 at the point (3, 2).

## The Nelder-Mead Method

A simplex method for finding a local minimum of a function of several variables has been devised by Nelder and Mead. For two variables, a simplex is a triangle, and the method is a pattern search that compares function values at the three vertices of a triangle. The worst vertex, where f(x, y) is largest, is rejected and replaced with a new vertex. A new triangle is formed and the search is continued. The process generates a sequence of triangles (which might have different shapes), for which the function values at the vertices get smaller and smaller. The size of the triangles is reduced and the coordinates of the minimum point are found.

The algorithm is stated using the term simplex (a generalized triangle in N dimensions) and will find the minimum of a function of N variables. It is effective and computationally compact.

## The Initial Triangle BGW

Let f(x, y) be the function that is to be minimized. To start, we are given three vertices of a triangle: Vx = (xk. Jk), k = 1, 2, 3. The function f(x, y) is then evaluated at each of the three points 7k = f(x, Jk) fork = 1,2, 3. The subscripts are then reordered so that 21 ≤ 22 ≤ 23. We use the notation

<!-- formula-not-decoded -->

to help remember that B is the best vertex, G is good (next to best), and W is the worst vertex.

## Midpoint of the Good Side

'The construction process uses the midpoint of the line segment joining B and G. It is found by averaging the coordinates:

<!-- formula-not-decoded -->

Figure 8.5 The triangle ABGW and point R and extended point E.

<!-- image -->

## Reflection Using the Point R

The function decreases as we move along the side of the triangle from W to B, and it decreases as we move along the side from W to G. Hence it is feasible that f(x, 1) takes on smaller values at points that lie away from W on the opposite side of the line between B and G. We choose a test point R that is obtained by "reflecting" the triangle through the side BG. To determine R, we first find the midpoint M of the side BG. Then draw the line segment from W to M and call its length d. This last segment is extended a distance d through Mr to locate the point R (see Figure 8.4). The vector formula for Ris

<!-- formula-not-decoded -->

## Expansion Using the Point E

If the function value at R is smaller than the function value at W, then we have moved in the correct direction toward the minimum. Perhaps the minimum is just a bit farther than the point R. So we extend the line segment through M and R to the point E This forms an expanded triangle BGE. The point E is found by moving an additior: listance d along the line ioining M and R (see Figure 85). If the function value at i

<!-- image -->

is less than the function value at R, then we have found a better vertex than R. The vector formula for E is

<!-- formula-not-decoded -->

## Contraction Using the Point C

If the function values at R and W are the same, another point must be tested. Perhaps the function is smaller at M, but we cannot replace W with M because we must have inappropriate for the two-dimensional case, but it is important in higher dimensions.

## Shrink toward B

If the function value at C is not less than the value at W, the points G and W must be shrunk toward B (see Figure 8.7). The point G is replaced with Mr, and W is replaced withS, which is the midpoint of the line segment joining B with W.

Table 8.3 Logical Decisions for the Nelder-Mead Algorithm

<!-- image -->

## Logical Decisions for Each Step

A computationally efficient algorithm should perform function evaluations only i: needed. In each step, a new vertex is found, which replaces W. As soon as it i. found, further investigation is not needed, and the iteration step is completed. Th logical details for two-dimensional cases are explained in Table 8.3.

Example 8.4. Use the Nelder-Mead algorithm to find the minimum of f(x. y) = x'4x + v? - y - xy. Start with the three vertices

<!-- formula-not-decoded -->

The function f(x, y) takes on the values

<!-- formula-not-decoded -->

The function values must be compared to determine B, G, and W;

<!-- formula-not-decoded -->

The vertex W = (0.0) will be replaced. The points M and Rare

<!-- formula-not-decoded -->

The function value f(R) = J(1.2, 0.8) = -4.48 is less than f(G), so the situation is case (i). Since f (R) ≤ J (B), we have moved in the right direction, and the vertex E must be constructed:

<!-- formula-not-decoded -->

Nilder Mead met sequence of triangles (Th) converging to the point (3.2) for the

<!-- image -->

The function value f(E) = f(1.8, 1.2) = -5.88 is less than f(B), and the new triangle has vertices

<!-- formula-not-decoded -->

ample 8.3. The reason that the iteration quit before (3, 2) was obtained is that the fut on is flat near the minimum. The function values f(B), f(G), and f(W) were check

## Minimization Using Derivatives

Suppose that f(x) is unimodal over [a, b] and has a unique minimum at * = p. Also, assume that f'(x) is defined at all points in (a, b). Let the starting value po lie in 'a, b). If f'(po) &lt; O, the minimum point p lies to the right of po. If f' (po) &gt; 0, 1 ies to the left of po (see Figure 8.9)

Table 8.4 Function Values at Various Triangles for Example 8.4

|    | Best point           | Good point                        | Worst point                |
|----|----------------------|-----------------------------------|----------------------------|
|    | f (1.2, 0.0) = -3.36 | f (0.0, 0.8) = - 0.16             | S (0.0,0.0) = 0.00         |
| 2  | f (1.8, 1.2) = -5.88 | f (1.2, 0.0) = - 3.36             | f (0.0, 0.8) = - 0.16      |
| 3  | f (1.8, 1.2) = -5.88 | f (3.0, 0.4) = - 4.44             | f (1.2, 0.0) = - 3.36      |
|    | f (3.6, 1.6) = -6.24 | f (1.8, 1.2) = - 5.88             | f (3.0, 0.4) = - 4.44      |
|    | f (3.6, 1.6) = -6.24 | f (2.4, 2.4) = - 6.24             | f (1.8, 1.2) = - 5.88      |
|    | f (2.4, 1.6) = -6.72 | f (3.6, 1.6) = - 6.24             | f (2.4, 2.4) = - 6.24      |
| 7  | f (3.0, 1.8) = -6.96 | f (2.4, 1.6) = - 6.72             | f (2.4, 2.4) = - 6.24      |
| 8  | f (3.0, 1.8) = -6.96 | f (2.55, 2.05) = - 6.7725         | f (2.4, 1.6) = - 6.72      |
|    | f (3.0, 1.8) = -6.96 | f (3.15, 2.25) = - 6.9525         | S (2.55, 2.05) = - 6.772:  |
| 10 | f(3.0, 1.8) = -6.96  | f (2.8125, 2.0375) = - 6.95640625 | f (3.15, 2.25) = - 6.952.5 |

Figure 8,9 Using f'(x) to find the minimum value of the unimodal function f(x) on the interval [a. b].

<!-- image -->

## Bracketing the Minimum

Our first task is to obtain three test values.

<!-- formula-not-decoded -->

so that

<!-- formula-not-decoded -->

Suppose that f'(po) &lt; 0; chen po &lt; p and the step size h should be chosen position It is an easy task to find a value for h so that the three points in (12) satisfy (13). Start with h = 1 in formula (12) (provided that a + 1 &lt; b).

Case (i): If (13) is satisfied, we are done.

Case (ii): If f(po) &gt; f(pi) and f(pI) &gt; f(p2), then p2 &lt; p. We need to check points that lie farther to the right. Double the step size and repeat the process.

Case (iii): If f (po) ≤ f(pI), we have jumped over p and his too large. We need to check values closer to po. Reduce the step size by a factor of | and repeat the process.

When f'(Po) &gt; O, the step size h should be chosen negative and then cases similar to (i) 10 (ili) can be used.

## Quadratic Approximation to Find p

nodes in (12) is

<!-- formula-not-decoded -->

The derivative of Q(x) is

<!-- formula-not-decoded -->

Solving 2'(x) = 0 in the form l'(po + hmin) = 0 yields

<!-- formula-not-decoded -->

Multiply each term in (16) by 2h? and collect terms involving hinun:

<!-- formula-not-decoded -->

This last quantity is easily solved for hmin:

<!-- formula-not-decoded -->

The value Pmin = Po + hmin is a better approximation to p than po. Hence we can replace po with min and repeat the two processes outlined above to determine a new h and a new min. Continue the iteration until the desired accuracy is achieved. · The details are outlined in Program 8.3.

## Steepest Descent or Gradient Method

Now let us turn to the minimization of a function f(X) of N variables, where X =

```
(x), x2.....rN). The gradient of f(X) is a vector function defined as follows (18) grad f(X) = (fi.f2..... fN).
```

where the partial derivatives fk = ôf/ дxx are evaluated at X.

Recall that the gradient vector (18) points locally in the direction of the greatest rake of increase of f(X). Hence - grad f(X) points locally in the direction of the greatest decrease. Start at the point Po and search along the line through Po in the direction So = -G/ 1G||, where G = grad f(Po). You will arrive at a point P1. where a local minimum occurs when the point X is constrained to lie on the line X = Po + :So.

Next, we can compute G = grad f(P) and move in the search direction S1 = -G/|G|I. You will come to P2, where a local minimum occurs when X is constrained 1o lie on the line X = P. + rS,. Iteration will produce a sequence (P) of points with the property f(Po) &gt; f(PI)&gt;...= J(Px) &gt; ... If lim,→∞ Px = P, then f(P) will be a local minimum for f(X).

## Outline of the Gradient Method

Suppose that P&amp; has been obtained.

```
Step I. Evaluare the gradient vector G = grad f(Pk). Step 2. Compute the search direction $ = -G/ G|i. Step 3. Perform a single parameter minimization of $(1) = f(Pk + i S) on the a local nimum are i cur The relation cama Pit aere shows that this is a minimum for f(X) along the search line X = PxAmin S. Step 4. Construct the next point Px+1 = P* + hminS. Step 5. Perform the termination test for minimization; that Is, are the function values f (Pk) and f (Pk+1) sufficiently close and the distance || PA+1 - Pull
```

- small enough?

Repeat the process.

```
Program 8.1 (Golden Search for a Minimum). To numerically approximate the minimum of j (x) on the interval [a, b] by using a golden search. Proceed with the method only if f(x) is a unimodal function on the interval [a, b]. function[S,E,G]=golden(f, a, b, deita, epsilon)
```

```
Input - I is the object function input as a string 'f
```

```
" and b are the end potats of the interva - delta is the tolorance for the abscissas
```

```
- epsilon is the tolerance for the ordinates 'Dutput - S= (p,yp) contains the abscissa p and % the ordinate yp of the minimum - E=(dp, dy) contains the error bounds for p and yP - G is an 1 x 4 matrix: the kth row contains % [ak ck dik bk]; the values of a, c, d, and b at the Eth iteration ri=(sqrt (5)-1)/2; 12=11~2; ya=teval (1, a); yb=feval (f,b) ; c=a+r2*h; dratri*h; yc=feval (f,c) ; yd-feval (f,d) ; *-1; A (k) =a; B (k) =b; C(k) =c; D(k) =d; while(abs(yb-ya)>epsilon)|(h>delta) k=k+1; if (yc<yd) bad; yboyd; d=c; yd=yc; h=b-a; c=atr2*h; y=feval (f,c); else a=c: ya=yc, c=d: yc=yd; h=b-a; d-atr1*h; yd-feval (f, d) ; end A(k)=a;B(k) =b;C(k)=c;D(k)=d;
```

```
end dp=abs (b-a) ; dyzabs (yb-ya) ; P=a:
```

```
argument of I needs to be a 1 x n array. To illustrate consider saving the function in li=hi; for j=1:0+1 cnt=0; % Start of Nelder-Mead algorithm while(Y(hi)>Y(1o)tepsilon&cnt<max1)|cnt<min1
```

```
ур-ya; if (yb<ya) p=b; ур=yb; end G=[A' C' D' B']; S= [P yp] ; E= [dp dy] : Programs 8.2 and 8.4 require that the object function f be saved as an M-file. Tr: Example 8.3 as an M-file: function z*f (V) Z=0; x=V(1); y=V(2); 2=x. "2-4xty. "2-y-x.*y; Program 8.2 (Nelder-Mead's Minimization Method). To approximate a local minimum of f(x1, x2,...,xN), where f is a continuous function of N real variables, and given the N+ 1 initial starting points Vx = (ukI,....uk N) for k = 0, 1,.... N. function [VO, yO, dV, dy] -nelder (F,V, min1, max1, epsilon, show) of iterations % % % % % % % - epsilon is the tolerance - show == 1 displays iterations (P and Q) %Output - VO is the vertex for the minimum - yO is the function value F(VO) - dV is the size of the final simplex - dy is the error bound for the minimum - P is a matrix containing the vertex iterations - Q is an array containing the iterations for F(:: if nargin==5, show=0; end [mm n]=size (V); % Order the vertices foI j=1:n+1 Z=V (1,1:0); Y (j) = feval (F,Z) ;
```

```
end [om 101-min(Y) ; [mm hi]-max (Y); ho=1o; if (j~=108j~=hi&Y(j)<=Y(11)) 1i=j; if (j~=hi&j~=10&Y(j)>=Y(ho)) S=zeros(1,1:n) ; for j=1:n+1 S=StV (j,1:n) ; end M= (S-V(hi, 1:n)) / n; R=2*M-V(bi, 1:n) ; yR=feval (F,R); if (yR<Y(ho)) if (Y (11) <yR) V(hi, 1:n) =R; Y (hi) =yR; else E=2*R-M; yE=feval (F,E) ; + (yE<Y (1i)) V(hi, 1:n) = E; Y(hi) =yE; else V(hi, 1:n) =R; Y(hi)=yR; end end else if (yR<Y(hi)) V(hi, 1:n) =R; Y (hi) =yR;
```

```
end C= (V(hi, 1: 1)+M) / 2; yC=feval(F,C) ; C2= (M+R) / 2; yC2=feval (F,C2) ; if (yC2<yC) C=C2; end if (yC<Y(bi)) V(bi, 1:n) =C; Y (bi) =yC; for j=1:n+1 if (j~=10) (j,1:)= (V(j,1:a)+V(1o,1:n))/2; Z=V(j,1:1) ; Y(j)=feval (F,Z) ; end end end end [mm 10]=min (Y) ; [mm b1] =max (Y) : 1i=hi; ho=1o; for j=1:n+1 if (j~=10&j~=hi&Y(j)<=Y(11)) li=j: end. if (j~=hi&j~=]0&Y(j)>=Y(ho)) end. end cnt=cnt+1; P(cat,:) =V (10, :): Q(cnt) =Y (10) ; end % End of Nelder-Mead algorithm %Determine size of simplex snorm=0; for j=1:n+1 5=00In(V(j)-V(10)) ; if (snorm) snorm=s; end end YO=Y(10); #V=snorm; ly=abs (Y (hi)-Y (10)) ; if (show==1) disp (P); disp (Q); end Program 8.3 (Local Minimum Search Using Quadratic Interpolation). To find a local minimum of the function f(x) over the interval (a, b], by starting with one initial approximation po and then searching the intervals [a, pol and [po, b]. function [p.yp, dp, dy, PI=quadmin(f, a, b, delta, epsilon) /Input - I 1s the object function input as a string 'f' - a and b are the end points of the interval - delta is the tolerance for the abscissas - epsilon is the tolerance for the ordinates %Output - p is the abscissa of the minimum - yp is the ordinate of the minimum - dp is the error bound for P - dy is the error bound for yp - P is the vector of iterations po=a; maxj=20; тах-30 : big=1e6; err=1: k=1; P (k) =pO; cond=0; if (abs(p0)>1e4), h=abs(p0)/1e4; end while(k<maxkkerr>epsilon&cond~=5) f1=(feval(I,p0+0.00001)-feval (f,pO-0.00001))/0.00002; if (f1>0), h=-abs (b) ; end p1=p0+h; p2=p0+2*h;
```

```
h=abs (h) ; bo=aos (hmin) ; hi=abs (hmin-b); h2-abs (hmin-2+h) ; %Determine magnitude of next h if (h0<h), b=h0; end. if(t1<h),h=h1; end. if(h2<h),h=h2; end if (h==0),h=hmin; end if (h<delta), cond=1; end if (abs(b)>big/abs (pmin)>big),cond=b;end Termination test for minimization e0=abs (yO-ymin); e1=abs (y1-ymin); e2=abs (y2-ymin); if (e0~=0 & e0<er:), err=e0; end if (e1~=0 & elserr), err=el; end If (e2~=0 & 2<err), err=e2; end if (eO~=0 & e1==0 & e2==0), error=0;end if (err<epsilon), cond=2; end pO=pmin; k=k+1; end end dp=n; if (cond==28h<delta), cond=3; end Program 8.4 requires that the object function f be saved as an M-file. Additionally. e search direction - grad f/ ligrad f|| needs to be saved as an M-fle. To illustral onsider the function f from Example 8.3, where the pradient of f is (2x-4-7. 2y 1 - i). An appropriate M-file for this particular function f is function z=G(V)
```

```
pmin po; yo=feval (f,pO); y1=feval (f,p1); y2=feval(f,p2); ymin=yo; cond=0; j=0; /Determine h so that y1<y0ky1<y2 while(j<maxj&abs(h)>deltakcond== if (yO<=y1), p2=p1; y2=y1; h=h/2; p1=00+h; y1 feval (f,p1) ; if (y2<y1), p1=p2: y1=y2; h=2*h; p2=p0+2*b; y2=feval (f,p2); else cond=-1; end end j=j+1; if (abs(h)>big|abs (p0)>big), cond=5; end end if (cond==5), pnin=p1; ymin-feval (f,p1) ; else %Quadratic interpolation to find y] d=4*y1-2*yO-2*y2; if (d<0), hmin=h* (4*y1-3*yO-y2›/d: else hm in=h/3; cond-4: end pain=p0+hmin; ymin=feval(f,pnin): F=pO; sp=feval (f, p) ; dy-err; z=Zeros (1,2) ; x=V (1) ;y=V(2); g=[2x-4-y 2*y-1-x]; 2=-(1/n0rm(g)) *g:
```

Program 8.4 (Steepest Descent or Gradient Method). To numerically approximate a local minimum of f(X), where f is a continuous functi.n of N real variables and X = (x1, x2,..., xN), by starting with one point Po and using the gradient method.

```
function [PO, y0, err] =grads (F,G, PO, max 1, delta, epsilon, show) Input - F is the object function input as a string 'F' % - c =-(1/norm"(grad F))*grad. F; the search direction % input as a string 'G' - PO is the initial starting point - max1 is the maximum number of iterations % % - delta is the tolerance for hmin in the single barameter minimization in the search direction - epsilon is the tolerance for the error in yo % - how: if showe=1 the iterations are displayed %Output - PO is the point for the minimum - yO is the function value F(PO) % - err is the error bound for yo % - P is a vector containing the iterations if nargin==5, show=0; end [mm n]=] size (PO) ; maxj=10; big=168; h=1; P=zeros (maxj, n+1) ; 1en=norm (PO) : yO=feval (F,PO) ; if (1en>e4),h=len/1e4; end er=1; cnt=0; cond=0; P(cnt+1, :) = [PO yO]; while(cnt<max1&cond~=58(h>deitalerr>epsilon)) %Compute search direction S=feval (G,PO) ; Start single parameter quadratic minimization P1=P0+h*S; P2=PO+2*h*$; yi=feval (F,P1) ; y2=feval (F,P2) ; cond=0: 1=0; while (j<maxjacond==0) len=norm (PO) ; if (yo<y1) P2=P1; y2=y1;
```

```
h=b/2; P1=P0+h*S; y1=feval (F,P1) ; else if (y2<y1) P1=P2; y1=y2; h=2*h; P2=P0+2*h*s; y2=feval (F,P2); else cond=-1; end end j=j+1; if (h<delta), cond=1; end if (abs(h)>big|len>big), cond=5; end and If (cond==5) min=P min=y. else d=4#y1-2#yO-2*y2; if (a<0) hmin=h* (4*y1-3*y0-y2)/d; else cond=4; bmin=h/3; end 10-abr a magnitude of next h if (b2<b), h=h2; end if(h==0), h=hmin; end if (h<delta).cond=1; end
```

```
%Termination test for mininization e0=abs (y0-ymin) ; e1=abs (y1-ymin); e2=abs (y2-ymin) ; if (eO~=0&e0<err),err=e0; end if (el~=0&el<err), err=el; end if (e2v=0&e2<erI), err=e2; end if(eO==0&e1==0&e2==0), err=0; end if (err<epsilon), cond=2; end if (cond==2&h<delta), cond=3; end end cnt=cnt+1; Pícnt+1, :)=[Pmin ymin] ; PO=Pmin; yO=ymin; end if (show==1) disp(P) ; end
```

## Exercises for Minimization of a Function

1. Use Theorem 8.1 to determine where each of the following functions is increasing and where it is decreasing.
2. (a) f(x) = 2x3- 9x2+ 12x-5
3. (b) f(x) = x/(x + 1)
4. (c) f(x) = (x + 1)/x
5. (d) f(x) =x*
2. Use Definition 8.3 to show thai the following functions are unimodal on the given intervals.
7. (a) f(x)=*- 2x +1;10,4]
8. (b) f(x) = cos(x); [0, 3)
9. (c) f(x) = x*; [I, 10]
10. (d) f(x) = -x (3-x)5/3: 10, 3]
3. Use Theorems 8.3 and 8.4, if possible, to find all local minima and maxima of each of the following functions on the given interval.
12. (a) f(x) =4x3-8x2-11x + 5:10.21
13. (b)f(x) =x+3/x2:10.5,31
14. (c) f(x) = (x + 2.5)/(4-x2):[-1.9,1.91
15. (d) f(x)=e*/x?: 10.5.31
16. (e) f(x) = - sin(x) - sin(3x)/3; [0, 2]
17. (f) f(x) = - 2 sin(x) + sin(2x) - 2 sin(3x)/3; [1,3]
4. Find the point on the parabola y = x2 that is closest to the point (3, 1).
5. Find the point on the curve y = sin(x) that is closest to the point (2, 1).
6. Find the points) on the circle x? + y? = 25 that is farthest from the chord AB if A = (3,4) and B= (-1, 24).
7. Use Theorem 8.5 to find the local minimum of each of the following functions.
22. (a) f(x,y)=x3+y3-3x-3y+5
23. (b)f(x,y) = x°+y+*-2y-*y+1
24. (c) f(x, y) = x'y + xy? - 3xy
25. (d) f(x,y) = (x-y)/(x?+y+2)

(Rosenbrock's parabolic valley, circa 1960)

- (e) f(x.y) = 100(y-x3)2+(1-x)?
8. Let B = (2. - 3), G = (1. 1), and W = (5,2). Find the points M, R, and E and sketch the triangles that are involved.
9. Ske sh the rangles that are in)ved W = (3, 1). Find the points M, R. and F and
10. Che pined apor har = (8 + 6) is the midpoint of the line semen joining.
12. Give a vector proof of equation (11).
11. Give a vector proof of equation (10).
13. Give a vector proof that the medians of any triangle intersect at a point that is two hirds of the distance from each vertex to the midpoint of the opposite sid
- (a) Sketch the tetrahedron BGPW.
14. Let B = (0, 0, 0), G = (1, 1, 0), P = (0, 0, 1), and W = (1,0,0).
- (b) Find M = (B + G+P)/3.
- (d) Find E = 2R - M and sketch the tetrahedron BGPE.
- (c) Find R = 2M - W and sketch the tetrahedron BGP R.
15. Let B = (0,0, 0), G = (0,2, 0), P= (0,1, 1), and W = (2,1,0). Follow the instructions in Exercise 14.

## Algorithms and Programs

1. Use Program 8.1 to find the local minimum of each of the functions in Exercise 3 with an accuracy of eight decimal places.
2. Use Program 8.3 to find the local minimum of each of the functions in Exercise 3 wit n accuracy of eight decimal places. Start with the midpoint of the given interv

3. Use Program 8.2 to find the minimum of each of the functions in Exercise 7 with :: accuracy of eight decimal places. Use the following starting vertices:
2. (a) (1,2), (2, 0), and (2, 2)
3. (b) (0, 0), (2, 0), and (2, 1)
4. (c) (0, 0), (2, 0), and (2, 1)
5. (d) (0, 0), (0, 1), and (1, 1)
6. (e) (0, 0), (1, 0), and (0, 2)
4. Use Program 8.4 to find the minimum of each of the functions in Exercise 7 with an accuracy of eight decimal places. Use the starting vertex:
8. (a) (1,2)
9. (d) (0.5,0.11)
10. (b) (0,0.3)
11. (e) (0,0)
5. In Program 8.4 the x and y coordinates of the iterations are stored in the first two columns of the matrix P, respectively. Modify Program 8.4 so that it will plot the x and y coordinates of Ethe iterations on the same coordinate system. Hint. Incorporate the command plot (P(: "1), P(:,2), '. ") into your program. Use this program on the functions in Exercise 7.
6. Use Program 8.2 to find the local minimum of each of the following functions; with an accuracy of eight decimal places.
14. (a)/(x.y,2)=2x?+2y2+2-2xy+y2-7y-42 Start with (1, I, I), (0, 1, O), (1, 0, 1), and (0, 0, 1).
15. (b) flx,y,214)=2(22+y7+2+47)-xly+2-41+42-34-83-52-94 Start the search near (1, 1, 1, 1).
16. (c) f(x, y,z, u) = xyzu+ - + 1+1+1 x Start the search near (0.7, 0.7, 0.7, 0.7).
7. Use Program 8.4 to find the local minimum of each of the functions in Problem 6. Use a starting value near one of the given vertices.
8. Use Program 8.1 and/or 8.3 to find all local maxima and minima of the following function in the interval [0, 2].

<!-- formula-not-decoded -->

9. Find the point on the surface z = x? + y? that is closest to the point (2, 3, I).
10. A company has five factories A, B, C, D, and E, located at the points (10, 10:), (30.50), (16.667, 29), (0.555, 29.888), and (22.2221, 49.988), respectively, in the xy-plane. Assume that the distance between two points represents the driving dis tance, in miles, between the factories. The company plans to build a warehou 0. ome point in the plane. It is anticioated that during an average week there will bi 18, 20, 14, and 25 deliveries made to factories A, B, C, D, and E, respectively. Ideally,
3. (c) (0.1, 0.1)
4. to minimize the weekly mileage of delivery vehicles, where should the warehouse be located?
11. In Problem 10, where should the warehouse be located if, due to zoning restrictions. it must be located at a point on the curve y = x??

<!-- image -->

## Solution of Differential Equations

ifferential equations are commonly used for mathematical modeling in science ar gineering. Often there is no known analytic solution and numerical approximatior are required. As an illustration, we consider population dynamics and a nonline:r system that is a modification of the Lotka-Volterra equations:

<!-- formula-not-decoded -->

with the initial condition x (0) = 2 and y(0) = 1 for 0 ≤ 1 ≤ 30. Although the numerical solution is a list of numbers, it is helpful to plot the polygonal path joining the approximation points ( (*k, yk)) and plot the trajectory shown in Figure 9.1. In thi,

Figure 9.2 The solution curves y(1) = 1 té ' + C.

<!-- image -->

<!-- image -->

chapter we present the standard methods for solving ordinary differential equations. systems of differential equations, and boundary value problems.

## 9.1 Introduction to Differential Equations

Consider the equation

<!-- formula-not-decoded -->

t is a differential equation because it involves the derivative dy/dt of the "unknow unction" y = y(t). Only the independent variable 1 appears on the right side o equation (1): hence a solution is an antiderivative of 1 - e '. The rules of integration can be used to find y (t):

<!-- formula-not-decoded -->

where C is the constant of integration. All the functions in (2) are solutions of (1) because they satisfy the requirement that y'(t) = 1 - el. They forn the family of

Integration was the technique used to find the explicit formula for the functions in (2), and Figure 9.2 emphasizes that there is one degree of freedom involved in the solution, that is, the constant of integration C. By varying the value of C, we "move the solution curve" up or down, and a particular curve can be found that will pass through any desired point. The secrets of the world are seldom observed as explicit formulas. Instead, we usually measures how a change in one variable affects another variable. When this is translated into a mathematical model, the result is an equation involving the rate of change of the unknown function and the independent and/or dependent variable.

<!-- image -->

Consider the temperature y(t) of a cooling object. It might be conjectured that the rate of change of the temperature of the body is related to the temperature difference between its temperature and that of the surrounding medium. Experimental evidence verifies this conjecture. Newton's law of cooling asserts that the rate of change is directly proportional to the difference in these temperatures. If A is the temperature of the surrounding medium and y (t) is the temperature of the body at time 1, then

<!-- formula-not-decoded -->

where k is a positive constant. The negative sign is required because dy / dt will be negative when the temperature of the body is greater than the temperature of the medium.

If the temperature of the object is known at time t = O, we call this an initial condition and include this information in the statement of the problem. Usually, we are asked to solve

<!-- formula-not-decoded -->

The technique of separation of variables can be used to find the solution

<!-- formula-not-decoded -->

For each choice of yo, the solution curve will be different, and there is no simple way to move one curve around to get another one. The initial value is a point where the desired solution is "nailed down." Several solution curves are shown in Figure 9.3, and it can be observed that as t gets large the temperature of the obiect approaches room temperature. If yo « A, the body is warming instead of cooling.

## Initial Value Problem

Definition 9.1. A solution to the initial value problem (I.V.P.)

<!-- formula-not-decoded -->

on an interval to, b] is a differentiable function y = y (t) such that

<!-- image -->

<!-- formula-not-decoded -->

Notice that the solution curve y = y (1) must pass through the initial point (10. 40).

## Geometric Interpretation

At each point (t, y) in the rectangular region R = |(t, y) : a ≤ 1 ≤ 0,c ≤ y ≤ d). the slope of a solution curve y = y (t) can be found using the implicit formula m = f (1, y (t)). Hence the values mi, j = f(ti, yj) can be computed throughout the rectangle, and each value mi, j represents the slope of the line tangent to a solution curve that passes through the point (li, y'i).

A slope field or direction field is a graph that indicates the slopes (mi. j) over the region. It can he used to visualize how a solution curve "fits" the slope constraint. To move along a solution curve, one must start at the initial point and check the slope field to determine in which direction to move. Then take a small step from to to to + h horizontally and move the appropriate vertical distance hf (to, yo) so that the resulting displacement has the required slope. The next point on the solution curve is (11. y1) Repeat the process to continue your journey along the curve. Since a finite number of steps will be used, the method will produce an approximation to the solution.

Example 9.1. The slope field for y' = (t- y) /2 over the rectangle R = (r. y) : 0 ≤ 1 ≤ 5, 0 ≤ y ≤ 4} is shown in Figure 9.4. The solution curves with the following initial values are shown:

<!-- formula-not-decoded -->

Definition 9.2. Given the rectangle R = |(t, y) : a ≤ 1 ≤ b, c = y ≤ d), assume that f(t, y) is continuous on R. The function f is said to satisfy a Lipschuz condition in the variable y on R provided that a constant L &gt; O exists with the property that

<!-- formula-not-decoded -->

whenever (t, y1), (t, y2) € R. The constant L is called a Lipschitz constant for f. 4

Theorem 9.1. Suppose that f(t, y) is defined on the region R. If there exists a constant L &gt; O so that

<!-- formula-not-decoded -->

then f satisfies a Lipschitz condition in the variable y with Lipschitz constant L nver the rectangle R.

Proof. Fix / and use the mean value theorem to get c1 with yi &lt; cy &lt; y2 so that

<!-- formula-not-decoded -->

Theorem 9.2 (Existence and Uniqueness). Assume that f(t. y) is continuous in a region R = ((t, y) : 10 ≤ 1 ≤ b,c ≤ y ≤ d}. If f satisfies a Lipschitz condition on R in the variable y and (to, yo) € R, then the initial value problem (6), ý' = f(t, y) with y(to) = yo, has a unique solution y = y(t) on some subinterval to ≤ t ≤ to + 8.

Proof. See a text on differential equations such as Reference [38].

•

Let us apply Theorems 9.1 and 9.2 to the function f(t, y) = (1 - y) /2. The partial derivative is fy (t, y) = -1/2. Hence | fv(r, y)| ≤ † and, according to Theorem 9.1, the Lipschitz constant is L = †. Therefore, by Theorem 9.2 the I.V.P. has a unique

Sketches of the slope field and solution curves can be constructed by using the meshgrid and quiver commands in MATLAB. The following M-file will generate a graph analogous to Figure 9.4. In general, care must be taken to avoid points (t, y) at which y' is undefined.

```
It,y]-meshgrid(1:5,4:-1:1); dt=ones (5,4) ; dy=(t-y) / 2; quiver (t,y, dt, dy) ; hold on x=0:. 01:5; z1=3*еxp(-x/2)-2+x; 22=6*exp(-x/2)-2+X; plot (x, 21, x, 22) hold off
```

## Exercises for Introduction to Differential Equations

- In Exercises 1 through 5:
- ia) Show that y(t) is the solution to the differential equation by substituting y(1) and ý'(r) into the differential equation ý'(f) = f (r, y(r)).
- 'b) Use Theorem 9.1 to find a Lipschitz constant L for the rectangle R = ((t, y) : 0 ≤ 1 ≤ 3,0 ≤ y ≤ 5).

<!-- formula-not-decoded -->

In Exercises 6 through 9, construct a graph of the slope field mig = f(ti, yj) over the rectangle R = ((r,y) : 0 &lt; 1 ≤ 4,0 &lt; y ≤ 4) and the indicated solution curves on the same coordinate system.

<!-- formula-not-decoded -->

10. Here is an example of an initial value problem that has "two solutions": ý' = 311 i with y (0) = 0.
2. (a) Verify that y(t) = 0 fort ≥ D is a solution.
3. (b) Verify that y(t) = 13/2 fort ≥ 0 is a solution.
4. (c) Does this violate Theorem 9.2? Why?

## 11. Consider the initial value problem

<!-- formula-not-decoded -->

- (a) Verify that y(t) = sin(t) is a solution on [0, I/4].
- (b) Determine the largest interval over which the solution exists.
12. Show that the definite integral Ja J (1) di can be computed by solving the initial val.: problem

<!-- formula-not-decoded -->

In Exercises 13 through 15, find the solution to the I.V.P.

13. ý' = 312 + sin(r), y (0) = 2
2. 14y'=17, (0) = 0
15. y' = e-17/2, y (0) = O. Hint. This answer must be expressed as a certain integral.
16. Consider the first-order differential equation

<!-- formula-not-decoded -->

Show that the general solution y (r) can be found by using two special integrals. First define F(1) as follows:

<!-- formula-not-decoded -->

Second, define y(t) as follows:

<!-- formula-not-decoded -->

Hint. Differentiate the product F(t) y(r).

17. Consider the decay of a radioactive substance. If y(t) is the amount of substance resent at time t, then y(r) decreases and experiments have verified that the rate o change of y(r) is proportional to the amount of undecayed material. Hence the I.V.I for the decay of a radioactive substance is

<!-- formula-not-decoded -->

- (a) Show that the solution is y(1) = roe-kr
- (b) The half-life of a radioactive substance is the time required for half of an initial amount to decay. The half-life of '4C is 5730 years. Find the formula y(t) that gives the amount of '4C present at time t. Hint. Find k so that y (5730) = 0.5yo.
- (c) A piece of wood is analyzed and the amount of 'C present is 0.712 of the amount that was present when the tree was alive. How old is the sample of
- (d) Ai a certain instant, 10 mg of a radioactive substance is present. After 23 seconds, only 1 mg is present. What is the half-life of the substance?

In Exercises 18 through 19, derive an equation for the I.V.P. and find its solution.

18. Are ua picken sales he lifere professie ales er league are projected lund or 5300 million. Assume that annual ticket sales are initially $0 and must be $40 million after 3 years (or the league folds). Based on these assumptions, how long will it take for annual ticket sales to reach $220 million?
19. The interior volume of a new library is 5 millon cubic feet. The ventilation system introduces fresh air into the library at the rate of 45,000 cubic feet per minute. Before he ventilation system is turned on, the percents of carbon dioxide in the interior of the library and in the exterior fresh air are measured at 0.4% and 0.5%, respectively Determine the percentage of carbon dioxide in the library 2 hours after the ventilation

## 9.2 Euler's Method

The reader should be convinced that not all initial value problems can be solved explicitly, and often it is impossible to find a formula for the solution y (t); for example, there is no "closed-form expression" for the solution to y' = 13 + y? with y (0) = 0. Hence for engineering and scientific purposes it is necessary to have methods for ap proximating the solution. If a solution with many significant digits is required, then more computing effort and a sophisticated algorithm must be used

Let [a, b] be the interval over which we want to find the solution to the well-posed I.P.'=f(t,y) with y(a) =yo. In actuality, we will not find a differentiable function that satisfies the I.V.P.. Instead, a set of points | (lic, yk)) is generated, and the points are used for an approximation (i.e., y(1x) = yk). How can we proceed to construct a "set of points" that will "satisfy a differential equation approximately"? First we choose the abscissas for the points. For convenience we subdivide the interval la, b] into M equal subintervals and select the mesh points

The first approach is called Euler's method and serves to illustrate the concepts involved in the advanced methods. It has limited usage because of the larger error that is accumulated as the process proceeds. However, it is important to study because the error analysis is easier to understand.

<!-- formula-not-decoded -->

The value h is called the step size. We now proceed to solve approximately

<!-- formula-not-decoded -->

Assume that y(t), y'(t), and y"(t) are continuous and use Taylor's theorem to expand y (1) about t = to. For each value t there exists a value cy that lies between to and t so that

<!-- formula-not-decoded -->

When y'(10) = f(to, y (to)) and h = 11 - 10 are substituted in equation (3). the result is an expression for y (11):

<!-- formula-not-decoded -->

If the step size h is chosen smail enough, then we may neglect the second-order term (involving h2) and get

<!-- formula-not-decoded -->

which is Euler's approximation..

The process is repeated and generates a sequence of points that approximates the solution curve y = y(t). The general step for Euler's method is

<!-- formula-not-decoded -->

Example 9.2. Use Euler's method to solve approximately the initial value problem:

<!-- formula-not-decoded -->

The step size must be chosen, and then the second formula in (6) can be determined for computing the ordinates. This formula is sometimes called a difference equation and in this case it is

<!-- formula-not-decoded -->

If we trace the solution values recursively, we see that

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Table 9.1 Compound Interest in Example 9.3

| Siep size, h   |   Vumber of terations, 1 | Approximation to y (5), M    |
|----------------|--------------------------|------------------------------|
|                |                        5 | 1000(1+9)? == 1610.51        |
|                |                       60 | 100(1+92) -16531             |
|                |                     1800 | 1000(1 + 362) 1800 = 1648.61 |

For most problems there is no explicit formula for determining the solution points, and each new point must be computed successively from the previous point. However, for the initial value problern (7) we are fortunate; Euler's method has the explicit solution

<!-- formula-not-decoded -->

Formula (10) can be viewed as the "compound interest" formula, and the Euler ap proximation gives the future value of a deposit

Example 9.3. Suppose that $1000 is deposited and earns 10% interest compounded coninuously over 5 years. What is the value at the end of 5 years

Ve choose to use Euler approximations with h = 1, I, and to to approximate y (5 for the I.V.P:

<!-- formula-not-decoded -->

Formula (10) with R = 0.1 produces Table 9.1.

Think about the different values ys, Y60, and y1800 that are used to determine the future value after 5 years. These values are obtained using different step sizes anc reflect different amounts of computing effort to obtain an approximation to y (5). The so lution to the I.V.P. is y (5) = 1000e. = 1648.72. If we did not use the closed-form solution (10), then it would have required 1800 iterations of Euler's method to obtain

If bankers had to approximate the solution to the I.V.P. (7), they would choose Euler's method because of the explicit formula in (10). The more sophisticated methods for approximating solutions do not have an explicit formula for finding yk, but the

## Geometric Description

f you start at the point (to, yo) and compute the value of the slope mo = f(to. yo and move horizontally the amount h and vertically hf (to. Yo), then you are movin

<!-- image -->

ong the tangent line to y(r) and will end up at the point (41. yI) (see Figure 9.5 otice that (t1, yi) is not on the desired solution curve! But this is the approximatio that we are generating. Hence we must use (11, yI) as though it were correct and proceed by computing the slope m1 = f(11, yI) and using it to obtain the next vertical displacement hf (11, Y1) to locate (12, y2), and so on.

## Step Size versus Error

The methods we introduce for approximating the solution of an initial value problein are called difference methods or discrete variable methods. The solution is approximated at a set of discrete points called a grid (or mesh) of points. An elementary single-step method has the form yk+1 = yk + h$ (ik, yk) for some function $ called an increment function. 22302223

When using any discrete variable method to approximately solve an initial value problem, there are two sources of error: discretization and round off.

Definition 9.3 (Discretization Error). Assume that (k. y)\_o is the set of discrete approximations and that y = y (1) is the unique solution to the initial value prob-

The global discretization error ex is defined by

<!-- formula-not-decoded -->

It is the difference between the unique solution and the solution obtained by the discrete variable method.

The local discretization error ek+1 is defined by

<!-- formula-not-decoded -->

It is the error committed in the single step from ta to ik+1:

When we obtained equation (6) for Euler's method, the neglected term for eac tep was y (2) (cx) (h? (2). If this was the only error at each step, then at the end of th interval [a, b], after M steps have been made, the accumulated error would be

There could be more error, but this estimate predominates. A detailed discussion on this topic can be found in advanced texts on numerical methods for differential equations (Reference (75]).

Theorem 9.3 (Precision of Euler's Method). Assume that y(t) is the solution to the I. V.P. given in (2). If y (1) € Co, b] and (ik. yk)L is the sequence of approximations generated by Euler's method, then

<!-- formula-not-decoded -->

The error at the end of the interval is called the final global error (F.G.E.):

<!-- formula-not-decoded -->

Remark. The final global error E(y(b), h) is used to study the behavior of the error tor various step sizes. It can be used to give us an idea of how much computing effort must

<!-- formula-not-decoded -->

for the larger step size, and

<!-- formula-not-decoded -->

Hence the idea in Theorem 9.3 is that if the step size in Euler's method is reduced by a factor of t we can expect that the overall F.G.E. will be reduced by a factor of !.

Example 9.4. Use Euler's method to solve the I.V.P.

<!-- formula-not-decoded -->

Compare solutions for h = 1, 4, 4, and j.

Figure 6 - 0/20 0:3 with de fital condition y(0) = 1.

<!-- image -->

Figure 9.6 shows graphs of the four Euler solutions and the exact solution curve y (1) = 3e 1/2 - 2 + 1. Table 9.2 gives the values for the four solutions at selected abscissas. Fir the step size h = 0.25, the calculations are

<!-- formula-not-decoded -->

This iteration continues until we arrive at the last step:

<!-- formula-not-decoded -->

Example 9.5. Compare the F.G.E. when Euler's method is used to solve the I.V.P.

<!-- formula-not-decoded -->

Table 9.3 gives the F.G.E. for several step sizes and shows that the error in the approximation to y(3) decreases by about when the step size is reduced by a factor of I. For the smaller step sizes the conclusion of Theorem 9.3 is easy to see:

using step sizes 1,,..4.

<!-- formula-not-decoded -->

Table 9.2 Comparison of Euler Solutions with Different Step Sizes for y' = (t - y)/2 over [0, 3] with y (0) = 1

|       | yk    | yk       | yk       | yk       |             |
|-------|-------|----------|----------|----------|-------------|
|       | h = 1 |          | n= t     | n =8     | X(1e) Exact |
|       |       | 1.0      | 1.0      | 1.0      | 10          |
|       |       |          |          | 0.9375   | 0.943239    |
| 0.25  |       |          | 0.875    | 0.886719 | 0.897491    |
| 0.375 |       |          |          | 0.846924 | 0.862087    |
| 0.50  |       | 0.75     | 0.796875 | 0.817429 | 0.836402    |
| 0.75  |       |          | 0.759766 | 0.786802 | 0.811868    |
| 1.00  | 0.5   | 0.6875   | 0.758545 | 0.790158 | 0.819592    |
| 1.50  |       | 0.765625 | 0.846386 | 0.882855 | 0.917100    |
| 2.00  | 0.75  | 0.949219 | 1.030827 |          | 1.103638    |
| 2.50  |       | 1.211914 |          |          | 1.359514    |
| 3.00  | 1.375 | 1.533936 | 1.880252 |          | 1.669390    |

Table 9.3 Relation between Step Size and E.G.E. for Euler Solutions to y'= (1 - y) /2 over [0, 3] with y(0) = 1

| Step size, h   |   Number of steps, M |   Approximation 10 у (3), УМ |   F.G.E. Error at : = 3, y(3) - УМ |   0(h) = Ch where C = 0.256 |
|----------------|----------------------|------------------------------|------------------------------------|-----------------------------|
| 1              |                    3 |                      1.375   |                           0.29439  |                       0.256 |
|                |                    6 |                      1.53394 |                           0.135454 |                       0.128 |
|                |                   12 |                      1.60425 |                           0.065138 |                       0.064 |
|                |                   24 |                      1.63743 |                           0.031961 |                       0.032 |
|                |                   48 |                      1.65356 |                           0.015833 |                       0.016 |
|                |                   96 |                      1.66151 |                           0.00788  |                       0.008 |
|                |                  192 |                      1.66546 |                           0.003931 |                       0.004 |

Program 9.1 (Euler's Method). To approximate the solution of the initial value problem y' = f(t, y) with y (a) = yo over [a, b] by computing

<!-- formula-not-decoded -->

```
function Ereuler(f, a, b, ya, M) %Input % % % - ya is the initial condition y (a) - M is the number of steps %Output - E=[T' Y'] where I is the vector of abscissas and Y is the vector of ordinates % h= (b-a) /M; T=zeros (1,M+1) ; Y=zeros (1, M+1); T=a:h:b; Y (1) =ya; for j=1: M (j+1)=Y (j)+h*feval(I,T(j),Y(j); end E= [T' Y'];
```

## Exercises for Euler's Method

In Exercises 1 through 5 solve the differential equations by the Euler method.

- (b) Compare the exact solution y (0.4) with the two approximations in part (a).

-

- (a) Leth = 0.2 and do (wo steps by hand calculation. Then let h = 0.1 and de four steps by hand calculation.
- (c) Does the F.G.E. in part (a) behave as expected when h is halved?
- 1ý=p-y with y(0)=1.1(1) =-e'+12-21+2

<!-- formula-not-decoded -->

3. y'=-ry with y(0) = 1, y(1) = e-112

<!-- formula-not-decoded -->

5. y' = 21y with y (0) = 1, y(t) = 1/(1 - 12)
6. Logistic population growth. The population curve P(1) for the United States i assumed to obey the differential equation for a logistic curve P'= aP - bP?. Let : denote the year past 1900, and let the step size be h = 10. The values a = 0.02 ANs b = 0.00004 produce a model for the population. Using hand calculacions, find the Euler approximations to P(t) and fill in the following table. Round off each value Pr
7. Show that when Euler's method is used to solve the I.V.P.

| Year   |             | P(1x) Actual   | Euler aproximation   |
|--------|-------------|----------------|----------------------|
| 1900   | 0.0         | 76.1           | 76.1                 |
| 1910   | 10.0        | 92.4           | 89.0                 |
| 1920   | 20.0        | 106.5          |                      |
| 1930   | 30.0        | 123.1          |                      |
|        | 40.0        |                | T38.2                |
| 1950   | &#124; 50.0 |                |                      |
| 1960   | 60.0        |                |                      |
| 1970   | 70.0        | 204.9          | 202.8                |
| 1980   | 80.0        | 226.5          |                      |

<!-- formula-not-decoded -->

the result is

which is a Riemann sum that approximates the definite integral of f(t) taken over the interval la, b].

8. Show that Euler's method fails to approximate the solution y (t) = 13/2 of the I.V.P.

<!-- formula-not-decoded -->

lustify your answer. What difficulties were encountered?

9. Can Euler's method be used to solve the I.V.P.

<!-- formula-not-decoded -->

Hint. The exact solution curve is y (r) = tan(t).

## Algorithms and Programs

- IN Problems I through 5, solve the differential equations by the Euler method.
- (A) Let h = 0.1 and do 20 steps with Program 9.1. Then let h = 0.05 and do 40 steps
- {bi Compare the exact solution y(2) with the two approximations in part (a).
- (C) Does the F.G.E. in part (a) behave as expected when h is halved?

- (d) Plot the two approximations and the exact solution on the same coordinate system. Hint. The output matrix E from Program 9.1 contains the x and y coordinates of the approximations. The command plot (E(:, 1), E(:, 2)) will produce a graph analogous to Figure 9.6.

<!-- formula-not-decoded -->

6. Consider y' = 0.12y over [0, 5] with y (0) = 1000.
2. (a) Apply formula (10) to find Euler's approximation to y (5) using the step sizes h=1,1, and i.
3. (b) What is the limit in part (a) when h goes to zero?
7. Exponential population growth. The population of a certain species grows at a rate that is proportional to the current population and obeys the I.V.P.

<!-- formula-not-decoded -->

- (a) Apply formula (10) to find Euler's approximation 10 y(5) using the step wizes h= i, t, and i.
- (b) What is the limit in part (a) when h goes to zero?
8. A skydiver jumps from a plane, and up to the moment he opens the parachute thi air resistance is proportional to v3/2 (u represents velocity). Assume that the tir interval is [0, 6] and that the differential equation for the downward direction is

<!-- formula-not-decoded -->

Use Euler's method with h = 0.05 and estimate v(6).

9. Epidemic model. The mathematical model for epidemics is described as follows Assume that there is a community of L members that contains P infected individuals and O uninfected individuals. Let y(r) denote the number of infected individuals at time i. For a mild illness, such as the common cold, everyone continues to be active and the epidemic spreads from those who are infected to those uninfected. SinGe there are PO possible contacts between these two groups, the rate of change of y (t) is proportional to P Q. Hence the problem can be stated as the I VP

<!-- formula-not-decoded -->

- Use L = 25,000, k = 0.00003, and h = 0.2 with the initial condition y (0) = 250, and use Program 9.1 to compute Euler's approximate solution over [Q, 60].
- (b) Plot the graph of the approximate solution from part (a).
- (c) Estimate the average number of individuals infected by finding the average of the ordinates from Euler's method in part (a).
- (d) Estimate the average number of individuals infected by fitting a curve to the data from part (a) and using Theorem 1.10 (Mean Value Theorem for Integrals).
10. Consider the first-order integro-ordinary differential equation

<!-- formula-not-decoded -->

- (a) Use Euler method wind a pradna son to the equation. Him. the general step for Euler's method (6) is

<!-- formula-not-decoded -->

If the trapezoidal rule is used to approximate the integral, then this expression becomes

<!-- formula-not-decoded -->

where 7o(h) = 0 and

<!-- formula-not-decoded -->

- (b) Repeat part (a) using the initial values y (0) = 200 and y (0) = 300.
- (c) Plot the approximate solutions from parts (a) and (b) on the same coordinate system.

## 9.3 Heun's Method

The next approach, Heun's method, introduces a new idea for constructing an algorithm to solve the I. V.P.

<!-- formula-not-decoded -->

To obtain the solution point (11, V1), we can use the fundamental theorem of calculus and integrate y'(t) over [to, 11) to get

<!-- formula-not-decoded -->

where the antiderivative of y'(8) is the desired function y (r). When equation (2) is solved for y (1), the result is

<!-- formula-not-decoded -->

Now a numerical integration method can be used to approximate the definite iniegral in (3). If the trapezoidal rule is used with the step size h == i1 - to, then the result

<!-- formula-not-decoded -->

Notice that the formula on the right-hand side of (4) involves the yet to be deter. mined value y(ti). To proceed, we use an estimate for y(ti). Euler's solution will suffice for this purpose. After it is substituted into (4), the resulting formula for findin! (i1. y1) is called Heun's method:

<!-- formula-not-decoded -->

The process is repeated and generates a sequence of points that approximates the solution curve y = y(1). At each step, Euler's method is used as a prediction, and then the trapezoidal rule is used to make a correction to obtain the final value. The general step for Heun's method is

<!-- formula-not-decoded -->

Notice the role played by differentiation and integration in Heun's method. Dra:s the line tangent to the solution curve y = y(t) at the point (fo, yo) and use it to tind the predicted point (t1, P1). Now look at the graph z = f(t, y(r)) and consider the points (to. fo) and (11, fI), where fo = f(10, yo) and Ji = f(ti. PI). The area of the trapezoid with vertices (to. fo) and (t1, fI) is an approximation to the integral in (3), which is used to obtain the final value in equation (5). The graphs are shown in Figure 9.7.

## Step Size versus Error

The error term for the trapezoidal rule used to approximate the integral in (3) is

<!-- formula-not-decoded -->

If the only error at each step is that given in (7), after M steps the accumulated error for Heun's method would be

<!-- formula-not-decoded -->

The next theorem is important, because it states the relationship between FG.E. and step size. It is used to give us an idea of how much computing effort must be done: to obtain an accurate approximation using Heun's method.

Figure 9.7 The graphs y = y (r) and z = f(1. y(t)) in the derivation of Heun's method.

<!-- image -->

Theorem 9.4 (Precision of Heun's Method). Assume that y(t) is the solution to the I.V.P. (1). If y (2) E CIto, b] and ((ex. Yk))=, is the sequence of approximations generated by Heun's method, then

<!-- formula-not-decoded -->

In particular, the final global error (F.G.E.) at the end of the interval will satisfy

<!-- formula-not-decoded -->

using tape 6 97/2 west lid ane 4. If approximations are computed

<!-- formula-not-decoded -->

for the larger step size, and

<!-- formula-not-decoded -->

Hence the idea in Theorem 9.4 is that if the step size in Heun's method is reduced by a factor of we can expect that the overall overall will be reduced by a factor of !.

Figure 9.8 Comparison of Heun solutions with different step sizes for y' = (1 - y)/2 over [0, 2] with the initia condition y (0) = 1.

<!-- image -->

## Example 9.6. Use Heun's method to solve the I.V.P.

<!-- formula-not-decoded -->

Compare solutions for h = 1, 4, 4, and y.

Figure 9.8 shows the graphs of the first two Heun solutions and the exact solution curve J (1) = 3e-1(2-2+1. Table 9.4 gives the values for the four solutions at selected abscissas. For the step size h = 0.25, a sample calculation is

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

This iteration continues until we arrive at the last step:

<!-- formula-not-decoded -->

## Example 9.7. Compare the F.G.E. when Heun's method is used to solve

<!-- formula-not-decoded -->

using step sizes 1,,...4.

Table 9.4 Comparison of Heun Solutions with Different Step Sizes for y' = (t - y)/2 over [O, 3] with y(0) = 1

|            | Ук       | Ук       | Ук        | Ук                             |                       |
|------------|----------|----------|-----------|--------------------------------|-----------------------|
|            | h =1     | n =1     |           | n = 8                          | y (ik) Exact          |
| 0.125 0.25 | 1.0      | T.o      | 1.0       | 1.0 0.943359 0.897717 0.862406 | 1.0 0.943239 0.897491 |
|            |          |          | 0.898438  |                                |                       |
| 0.375      |          |          |           |                                | 0.862087              |
| 0.50       |          | 0.84375  | 0.838074  | 0.836801                       | 0.836402              |
| 0.75       |          |          | 0.814081  | 0.812395                       | 0.811868              |
| 1.00       | 0.875    | 0.831055 | 0.822196  | 0.820213                       | 0.819592              |
| 1.50       |          | 0.930511 | 0.920143  | 0.917825                       | 0.917100              |
| 2.00       | 1.171875 | 1.117587 | 1. 106800 | 1.104392                       | 1.103638              |
| 2.50       |          | 1692121  | 1.362593  | 1.360248                       | 1.359514              |
| 3.00       | 1.732422 |          | 1.672269  | 1.670076                       | 1.669390              |

Table 9.5 Relation between Step Size and F.G.E. for Heun Solutions t / = (t- y) /2 over [0, 3] with y(0) = 1

| Step size, h   | Number of steps, M   | Approximation 10 У (3), Ум   |   F.G.E. Error at t = 3, 3(3) - УМ | where C=-0.0432   |
|----------------|----------------------|------------------------------|------------------------------------|-------------------|
| 1              | 3 1.732422           |                              |                          -0.063032 | -0.043200         |
|                | 6                    | 1.682121                     |                          -0.012731 | -0.010800         |
|                | 12                   | 1.672269                     |                          -0.002879 | -0.002700         |
|                | 24                   | 1.670076                     |                          -0.000686 | -0.000675         |
| to             | 48                   | 1.669558                     |                          -0.000168 | - 0.000169        |
|                | 96                   | 1.669432                     |                          -4.2e-05  | -0.000042         |
|                | 192                  | 1.669401                     |                          -1.1e-05  | -0.000011         |

Table 9.5 gives the F.G.E. and shows that the error in the approximation to y (3) decreases by about i when the step size is reduced by a factor of !:

<!-- formula-not-decoded -->

•

Program 9.2 (Heun's Method). To approximate the solution of the initial value ! problem y' = f(r, y) with y(a) = yo over la, b] by computing

<!-- formula-not-decoded -->

for k = 0, 1,..., M - 1.

## function H=heun(f, a, b, ya, M)

```
%Input - I is the function entered as a string 'f' % - a and b are the left and right end points % - ya is the initial condition y (a) % - M is the number of steps %Output - H=[T'Y'] where I is the vector of abscissas and % Y is the vector of ordinates h= (b-a) /M; T=zeros (1,M+1) ; Y=zeros (1, M+1) ; Y (1) =ya; for j=1:M k1=feval (I, T(j), Y(j)); k2=feval (1, T(j+1), Y (j) +h*k1) ; Y (j+1)=Y(j)+(h/2)*(k1+k2); end H= (T'Y'];
```

## Exercises for Heun's Method

in Exercises I through 5 solve the differential equations by Heun's method.

- (a) Let h = 0.2 and do two steps by hand calculation. Then let h = 0.1 and do four steps by hand calculation.
- (b) Compare the exact solution y (0.4) with the two approximations in part (a).
- (c) Does the F.G.E. in part (a) behave as expected when h is halved?
- 1.'=-ywithy(0) =1,(1) =-e' +12-21+2
- 2.y=3y+31withy(O)=1.y(1)=$e3-1-1
3. y' =-ty with y (0) = 1, y(r) = e-112
- 4.=e-3-2y with (0) = 1. y(1) = Je-" + 1e-21
5. y'= 2ry? with y (0) = 1, y(t) = 1/(1 - 1) Notice that Heun's method will generate an approximation to y(1) even though the solution curve is not defined at 1 = 1.
6. Show that when Heun's method is used io solve the I.V.P.y' y' = f(1) over la, b] with y(a) = yo = 0 the result is

<!-- formula-not-decoded -->

which is the trapezoidal rule approximation for the definite integral of j (t) taken over the interval la, bl.

7. The Richardson improvement method discussed in Lemma 7.1 (Section 7.3) can be used in conjunction with Heun's method. If Heun's method is used with step size h, then we have

<!-- formula-not-decoded -->

If Heun's method is used with step size 2h, we have

<!-- formula-not-decoded -->

The terms involving Ch? can be eliminated to obtain an improved approximation for y(b), and the result is

The improvement scheme can be used with the values in Example 9.7 to obtain better approximations to y (3). Find the missing entries in the table below.

| h    |               | (4)h -124)/3      |
|------|---------------|-------------------|
| 1    | 1.732422      |                   |
| 12   | 1.682121      | 1.669354          |
| 1/4  | 1.672269      |                   |
| 1/8  | 1.670076      |                   |
| 1/16 |               | 1.669558 1.669385 |
| 1/32 | 1.669432      |                   |
|      | 1164 1.669401 |                   |

8. Show that Heun's method fails to approximate the solution y(r) = 3/2 of the I.V.P

Justify your answer. What difficulties were encountered?

## Algorithms and Programs

In Problems 1 through 5 solve the differential equations by Heun's method.

- (a) Let h = 0.1 and do 20 steps with Program 9.2. Then let h = 0.05 and do 40 steps with Program 9.2.
- (b) Compare the exact solution y (2) with the two approximations in part (a).
- (a) Does the F.G.E. in part (a) behave as expected when h is halved?
- (a) Plot the two approximations and the exact solution on the same coordinate system Hint. The output matrix H from Program 9.2 contains the x and y coordinates o the approximations. analogous to Figure 9.8.

<!-- formula-not-decoded -->

6. Consider a projectile that is fired straight up and falls straight down. If air resistance is proportional to the velocity, the I. V.P. for the velocity (t) is

<!-- formula-not-decoded -->

where vo is the initial velocity, M is the mass, and K the coefficient of air resistance. Suppose that vo = 160 ft/sec and K/M = 0.1. Use Heun's method with h = 1.5 t

<!-- formula-not-decoded -->

Graph your computer solution and the exact solution v(f) = 480e*1/10 - 320 on the same coordinate system. Observe that the limiting velocity is -320 ft/sec.

- I.V.P. for this model is

<!-- formula-not-decoded -->

Suppose that So = 0.1 and R(0.I) = 0. Use Heun's method with h = 0.1 to solve

<!-- formula-not-decoded -->

8. (a) Write a program to implement the Richardson improvement method discussed in Exercise 7.
2. Use your program to approximate y (2) for each of the differential equations in Problems 1-5 over the interval [0, 2]. Use the initial step size h = 0.05. The program should terminate when the absolute value of the difference between iwo consecutive Richardson improvements is &lt; 10-6.

## 9.4 Taylor Series Method

The Taylor series method is of general applicability, and it is the standard to which w compare the accuracy of the various other numerical methods for solving an L.V.P. I can be devised to have any specified degree of accuracy. We start by reformulating Taylor's theorem in a form that is suitable for solving differential equations.

Theorem 9.5 (Taylor's Theorem). Assume that y (1) E CN+"[o, b] and that y (1) has a Taylor series expansion of order N about the fixed value 1 = Ik € [lo, b]:

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

and yU (1) = fli-1(1, y (1)) denotes the (j - 1)st total derivative of the function f with respect to 1. The formulas for the derivatives can be computed recursively:

<!-- formula-not-decoded -->

and, in general,

<!-- formula-not-decoded -->

where P is the derivative operator

The approximate numerical solution to the I.V.P. ý'(t) = f(t, y) over [to. im] is derived by using formula (1) on each subinterval [k, Ik+1]. The general step for Taylor's method of order N is

<!-- formula-not-decoded -->

whethe Taylore od of order N haste prote thate hal lateror (ECE.) error as small as desired. If the order N is fixed, it is theoretically possible to a prior determine the step size h so that the EG.E. will be as small as desired. However, in practice we usually compute two sets of approximations using step sizes h and h/2 and compare the results.

Theorem 9.6 (Precision of Taylor's Method of Order N). Assume that y(t) is the solution to the I.V.P. I y(t) € CNt'Eto, bl and ((1k. ye)Lo is the sequence of approximations generated by Taylor's method of order N, then

<!-- formula-not-decoded -->

In particular, the F.G.E. at the end of the interval will satisfy

<!-- formula-not-decoded -->

The proof can be found in Reference [78].

Examples 9.8 and 9.9 illustrate Theorem 9.6 for the case N = 4. If approximations are computed using the step sizes h and h/2, we should have

<!-- formula-not-decoded -->

for the larger step size, and

<!-- formula-not-decoded -->

Hence the idea in Theorem 9.6 is that if the step size in the Taylor method of order 4 is reduced by a factor of ½ the overall E.G.E. will be reduced by about fo

Example 9.8. Use the Taylor method of order N = 4 to solve y' = (1 - y) /2 on [0, 3] with y (0) = 1. Compare solutions for h = 1, 5, 4, and 5.

The derivatives of y(r) must first be determined. Recall that the solution y(r) is a unction of i, and differentiate the formula y' (1) = f(1, y(t)) with respect to i to ge (2) (1). Then continue the process to obtain the higher derivatives

<!-- formula-not-decoded -->

To find y1, the derivatives given above must be evaluated at the point (10, Yo) = (0, 1). Calculation reveals that

<!-- formula-not-decoded -->

Next the derivatives (d;) are substituted into (5) with h = 0.25, and nested multiplication is used to compute the value yr:

<!-- formula-not-decoded -->

The computed solution point is (11, Y1) = (0.25, 0.8974915).

To determine y2, the derivatives (dj) must now be evaluated at the point (11, Y1) = (0.25, 0.8974915). The calculations are starting to require a considerable amount of computational effort and are tedious to do by hand. Calculation reveals that

<!-- formula-not-decoded -->

Table 9.6 Comparison of the Taylor Solutions of Order N = 4 for y' = (1 - y)/2 over [0, 3) wich y(0) = 1

|       | Ук        | Ук        | Ук        | Ук        |             |
|-------|-----------|-----------|-----------|-----------|-------------|
|       | h= 1      | 1 =$      | 1 = 1     | h= s      | y(1k) Exact |
|       | 1.0       | LO        | 1.0       | 1.0       | 1.0         |
| 5.125 |           |           |           | 0.9432392 | 0.9432392   |
| 0.25  |           |           | 0.8974915 | 0.8974908 | 0.8974917   |
| 0.375 |           |           |           | 0.8620874 | 0.8620874   |
| 0.50  |           | 0.8364258 | 0.8364037 | 0.8364024 | 0.8364023   |
| 0.75  |           |           | 0.8118696 | 0.8118679 | 0.8118678   |
| 1.00  | 0.8203125 | 0.8196285 | 0.8195940 | 0.8195921 | 0.8195920   |
| 1.50  |           | 0.9171423 | 0.9171021 | 0.9170998 | 0.9170997   |
| 2.00  | 1.1045125 | 1.1036826 | 1.1036408 | 1.1036385 | 1.1036383   |
| 2.50  |           | 1.3595575 | 1.3595168 | 1.3595145 | 1.3595144   |
| 3.00  | 1.6701860 | 1.6694308 | 1.6693928 | 1.6693906 | 1.6693905   |

Now these derivatives (dj ) are substituted into (5) with h = 0.25, and nested multiplication is used to compute the value yz:

<!-- formula-not-decoded -->

The solution point is (12, y2) = (0.50, 0.8364037). Table 9.6 gives solution values at selected abscissas using various step sizes.

```
Example 9.9. Compare the F.G.E. for the Taylor solutions to y' = (t - y) / 2 over [0. 31
```

```
with y(0) = 1 given in Example 9.8. able 9.7 gives the F.G.E. for these step sizes and shows that the error in the approx: nation y (3) decreases by about + when the step size is reduced by a factor of ! E((3)h)=1(3)-YM= 0(k) =Ch. where C= -0.000614.
```

The following program requires that the derivatives y', y", y'", and y''' be saved in an M-file named df. For exampie, the following M-fle would save the derivatives from Example 9.8 in the format required by Program 9.3.

```
function z=df (t, y) z=[(t-y)/2 (2-tty) /4 (-2+t-y)/8 (2-tty)/16] ;
```

Table 9.7 Relation between Step Size and FG.E. for the Taylor Solutions to y' = (t- y) /2 over [0, 3]

| Step size, t   |   Number of steps, M |   Approximation ка у (3), УМ |   F.G.E. Error at 1 = 3, y(3) - YM |   where C=-0. 000614 |
|----------------|----------------------|------------------------------|------------------------------------|----------------------|
|                |                    3 |                      1.67019 |                         -0.0007955 |            -0.000614 |
|                |                    6 |                      1.66943 |                         -4.03e-05  |            -3.84e-05 |
|                |                   12 |                      1.66939 |                         -2.3e-06   |            -2.4e-06  |
|                |                   24 |                      1.66939 |                         -1e-07     |            -1e-07    |

Program 9.3 (Taylor's Method of Order 4). To approximate the solution of the ¡ initial value problem ý' = f(1, y) with y(a) = yo over [a, b] by evaluating y", y'"', and y'''' and using the Taylor polynomial at each step.

```
function I4=taylor (df, a, b, ya, M) %Input - df=[y' y'' y''' y'''} entered as a string 'df" % where y'=f(t,y) - a and b are the left and right end points - ya is the initial condition y (a) - M is the number of steps %Output - T4=(T' Y'] where I is the vector of abscissas and % Y is the vector of ordinates h= (b-a) /M; T*ZOIOS (1, M+1); Y=zeros (1, M+1) ; T=a:hib; Y (1) =ya; for j=1:M D=feval (df, I(j), Y(j)) ; (++1) =Y(i)+3*(D(1)+h*(D(2)/2+h*(D(3)/6+h*D(4)/24))): end I4=[T' Y]:
```

## Exercises for Taylor Series Method

In Exercises 1 through 5 solve the differential equations by Taylor's method of order N = 4. (a) Let h = 0.2 and do four steps by hand calculation. Then let h = 0.2 and do two

steps by hand calculation.

- (b) Compare the exact solution y (0.4) with the two approximations in part (a).
- (c) Does the F.G.E. in part (a) behave as expected when h is halved?
- 1.1=p-ywith (0)=1,161) =-e' +12-21+2
- 2.y=3y+31 with y10)=1.4(1)=4031-1-$
3. y'= -ly With y(0) = 1, y(i) = e-1/2

<!-- formula-not-decoded -->

5. y' = 2ry? with y(0) = 1, y(t) = 1/(1 m12)
6. The Richardson improvement method discussed in Lemma 7.1 (Section 7.3) can be used in conjunction with Taylor's method. If Taylor's method of order N = 4 is used with step size h, then y (b) &amp; yh + Cht. If Taylor's method of order N = 4 is used with step size 24, then y(b) = yzh + 16Ch4. The terms involving Cht can be eliminated to obrain an improved approximation for y(b):

<!-- formula-not-decoded -->

This improvement scheme can be used with the values in Example 9.9 to obtain better approximations to y (3). Find the missing entries in the table below.

| h    | (16yh - y2н)/15        |
|------|------------------------|
| 1.0  | 1.6701860              |
| 0.5  | 1.6694308              |
| 0.25 | 1.6693928              |
|      | 0.125 &#124; 1.6693906 |

7. Show that when Taylor's method of order N is used with step sizes h and h/2, hen the overall F.G.E. will be reduced by a factor of about 2-N for the smaller step fizis
8. Show that Taylor's method fails to approximate the solution y(r) = 13/2 of the . V.P. ý' = f(r, y) = 1.5y!/3 with y(0) = O. Justify your answer. What difficulties were encountered
9. (a) Verify that the solution to the I.V.P. y' = y?, y (0) = 1 over the interval (0, 1) is 1(1) = 1/(1 - 1).
4. (b) Verify that the solution to the I.V.P. y' = 1 + y', y(0) = 1 over the interval [О, 1т/4) is y(t) = tan(t + T/4).
5. (c) Use the results of parts (a) and (b) to argue that the solution to the I.V.P. y' = {2 + y?, y(O) = 1 has a vertical asymptote between T/4 and 1. (Its location is neart = 0.96981.)
6. iO. Consider the 1. V.P. y' = 1 + y7, y (0) = 1.
7. (b) Evaluate the derivatives at t = O, and use them to find the first five terms in the Maclaurin expansion for tan(t).
8. (a) Find an expression for y 2) (f), J13) (1), and y (4) (r).

## Algorithms and Programs

- In Problems I through 5 solve the differential equations by Taylor's method of order N = 4.
- (a) Let h = 0.1 and do 20 steps with Program 9.3. Then let h = 0.05 and do 40 steps with Program 9.3.
- (b) Compare the exact solution y (2) with the two approximations in part (a).
- (c) Does the F.G.E. in part (a) behave as expected when h is halved?
- (d) Plot the two approximations and the exact solution on the same coordinate system. Hint. The output matrix T4 from Program 9.3 contains the x and y coordinates of the approximations. The command plot (T4 (:, 1), T4(: „2)) will produce a graph analogous to Figure 9.6.

<!-- formula-not-decoded -->

6. (a) Write a program to implement the Richardson improvement method discussed in Exercise 6.
2. (b) Use your program from part (a) to approximate y (0.8) for the I.V.P. y' = {'+ y?, y(0) = 1 over [0, 0.8]. The true solution at 1 = 0.8 is known to be y (0.8) = 5.8486168. Start with the step size h = 0.05. The program should terminate when the absolute value of the difference between two consecutive Richardson improvements is &lt; 10-6

7. (a) Modify Program 9.3 to carry out Taylor's method of order N= 3.

- Use your program from part (a) to solve the I.V.P. ý' = 1 + y, y(0) = 1uer 10, 0.8]. Find approximate solutions for the step sizes h = 0.05, 0.025, 0.0125, and 0.00625. Plot the four approximations on the same coordinate system.

## 9.5 Runge-Kutta Methods

The Taylor methods in the preceding section have the desirable feature that the E.G.E. is of order O(h"), and N can be chosen large so that this error is small. However, the shortcomings of the Taylor methods are the a priori determination of N and the com. putation of the higher derivatives, which can be very complicated. Each Runge-Kutta method is derived from an appropriate Taylor method in such a way that the E.G.E. Is of order O(hN). A trade-off is made to perform several function evaluations at each step and eliminate the necessity to compute the higher derivatives. These methods can be constructed for any order N. The Runge-Kutta method of order N = 4 is most popular It is a good choice for common purposes because it is quite accurate, stable, and easy

The fourth-order Runge-Kutta method (RK4) simulates the accuracy of the Taylor series method of order N = 4. The method is based on computing yk+ 1 as follows.

<!-- formula-not-decoded -->

where k1, k2, k3, and ka have the form

<!-- formula-not-decoded -->

By matching coefficients with those of the Taylor series method of order N = 4 so that the local truncation error is of order O(h5), Runge and Kutta were able to obtain the following system of equations:

<!-- image -->

The system involves 11 equations in 13 unknowns. Two additional conditions must be supplied to solve the system. The most useful choice is

<!-- formula-not-decoded -->

Then the solution for the remaining variables is

<!-- formula-not-decoded -->

"The values in (4) and (5) are substituted into (2) and (1) to obtain the formula for the standard Runge-Kutta method of order N = 4, which is stated as follows. Start With the initial point (to, yo) and generate the sequence of approximations using

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

## Discussion about the Method

The complete development of the equations in (7) is beyond the scope of this book and can be found in advanced texts, but we can get some insights. Consider the graph oi the solution curve y = y(1) over the first subinterval [to, ti]. The function values i!! (7) are approximations for slopes to this curve. Here fi is the slope at the left, f2 and f3 are two estimates for the slope in the middle, and fa is the slope at the right (sce Figure 9.9(a)). The next point (11, y1) is obtained by integrating the slope function

<!-- formula-not-decoded -->

If Simpson's rule is applied with step size h/2, the approximation to the integral in (8) is

where 11/2 is the midpoint of the interval. Three function values are needed; hence ne make the obvious choice f(to. y (to)) = fi and f(11, y(11)) = f4. For the value in thi middle we chose the average of f2 and f3:

<!-- formula-not-decoded -->

These values are substituted into (9), which is used in equation (8) to get yI:

<!-- formula-not-decoded -->

When this formula is simplified, it is seen to be equation (6) with k = O. The graph for the integral in (9) is shown in Figure 9.9(b).

<!-- image -->

<!-- image -->

(b) Integral approximation:

<!-- formula-not-decoded -->

Figure 9.9 The graphs y = y (t) and 2 = f(1, y(r)) in the discussion of the Funge-Kutta method of order N= 4.

## Step Size versus Error

The error term for Simpson's rule with step size h/2 is

<!-- formula-not-decoded -->

If the only error at each step is that given in (11), after M steps the accurnulated error for the RK4 method would be

<!-- formula-not-decoded -->

The next theorem states the relationship between F.G.E. and step size. It is used to give us an idea of how much computing effort must be done when using the RK4 method.

Theorem 9.7 (Precision of the Runge-Kutta Method). Assume that y(r) is the solution to the I.V.P. If y(t) e C[to, b] and ((ik, yk)L, is the sequence of approximations generated by the Runge-Kutta method of order 4, then

<!-- formula-not-decoded -->

In particular, the F.G.E. at the end of the interval will satisfy

<!-- formula-not-decoded -->

Examples 9.10 and 9.11 illustrate Theorem 9.7. If approximations art i'mputed using the step sizes h and h /2, we should have

<!-- formula-not-decoded -->

for the larger step size, and

<!-- formula-not-decoded -->

Hence the idea in Theorem 9.7 is that if the step size in the RK4 method is reduced by a factor of ș we can expect that the overall F.G.E. will be reduced by a factor of tr.

Example 9.10. Use the RK4 method to solve the I.V.P. y' = (1 - y)/2 on [0, 3] with y (O) = 1. Compare solutions for h = 1, 4. a, and y.

Table 9.8 gives the solution values at selected abscissas. For the step size h = 0.25. a sample calculation is

<!-- formula-not-decoded -->

Example 9.11. Compare the EG.E. when the RK4 method is used to solve y' = (1 - y) /2 over [0, 3} with y(0) = 1 using step sizes 1, 1, 4, and !.

Table 9.9 gives the EG.E. for the various step sizes and shows that the error in the approximation to y(3) decreases by about I when the step size is reduced by a factor of hit.

<!-- formula-not-decoded -->

A comparison of Examples 9.10 and 9.11 and Examples 9.8 and 9.9 shows what i. meant by the statement "The RK4 method simulates the Taylor series method of order

Table 9.8 Comparison of the RK4 Solutions with Different Step Sizes for y' = (1 - y)/2 over [0. 3] with y (0) = 1

|        | Yk        | Yk        | Yk        | Yk        |              |
|--------|-----------|-----------|-----------|-----------|--------------|
|        | h = 1     |           | h= $      |           | y (6x) Exact |
|        | 1.0       | 1.0       | 1.0       | 1.0       | 1.0          |
| 11.125 |           |           |           | 0.9432392 | 0.9432392    |
| 0.25   |           |           | 0.8974915 | 0.8974908 | 0.8974917    |
| 1).375 |           |           |           | 0.8620874 | 0.8620874    |
| 11.50  |           | 0.8364258 | 0.8364037 | 0.8364024 | 0.8364023    |
| 1.75   |           |           | 0.8118696 | 0.8118679 | 0.8118678    |
| 100    | 0.8203125 | 0.8196285 | 0.8195940 | 0.8195921 | 0.8195920    |
| 150    |           | 0.9171423 | 0.9171021 | 0.9170998 | 0.9170997    |
| :00    | 1.1045125 | 1.1036826 | 1.1036408 | 1.1036385 | 1.1036383    |
| 2.50   |           | 1.3595575 | 1.3595168 | 1.3595145 | 1.3595144    |
| 3.00   | 1.6701860 | 1.6694308 | 1.6693928 | 1.6693906 | 1.6693905    |

Table 9.9 Relation between Step Size and F.G.E. for the RK4 Solutions to y'= (t - y)/2 over [0, 3] with y(0) = 1

| Step size, h   |   Number of steps, M |   Approximation 10 y (3), УМ |   F.G.E. Error at 1 = 3, у (3) - УМ |   where C = -0.000614 |
|----------------|----------------------|------------------------------|-------------------------------------|-----------------------|
|                |                    3 |                      1.67019 |                          -0.0007955 |             -0.000614 |
|                |                    6 |                      1.66943 |                          -4.03e-05  |             -3.84e-05 |
|                |                   12 |                      1.66939 |                          -2.3e-06   |             -2.4e-06  |
|                |                   24 |                      1.66939 |                          -1e-07     |             -1e-07    |

N = 4." For these examples, the two methods generate identical solution sets | (ex. k)!

## Runge-Kutta Methods of Order N = 2

The second-order Runge-Kutta method (denoted RK2) simulates the accuracy of the

Taylor series method of order 2. Although this method is not as good to use as the RK4 method, its proof is easier to understand and illustrates the principles involved. To start, we write down the Taylor series formula for y (r + h):

<!-- formula-not-decoded -->

where Cr is a constant involving the third derivative of y(t) and the other terms in the series involve powers of hi for j&gt; 3.

The derivatives y'(t) and y'" (1) in equation (17) must be expressed in terms of f(1. y) and its partial derivatives. Recall that

<!-- formula-not-decoded -->

The chain rule for differentiating a function of two variables can be used to differentiate (18) with respect to t. and the result is

<!-- formula-not-decoded -->

Using (18), this can be written

<!-- formula-not-decoded -->

The derivatives (18) and (19) are substituled in (17) to give the Taylor expression for y(t + h):

<!-- formula-not-decoded -->

Now consider the Runge-Kutta method of order N = 2, which uses a linear com bination of two function values to express y (t + h):

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

Next the Taylor polynomial approximation for a function of two independent variables is used to expand f(1, y) (see the exercises). This gives the following representation for fi:

<!-- formula-not-decoded -->

where Cp involves the second-order partial derivatives of f(t, y). Then (23) is used in (21) to get the RK2 expression for y (t + h):

<!-- formula-not-decoded -->

A comparison of similar terms in equations (20) and (24) will produce the following conclusions:

<!-- formula-not-decoded -->

Hence, if we require that A, B, P, and O satisfy the relations

<!-- formula-not-decoded -->

then the RK2 method in (24) will have the same order of accuracy as the Taylor's method in (20).

Since there are only three equations in four unknowns, the system of equations (25) is underdetermined, and we are permitted to choose one of the coefficients. There are several special choices that have been studied in the literature; we mention two of them Case (i): Choose A = =. This choice leads to B = §, P = 1, and Q = 1. If equation (21) is written with these parameters, the formula is

<!-- formula-not-decoded -->

When this scheme is used to generate (ik, y)), the result is Heun's method. Case (ii): Choose A = O. This choice leads to B = 1, P = j, and Q = 4. If equation (21) is written with these parameters, the formula is

<!-- formula-not-decoded -->

When this scherne is used to generate | (ix. Yk), it is called the modified Euler-Cauchy method.

## Runge-Kutta-Fehlberg Method (RKF45)

One way to guarantee accuracy in the solution of an I.V.P. is to solve the problem tu ice using step sizes h and h/2 and compare answers at the mesh points corresponding 1o the larger step size. But this requires a significant amount of computation for the smaller step size and must be repeated if it is determined that the agreement is not good enough.

The Runge-Kutta-Fehlberg method (denoted RKF45) is one way to try to resolve this problem. It has a procedure to determine if the proper step size h is being used. Al each step, two different approximations for the solution are made and compared. If the two answers are in close agreement, the approximation is accepted. If the two answers do not agree to a specified accuracy, the step size is reduced. If the answers agree to more significant digits than required, the step size is increased.

Each step requires the use of the following six values:

<!-- formula-not-decoded -->

Then an approximation to the solution of the I.V.P. is made using a Runge-Kuna method of order 4:

<!-- formula-not-decoded -->

where the four function values fi. f3, f4, and fs are used. Notice that f2 is not used in formula (29). A better value for the solution is determined using a Runge-Kula method of order 5:

<!-- formula-not-decoded -->

The optimal step size sh can be determined by multiplying the scalar s times the current step size h. The scalar s is

<!-- formula-not-decoded -->

Table 9.10 RKF45 Solution to y' = 1 + y?, x(0) = 0

|                |                                              | RK45 approximation                                                                                            | True solution, y (1k) = can (th)                                                                   | Error У (1x) - Ук                                                                                                      |
|----------------|----------------------------------------------|---------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| - AM snor 9 10 | 0.0 0.2 0.4 0.6 0.8 1.0 1.1 1.2 1.3 1.35 1.4 | 0.0000000 0.2027100 0.4227933 0.6841376 1.0296434 1.5574398 1.9648085 2.5722408 3.6023295 4.4555714 5.7985045 | 0.0000000 0.2027100 0.4227931 0.6841368 1.0296386 11941977 2.5721516 3.6021024 4.4552218 5.7978837 | 0.0000000 0.0000000 -0.0000002 -0.0000008 -0.0000048 -0.0000321 -0.0000488 -0.0000892 -0.0002271 -0.0003496 -0.0006208 |

where Tol is the specified error control tolerance.

The derivation of formula (31) can be found in advanced books on numerical analysis. It is important to learn that a fixed step size is not the best strategy even though it would give a nicer appearing table of values. If values are needed that are not in the

## Example 9.12. Compare RKF45 and RK4 solutions to the I.V.P.

<!-- formula-not-decoded -->

An RKF45 program was used with the value Tol = 2 x 10-5 for the error control

<!-- formula-not-decoded -->

and the errors are

<!-- formula-not-decoded -->

for the RKF45 and RK4 methods, respectively. The RKF45 method has the smaller error.

Table 9.11 RK4 Solution to y' = 1 + y', y (0) = 0

|                                                         | RK4 approximation                                                                                                                                     | True solution, y(k) = tan(Ek)                                                                                                                | Error у(1k)- Ук                                                                                                                                 |
|---------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| 0.0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1.0 L.1 1.2 1.3 | 0.0000000 0.1003346 0.2027099 0.3093360 0.4227930 0.5463023 0.6841368 0.8422886 1.0296391 1.2601588 1.5574064 1.9647466 2.5720718 3.6015634 5.7919748 | 0.0000000 0. 1003347 0.2027100 0.3093362 0.4227932 0.5463025 0.6841368 0.8422884 1.0296386 1.2601582 1.5574077 1.9647597 2.5721516 3.6021024 | 0.0000000 D.0000001 0.0000001 0.0000002 0.0000002 0.0000002 0.0000000 - 0.0000002 -0.0000005 -0.0000006 0.0000013 0.0000131 0.0000798 0.0005390 |

Program 9.4 (Runge-Kutta Method of Order 4). To approximate the solution of the initial value problem y' = f(t, y) with y(a) = yo over [a, b) by using the formula

<!-- formula-not-decoded -->

```
function R=rk4(f, a, b, ya, M) Input - f is the function entered as a string 'f' % - a and b are the left and right end points % - ya is the initial condition y (a) % - M is the number of steps %Output - R=[T' Y'] where I is the vector of abscissas % and Y is the vector of ordinates h= (b-a) /M; I=zeros (1, M+1) ; Y=zeros(1,M+1) ; T=a: hib; У (1) =ya; for j=1:M k1=h*feval(f,T(j),X(j)); k2=h*feval (f,I(j) +b/2, Y(j) +k1/2); k3=h*feval(f,T(j)+h/2,Y(j)+½2/2) ; KA=h*Ieval (I, I (j) +4, Y(J) +k3);
```

```
Y(j+1)=Y(1)+(k1+2+K2+2+13+44)/6; R=[T' Y'];
```

e following program implements the Runge-Kutta-Fehlberg Method (RKF4 scribed in (28) through (3

Program 9.5 (Runge-Kutta-Feblberg Method (RKF45)). To approximate the solution of the initial value problem y'= f(r, y) with y(a) = yo over la, b} with an error control and step-size method.

```
function Rerkf45(1, a, b, ya,M, tol) %Input -I is the function entered as a string 'f' % - a and b are the left and right end points % - ya is the initial condition y(a) % - M is the number of steps % - tol is the tolerance %Output - R-[T' Y'] where I is the vector of abscissas and Y is the vector of ordinates Enter the coefficients necessary to calculate the %values in (28) and (29) 42=1/4;b2=1/4; a3=3/8;b3=3/32; c3=9/32; a4=12/13; 64-1932/2197; c4=-7200/2197;d4=7296/2197; a5=1; ЬБ=439/216; c5=-8; d5=3680/513; 5=-845/4104; a6=1/2; 66=-8/27;c6=2; d6=-3544/2565; e6=1859/4104; 16=-11/40; [1=1/360; 13=-128/4275; 14=-2197/75240; r5=1/50; 16=2/55;n1=25/216;n3=1408/2565;n4=2197/4104;n5=-1/5; big=1e15; h= (b-a) /M; hmin=h/64; hmax=64*h; max1=200; Y (1) =ya; I(1) =a; j=1: br=b-0.00001*abs(b); while (T(j) <b) if ((T(j) +h) >br) h=b-T (1) : end %Calculation of values in (28) and (29) k1=h*feval(f,T(j),Y(j)); y2=Y (j)+b2*k1;
```

```
if big<abs (y2) break, end k2=h*feval (f,T(j) ta2*h,y2) ; y3=Y (j)+b3*k1+c3*k2; if big<abs (y3) break, end k3=h*feval(f,T(j)+a3«h,y3); y4=Y (j)+b4*k1+c4*k2+d4*k3; if big<abs (y4) break, end k4=h*feval (f,Y (j)ta4«h, y4) ; y5=Y (j)+b5*k1+c5*k2+‹5*k3te5*k4; if big<abs (y5) break, end k5=h*feval (f,I(j)+a5«h, y5); y6=Y (j)+b6*k1+c6*k2+d6*k3+e6**4+f6*k5; if big<abs (y6) break, end k6=h*feval (f,Y(j)+a6«h,y6); err*abs (r1*k1+r3*k3+r4*k4+r5*k5+r6*k6); ynew=Y (j)+n1*k1+n3*k3+n4*k4+n5*k5; %Error and step size control if((err<tol)|(h<2*hmin)) Y (j+1)aynew; T(j+1) =b; else T(j+1)=T (j)+h; end j=j+1; end if (err==0) S=0; else g=0.84* (tol*h/err) ~ (0.25); end if ((s<0.75)&(h>2*hmin)) h=h/2; end if ((s>1.50)&(2*h<hmax)) ==2+h; end if((big<abs(Y(j)))|(max1==j)) , break, end M=j; if (b>T(i)) M=j+1; else M=i;
```

end

end

<!-- formula-not-decoded -->

## Exercises for Runge-Kutta Methods

- In Exercises 1 through 5, solve the differential equations by the Runge-Kutta method of order N = 4.
- (a) Let h = 0.2 and do two steps by hand calculation. Then let h = 0.1 and do four steps by hand calculation.
- (c) Does the F.G.E. in part (a) behave as expected when h is halved?
- (b) Compare the exact solution y (0.4) with the two approximations in part (a).

<!-- formula-not-decoded -->

6. Show that when the Runge-Kutta method of order N = 4 is used to solve the I.V.P. v' = f(t. y) over [a, b] with y(a) = 0 the result is

<!-- formula-not-decoded -->

where h= (6-a)/M, and ik=a+kh, and ix+1/2=a+ (k + ½)h, which is Simpson's approximation (with step size 1/2) for the definite integral of f(t) taken over the interval [a, b].

7. The Richardson improvement method discussed in Lemma 7.1 (Section 7.3) can be used in conjunction with the Runge-Kutta method. If the Runge-Kutta method of order N = 4 is used with step size h, we have

<!-- formula-not-decoded -->

If the Runge-Kutta method of order N = 4 is used with step size 2h, we have

<!-- formula-not-decoded -->

The terms involving Ch can be eliminated to obtain an improved approximation for y(b), and the result is

<!-- formula-not-decoded -->

This improvement scheme can be used with the values in Example 9.11 to obtain better approximations to y (3). Find the missing entries in the table below.

<!-- image -->

|         | (11631 - 22/15   |
|---------|------------------|
| 1.67019 |                  |
| 1.66943 |                  |
| 1.66939 |                  |
| 1.66939 |                  |

For Exercises 8 and 9, the Taylor polynomial of degree N = 2 for a function f(t, y) of triu variables t and y expanded about the point (a, b) is

<!-- formula-not-decoded -->

8. (a) Find the Taylor polynomial of degree N = 2 for f(1, y) = y/t expand..! about (1, 1).
2. (b) Find P2(1.05, I.1) and compare with f(1.05, 1.J).
3. (b) Find P2(0.04, 0.08) and compare with f (0.04, 0.08).
9. (a) Find the Taylor polynomial of degree N= 2 for f(8,y) = (1+1-y112 expanded about (0. 0).

## Algorithms and Programs

In Problems I through 5, solve the differential equations by the Runge-Kutta method of order N = 4.

- (a) Let h = 0.1 and do 20 steps with Program 9.4. Then let h = 0.05 and do 40 steps. with Program 9.4.
- (b) Compare the exact solution y (2) with the two approximations in part (a).
- (d) Plot the two approximations and the exact solution on the same coordinate system. Hint. The output matrix R from Program 9.4 contains the x and y coordinates of the approximations. The command plot (R(:, 1), R(: "2)) will produce a graph analogous to Figure 9.6.
- (c) Does the F.G.E. in part (a) behave as expected when h is halved?
- 1J=1-ywith y(0)=1, y(1) =-e'+12-21+2

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

In Problems 6 and 7, solve the differential equations by the Runge-Kutta-Fehiberg method.

- (b) Compare the exact solution y(b) with the approximation.
- (a) Use Program 9.5 with initial step size h = 0.1 and tol = 10-7.
- (c) Plot the approximation and the exact solution on the same coordinate system.
8. In a chemical reaction, one molecule of A combines with one molecule of B to form one molecule of the chemical C. It is found that the concentration y (t) of C at time t is the solution to the IVP

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

where k is a positive constant and a and b are the initial concentrations of A and B, respectively. Suppose that k = 0.01, a = 70 millimoles/liter, and b = 50 millimoles/liter. Use the Runge-Kutta method of order N = 4 with h = 0.5 to fin the solution over 10, 201. Remark. You can compare Our computer so lion with the

9. 4) sing ay the oliving id gale problem, make a cable of values of the function

<!-- formula-not-decoded -->

| S(x)                    |
|-------------------------|
| 0.0 0.5                 |
| 0.6914625 1.5 058413425 |
| 1.5 &#124; 0.9331928    |
| 2.0 0.9772499           |
| 2.5 0.9937903           |
| 3.0. 0.9986501          |

10. (a) Write a program to implement the Richardson improvement method discussed in Exercise 7.
2. (b) Use your program from part (a) to approximate y (0.8) for the I.V.P. y' = 13 +y? v(O) = 1 over [0, 0.8]. The true solution at t = 0.8 is known to be y(0.8) =

5.8486168. Start with the step size h = 0.05. The program should terminate provenes value of the diference been two consecutive Richardson

## 11. Consider the first-order integro-ordinary differential equation:

<!-- formula-not-decoded -->

- (a) Use the Runge-Kutta method of order 4 with h = 0.2, and y (0) = 250 over the interval [0, 20], and the trapezoidal rule to find an approximate solution to th equation (see Problem 10 in the Algorithms and Programs in Section 9.2).
- (b) Repeat part (a) using the initial values y(0) = 200 and y(0) = 300.
- (c) Plot the approximate solutions from parts (a) and (b) on the same coordinate system.

## 9.6 Predictor-Corrector Methods

The methods of Euler, Heun, Taylor, and Runge-Kutta are called single-step methuds because they use only the information from one previous point to compute the suicessive point; that is, only the initial point (to, yo) is used to compute (11, yl) and. in general, yk is needed to compute yk+1. After several points have been found. it is feasible to use several prior points in the calculation. For illustration, we develop the Adams-Bashforth four-step method, which requires yk-3, y/-2, Yk-1, and ye in the calculation of yk+1. This method is not self-starting; four initial points (to, )..+. (11. VI), (12, yz), and (13, Y3) must be given in advance in order to generate the point((1к. Ук) : k ≥ 4).

A desirable feature of a multistep method is that the local truncation error (L.T.I:)| can be determined and a correction term can be included, which improves the accurat! of the answer at each step. Also, it is possible to determine if the step size is smil enough to obtain an accurate value for yk+1, yet large enough so that unnecessary and time-consuring calculations are eliminated. Using the combinations of a predictor and corrector requires only two function evaluations of f(1, y) per step

## The Adams-Bashforth-Moulton Method

The Adams-Bashforth-Moulton predictor-corrector method is a multistep metind Jerived from the fundamental theorem of calculus:

<!-- formula-not-decoded -->

Figure 9.10 Integration over [sk: i - l in the Adams-Bashforth method.

<!-- image -->

The predictor uses the Lagrange polynomial approximation for f (t, y(r)) based on the points (ix-3, Jk-3), (ix-2, Jk-2), (tk-1, Jk-1), and (ik, Jk). It is integrated over the interval (1k, tk+1] in (1). This process produces the Adams-Bashforth predictor:

<!-- formula-not-decoded -->

The corrector is developed similarly. The value Pk+1 just computed can now be used. A second Lagrange polynomial for f(t, y(t)) is constructed, which is based on the points (ix-2, fx-2), (tk-l. fk-1), (Ik, fk), and the new point (ix+1, fk+1) (ik+1, f (ik+1, Pk+1)). This polynomial is then integrated over It, ik+ 1] producing the Adams-Moulton corrector:

<!-- formula-not-decoded -->

Figure 9.10 shows the nodes for the Lagrange polynomials that are used in developing formulas (2) and (3), respectively.

## Error Estimation and Correction

The error terms for the numerical integration formulas used to obtain both the predictor and corrector are of the order O (h5). The L.T.E. for formulas (2) and (3) are

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Suppose that h is small and y (5) (f) is nearly constant over the interval; then the terms involving the fifth derivative in (4) and (5) can be eliminated, and the result is

<!-- formula-not-decoded -->

Figure 9.11 Reduction of the step size to h/2 in an adaptive method.

<!-- image -->

The importance of the predictor-corrector method should now be evident. Fo mula (6) gives an approximate error estimate based on the two computed values prand yk+1 and does not use y (5) (r).

## Practical Considerations

he corrector (3) used the approximation fk+] ; he Sine 3k. is the nestination (k) i could be used in the coaleular a to generate a new approximation for fx+), which in turn will generate a new value for yk +). However, when this iteration on the corrector is continued, it will converge to a fixed point of (3) rather than the differential equation. It is more efficient to reduci

Formula (6) can be used to determine when to change the step size. Although elaborate methods are available, we show how to reduce the step size to h/2 or increase it 1o 2h. Let RelErr = 5 × 10-6 be our relative error criterion, and let Small = 10-5

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

When the predicted and corrected values do not agree to five significant digits, then (7) reduces the step size. If they agree to seven or more significant digits, then (8) increases the step size. Fine-tuning of these parameters should be made to suit your particular computer.

The interpolation formulas needed to obtain the new starting values for the step

Reducing the step size required four new starting values. Interpolation of f (t, y (z)) with a fourth-degree polynomial is used to supply the missing values that bisect the intervals (fk-2.Ik- 1k- ] and (k). (x). The four mesh points ik-3/2-ix-1, ik-1/2, and ix used in the successive calculations are shown in Figure 9.11.

<!-- formula-not-decoded -->

ncreasing the step size is an easier task. Seven prior points are needed to doubl he step size. The four new points are obtained by omitting every second one, as showa in Figure 9.12.

Figure 9.12 Increasing the step size to 2h in an adaptive method.

<!-- image -->

## Milne-Simpson Method

Another popular predictor-corrector scheme is known as the Milne-Simpson method. Its predictor is based on integration of f (1, y(r)) over the interval [ix -3. Ik+ il:

<!-- formula-not-decoded -->

The predictor uses the Lagrange polynomial approximation for f(i, y(r)) based on the points (ik-3, Jk-3), (ik-3, Fk-2), (ik-l, fk-1), and (1k. Jk). It is integrated over the interval [*k-3, [k+ 1]. This produces the Milne predictor:

<!-- formula-not-decoded -->

The corrector is developed similarly. The value px+) can now be used. A second Lagrange polynomial for f(t, y(t)) is constructed, which is based on the points (ik-1, fix-1), (Ix, fk), and the new point(th+1. Sk+1) = (ix+1. f(1k+1, pk+1)). The polynomial is integrated over [ix-1, ik + i], and the result is the familiar Simpson's rule:

<!-- formula-not-decoded -->

## Error Estimation and Correction

The error terms for the numerical integration formulas used to obtain both the predictor and corrector are of the order O(h3). The L.T.E. for the formulas in (11) and (12) are

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Suppose that h is small enough so that y(5) (1) is nearly constant over the interval [tk-3, Ik+1]. Then the terns involving the fifth derivative can be eliminated in (13) and (14) and the result is

<!-- formula-not-decoded -->

somputed values px+ 1 and yk+: and does not use y Formula (15) gives an error estimes forse predicto chale shade rae the

predicted value. Under the assumption that the difference between the predicted and corrected values at each step changes slowly, we can substitute pk and yx for pk+1 and yk+, in (15) and get the following modifier:

<!-- formula-not-decoded -->

This modified value is used in place of pk+1 in the correction step, and equation (12) becomes

<!-- formula-not-decoded -->

Therefore, the improved (modified) Milne-Simpson method is

<!-- formula-not-decoded -->

Hamming's method is another important method. We shall omit its derivation, but furnish a program at the end of the section. As a final precaution we mention that all the predictor-corrector methods have stability problems. Stability is an advanced topic and the serious reader should research this subject.

Example 9.13. Use the Adams-Bashforth-Moulton, Milne-Simpson, and Hamming methods with h = and compute approximations for the solution of the I.V.P.

<!-- formula-not-decoded -->

A Runge-Kutta method was used to obtain the starting values

<!-- formula-not-decoded -->

Then a computer implementation of Programs 9.6 through 9.8 produced the values in Table 9.12. The error for each entry in the table is given as a multiple of 10-8. In all entries there are at least six digis of accuracy. In this exampic, the best answers were produced by Hamming's method.

Table 9.12 Comparison of the Adams-Bashforth-Moulton, Milne-Simpson, and Hamming Methods for Solving y' = (1 - 3)/2, y (0) = 1

|       |   Adams- Bashforth- Moulton | Error   |   Milne- Simpson | Error   |   Hamming's method | Error   |
|-------|-----------------------------|---------|------------------|---------|--------------------|---------|
| 0.0   |                    1        | 0E -8   |         1        | 0E -8   |           1        | 0E -8   |
| 0.5   |                    0.836402 | 8E - 8  |         0.836402 | 4E - 8  |           0.836402 | 1E -8   |
| 0.625 |                    0.819847 | 16E-8   |         0.819847 | 2E -8   |           0.819847 | 1E -8   |
| 0.75  |                    0.811868 | 22E -8  |         0.811868 | 6E - 8  |           0.811868 | 1E -8   |
| 0.875 |                    0.811945 | 28E-8   |         0.811946 | 3E - 8  |           0.811946 | 0E -8   |
| 1.0   |                    0.819592 | 32E -8  |         0.819592 | 8E -8   |           0.819592 | 0E -8   |
| 1.5   |                    0.917099 | 46E -8  |         0.9171   | 9E -8   |           0.9171   | -1E -8  |
| 20    |                    1.10364  | 51E -8  |         1.10364  | 10E - 8 |           1.10364  | -2E - 8 |
| 25    |                    1.35951  | 52E -8  |         1.35951  | 10E- 8  |           1.35951  | -2F - 8 |
| 2.625 |                    1.43244  | 52E -8  |         1.43244  | 6Е- 8   |           1.43244  | -2E -8  |
| 2.75  |                    1.50852  | 52E -8  |         1.50852  | 10E - 8 |           1.50852  | -2E -8  |
| 2-355 |                    1.58756  | 51E-8   |         1.58756  | 6Е - 8  |           1.58756  | -2E-8   |
| 3.0   |                    1.66939  | 50E -8  |         1.66939  | 10E -8  |           1.66939  | -2E - 8 |

## The Right Step

Our selection of methods has a purposeL first, their development is easy enough for a first course; second, more advanced methods have a similar development; third, most undergraduate problems can be solved by one of these methods. However, when a predictor-corrector method is used to solve the I.V.P. y' = f(t, y), where y(to) = vo. over a large interval, difficulties sometimes occur.

If fy(l, y) &lt; O and the step size is too large, a predictor-corrector method might be unstable. As a rule of thumb, stability exists when a small error is propagated as a decreasing error, and instability exists when a small error is propagated as an increasing error. When too large a step size is used qver a large interval, instability will result and is sometimes manifest by oscillations in the computed solution. They can be attenuated by changing to a smaller step size. Formulas (7) through (9) suggest how to modify the algorithm(s). When step-size control is included, the following error estimate(s) should be used:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

that the step size h for the methods must satisfy the following conditions:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

The notation « in (22) through (24) means "much smaller than." The next example shows that more stringent inequalities should be used:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Inequality (27) is found in advanced books on numerical analysis. The other two inequalities seem appropriate for the example.

Example 9.14. Use the Adams-Bashforth-Moulton, Milne-Simpson, and Hamming methods and compute approximations for the solution of

<!-- formula-not-decoded -->

All three methods are of the order O(h*), When N = 120 steps was used for all thre rethods, the maximum error for each method occurred at a different piace

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

At the right end points : = 10, the error was

$$y(10) - Y120 = 0.00000000 (Adams-Bashforth-Moulton), y(10) - Y120 ~ 0.00001015 (Milne-Simpson), y(10) - Y120 = 0.00000000 (Hamming).$$

Both the Adams-Bashforth-Moulton and Hamming methods gave approximate solution with eight digits of accuracy at the right end point.

<!-- image -->

It is instructive to see that if the step size is too large the computed solution oscillates about the true solution. Figure 9.13 illustrates this phenomenon. The small number of steps was determined experimentally so that the oscillations was about the same magnitude. The large number of steps required to attenuate the oscillations were commands in the MATLAB command window will produce appropriate input vec-

<!-- image -->

Figure 9.13 (c) Hamming's solution 10ý' = 30 - 5y with N ' = 50 steps produces oscillation. It is stabilized when N = 70 because h = 10/70 = 0.1428 = 0.138 = 0.69/5 = 0.69/Ify (r,y)l.

```
tors T and Y. >I=zeros (1,25); ›y=zeros (1,25); >>T=0:1/8:3; >Y (1:4) = [1 0. 94323919 0.89749071 0. 86208736] ;
```

Program 9.6 (Adams-Bashforth-Moulton Method). To approximate the solution! or the trial value probiem y' a fl, y) with y(a) = yo over la, b) by using the

<!-- formula-not-decoded -->

and the corrector

<!-- formula-not-decoded -->

## function A=abm (f,I, Y)

```
%Input - f is the function entered as a string 'f' % - T is the vector of abscissas % - Y is the vector of ordinates /Remark. The first four coordinates of I and Y must have starting values obtained with RK4 %Dutput - A= [T'› Y'] where T is the vector of abscissas and Y is the vector of ordinates n=length (T);
```

```
if 155, break, exd; F=zeros (1,4) ; F=feval (f, I(1:4), Y (1:4)) ; h=T (2) - T(1) ; for k=4:I-1 /Predictor p=Y(k) + (h/24)* (F*[-9 37 -59 55]'); T(k+1)=T (1)+h*k; F= [F (2) F(3) F(4) feval (f, T(k+1),p)] ; %Corrector Y(k+1)=Y(k)+(h/24)*(F*[1 -5 19 9]'); F(4) = feval (I, I(k+1), Y(k+1)) ; end A= [T› Y'];
```

Program 9.7 (Milne-Simpson Method). To approximate the solution of the initi alue problem y' = f (1, y) with y (a) = yo over [a, b] by using the predicto

<!-- formula-not-decoded -->

and the corrector

```
function Mamilne(f,T,Y) Input - f is the function entered as a string 'f % - I is the vector of abscissas - Y is the vector of ordinates %Remark. The first four coordinates of T and Y must *output - Ma 7 ta whereat is obtained or of absciasas and y is the vector of ordinates n=1 ength (T) ; If n<5, break, end; F=zeros (1,4) ; F=feval (f,I(1:4),Y(1:4)) ; h=T (2) -T(1) ; pold=0; yold=0;
```

```
%Modifier pmod=pnew+28*(yold-pold)/29; T(k+1)=T (1)+h*k; F= [F (2) F(3) F(4) feval(f, I(k+1), pmod)] ; %Corrector Y (k+1)=Y(K-1)+(h/3)*(F(2:4) *[1 4 1J'); pold=pnew; yold=Y (k+1); F (4) = feval (f, I(k+1), Y(k+1)) ; end M=[T' Y'];
```

<!-- formula-not-decoded -->

```
F=[F (2) F(3) F(4) Leval (I, T(k+1) , pmod)] ; %Corrector cnew= (9*Y (k)-Y(k-2)+3*2*(F(2:4)*[-1 2 1]'))/8; Y (k+1)=cnew+9* (prew-cnew) /121; pold=prew; cold-cnew; F(4)=feval(f,I(k+1), Y(k+1)) ; end #=[T' Y'];
```

## Exercises for Predictor-Corrector Methods

```
1y=-y,y(0)=1over (0.5. y(1) =-e+12-21+2 y (0.05) = 0.95127058 y(0.10) = 0.90516258 y (0.15) = 0.86179202 2y=y+31-1,y0=10ver 10,51. y(1) = 2é+12-1-1 y (0.05) = 1.0550422 y(0.10) = 1.1203418 y(0.15) = 1.1961685 3.=-/y,y(1)=1over(1.1.47. y(8) = (2-12)112 y (1.05) = 0.94736477 y(1.10) = 0.88881944 Y(1.15) = 0.82310388
```

In Exercises 4 through 6, use the Milne-Simpson method, the three starting values y1, y2. · the L a thate sir so eins to cac elate by hand the next two values yu and ys for

```
4. Y'=e™' - y, y (0) = 1 over [0, 5], y (t) = 1e 'tem: y (0.05) = 0.99879090 y(0.10) = 0.99532116 y(0.15) = 0.98981417 5. y'= 21y?, y(0) = 1 over [0, 0.95]. y(t) = 1/(1 - 13) y (0.05) = 1.0025063 y (0.10) = 1.0101010 y(0.15) = 1.0230179
```

<!-- formula-not-decoded -->

In Exercises 7 through 9, use the Hamming method, the three starting values yj. 1g, and y3, and the step size h = 0.05 to calculate by hand the next two values ya and is for the I. V.P. Compare your solution with the exact solution y (t).

7. y' = 2y - y', y(0) = 1 over [0, 5], y (t) = 1 + tanh(t) y (0.05) = 1.0499584 y(0.10) = 1.0996680 y(0.15) = 1.1488850

8. y' = (1 - y?)1/2, y(0) = 0 over (0, 1.55], y(t) = sin(t) y(0.05) = 0.049979169 y(0.10) = 0.099833417 y(0.15) = 0.14943813

9. y' = y' sin(t), y(0) = 1 over [0, 1.55], y (t) = sec(1)

- y(0.05) = 1.0012513 y (0.10) = 1.0050209 y(0.15) = 1.0113564

## Algorithms and Programs

1. (a) Use Program 9.6 to solve the differential equations in Exercises 1 through 3.
2. (b) Plot your approximation and the exact solution on the same coordinate system.
2. (a) Use Program 9.7 to solve the differential equations in Exercises 4 through 6.
4. (b) Plot your approximation and the exact solution on the same coordinate system?.
3. (a) Use Program 9.8 to solve the differential equations in Exercises 7 through 9.
4. Produce a graph analogous to Figure 9.13 by using Program 9.6 with N= 37 and N = 65 to solve the I.V.P.
7. (b) Plot your approximation and the exact solution on the same coordinate syster!.

<!-- formula-not-decoded -->

5. For the I.V.P. y' = 45 - 9y, y(1) = 0 over [1, 20]:
2. (a) Use inequality (22) to determine for which step sizes the Adams-Bashforth Moulton method might be unstable.
3. (b) Based on your results from part (a) select step sizes hs and hu for which the Adams-Bashforth-Moulton method should be stable and unstable, respectivel Use a Runge-Kutta method to generate three starting values yi, y2, and ys tor each of the step sizes.
4. (c) Use Program 9.6 to generate two approximations, one for each step size, to the I.V.P.
- d) Use your results from part (c) to produce a graph analogous to Figure 9.13. Yor nay find it necessary to experiment with several sets of step sizes

## 9.7 Systems of Differential Equations

This section is an introduction to systems of differential equations. To illustrate the concepts, we consider the ihitial value problem

<!-- formula-not-decoded -->

A solution to (1) is a pair of differentiable functions x and y (r) with the property that when t, x (t), and y(t) are substituted in f (1, x, y) and g(i, x, y), the result is equal to the derivative x'(f) and y'(1), respectively; that is

<!-- formula-not-decoded -->

For example, consider the system of differential equations

<!-- formula-not-decoded -->

The solution to the I.V.P. (3) is

<!-- formula-not-decoded -->

This is verified by directly substituting (f) and y (r) into the right-hand side of (3), computing the derivatives of (4), and substituting them in the left side of (3) to get

<!-- formula-not-decoded -->

## Numerical Solutions

A numerical solution to (1) over the interval a 5r 1 b is found by considering the differentials

<!-- formula-not-decoded -->

Euler's method for solving the system is easy to formulate. The different Ix+1 - ik. dx =Xk+1-X, and dy = yk+1 - Yk are substituted into (5) to ge

<!-- formula-not-decoded -->

The interval is divided into M subintervals of width h = (b - a)/M, and the mesh points are ik+1 = ik + h. This is used in (6) to get the recursive formulas for Euler': method:

<!-- formula-not-decoded -->

A higher-order method should be used to achieve a reasonable amount of accura.! For example, the Runge-Kutta formulas of order 4 are

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

Example 9.15. Use the Runge-Kutta method given in (8) and compute the numerical solution to (3) over the interval [0.0, 0.2] using ten subintervals and the step size h = 0.02. For the first point we have ty = 0.02 and the intermediate calculations required to

mith the tria Vale Vajbe x(0) and ind = +2y. y(8) = 3x + 24

|    |   0.00 |   6.00000000 |   4.00000000 |
|----|--------|--------------|--------------|
|    |   0.02 |      6.29355 |      4.53932 |
| 2  |   0.04 |      6.61562 |      5.11949 |
| 3  |   0.06 |      6.96853 |      5.74397 |
| 4  |   0.08 |      7.35474 |      6.41653 |
| 5  |   0.1  |      7.77697 |      7.14127 |
|    |   0.12 |      8.23814 |      7.9226  |
|    |   0.14 |      8.74141 |      8.76532 |
| 8  |   0.16 |      9.29021 |      9.6746  |
| 9  |   0.18 |      9.88827 |     10.6561  |
| 10 |   0.2  |     10.5396  |     11.7158  |

compute xy and ys are

<!-- formula-not-decoded -->

These values are used in the final computation:

<!-- formula-not-decoded -->

The calculations are summarized in Table 9.13.

The numerical solutions contain a certain amount of error at each step. For the example above, the error grows, and at the right end point t = 0.2 it reaches its maxi-

<!-- formula-not-decoded -->

## Higher-order Differential Equations

Higher-order differential equations involve the higher derivatives *'(t), X''' (1), and so on. They arise in mathematical models for problems in physics and engineering. For example,

<!-- formula-not-decoded -->

represents a mechanical system in which a spring with spring constant k restores a displaced mass m. Damping is assumed to be proportional to the velocity, and the function g(t) is an external force. It is often the case that the position x (to) and velocity

By solving for the second derivative, we can write a second-order initial value

<!-- formula-not-decoded -->

The second-order differential equation can be reformulated as a system of two firstorder equations if we use the substitution

<!-- formula-not-decoded -->

Then x" (r) = y'(r) and the differential equation in (9) becomes a system:

<!-- formula-not-decoded -->

A numerical procedure such as the Runge-Kutta method can be used to solve (11) and will generate two sequences (xx) and (yx). The first sequence is the numerical solution to (9). The next example can be interpreted as damped harmonic motion.

Table 9.14 Runge-Kutta Solution to x" (1) + 4x'(1) + 5x (1) = 0 with the Initial Conditions + (0) = 3 and x'(0) = - 5

| ~ -o   |              |      x (1k) |
|--------|--------------|-------------|
| 0.0    | 3.00000000   |  3          |
| 0.1    | 2.52564583   |  2.52566    |
| 0.2    | 2.10402783   |  2.10405    |
| 0.3    | 1.73506269   |  1.73508    |
| 0.4    | 1.41653369   |  1.41656    |
| 5 0.5  | 1.14488509   |  1.1449     |
| 10 1.0 | 0.33324302   |  0.333247   |
| 20 2.0 | -D.00620684  | -0.00621162 |
| 30 3.0 | -0.00701079  | -0.00701204 |
| 40 4.0 | -0.00091163  | -0.0009117  |
| 48 4.8 | - 0.00004972 | -4.969e-05  |
| 49 4.9 | -0.00002348  | -2.345e-05  |
| 50 5.0 | -0.00000493  | -4.9e-06    |

Example 9.16. Consider the second-order initial value problem

<!-- formula-not-decoded -->

- (a) Write down the equivalent system of two first-order equations.
- (b) Use the Runge-Kutta method to solve the reformulated problem over [0, 5] using M = 50 subintervals of width h = 0.1.
- (c) Compare the numerical solution with the true solution:

<!-- formula-not-decoded -->

The differential equation has the form

<!-- formula-not-decoded -->

I ring the substitution in (10), we get the reformulated problem;

<!-- formula-not-decoded -->

Samples of the numerical computations are given in Table 9.14. The values (yk) are extraneous and are not included. Instead, the true solution values (x (x)) are included for comparison.

## Exercises for Systems of Differential Equations

In Exercises 1 through 4, use h = 0.05 and

- (a) Euler's method (7) by hand to find (x1, yI) and (x2, y2).
- (b) the Runge-Kutta method (8) by hand to find (x1, yI).
1. Solve the system x' = 2x +3y, y' = 2x + y with the initial condition x (0) = -2.7 and y (0) = 2.8 over the interval 0 ≤ 1 ≤ 1.0 using the step size h = 0.05. The polygonal path formed by the solution set is given in Figure 9.14 and can be compared with the analytic solution:

<!-- formula-not-decoded -->

2. Solve the system x' = 3x - y, y' = 4x - y with the initial condition + (0) = 0.2 and y (0) = 0.5 over the interval 0 ≤ 1 ≤ 2 using the step size h = 0.05. The polygonal path formed by the solution set is given in Figure 9.15 and can be compared with the analytic solution:

<!-- formula-not-decoded -->

3. Solve the system x' = x - 4y, y' = x + y with the initial condition x(0) = 2 and y(0) = 3 over the interval O ≤ 1 ≤ 2 using the step size h = 0.05. The polygona! path formed by the solution set is given in Figure 9.16 and can be compared with the analytic solution:

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

<!-- image -->

Figure 9.14 The solution to the systemx = 2x + 3y and y' = 2x + y over [0.0. 1.0].

<!-- image -->

Figure 9,15 The solution to the sy. tem x' = 3x - y and y' = 4x — y ovir [0.0, 2.0].

4. Solve the system x' = y - 4x, y' = x + y with the initial condition x (0) = 1 and y(0) = 1 over the interval 0 ≤ t ≤ 1.2 using the step size h = 0.05. The polygonal path formed by the solution set is given in Figure 9.17 and can be compared with the analytic solution:

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

## In Exercises 5 through 8:

- (a) Verify that the function x (f) is the solution.
- (b) Reformulate the second-order differential equation as a system of two first-order equations.
- (c) Use h = 0.1 and Euler's method by hand to find xy and x2.
- (d) Use h = 1.05 and the Runge-Kutta method by hand to find x1.
5. 2x"(1) - 5x'(1) - 3x (1) = 45e2 with x(0) = 2 and x'(0) = 1 +(1)=46-112+7631-962
6. x" (1) + 6x'(t) + 9x (1) = 0 with x (0) = 4 and x'(0) = -4 x(1) = 40-31 + 81e -31
7. x" (1) + x (1) = 6 cos(t) with x (0) = 2 and x'(0) = 3 * (t) = 2 cos(r) + 3 sin(t) + 3t sin(t)
8. x" (1) + 3x'(t) = 12 with x (0) = 5 and x' (0) = 1 x(t) = 4+ 4t+e-31

Figure 9.16 The solution to the system x' = x - 4y and y' = * + y over [0.0, 2.0].

<!-- image -->

: 4-

Figure 9.17 The solution to the system x' = y - Ax and y' = * + y over [0.0, 1.2].

<!-- image -->

## Algorithms and Programs

- I. Write a program to solve a system of equations by the Runge -Kutta method of order N = 4 (8).

In Problems 2 through 5, use your computer implementation of the Runge-Kutta method for systems to solve each system using the step size h = 0.05. Plot your approximation and the analytic solution on the same coordinate system.

- 2x'= 2x + 3y, y'= 2x +y, with x (0) = -2.7, y (0) = 2.8 over 0 ≤ 1 ≤ 1.0 x(1) =-se

<!-- formula-not-decoded -->

## In Problems 6 through 9:

- (a) Reformulate the second-order differential equation as a system of two first-order equations.
- b) Use your computer implementation of the Runge-Kutta method for systems to solv ach system over the interval [0, 2] with the step size h = 0.05
- (c) Plot your approximation and the analytic solution on the same coordinate system.
6. 2x" (1) - 5x'(t) - 3x (1) = 45e21 with x (0) = 2 and x'(0) = 1 x(1) =40-112+7231-9221
7. x" (1) + Gx' (1) + 9x (1) = 0 with x (0) = 4 and x'(0) = -4 x (1) = 4e-31 + 81e -31
8. r" (1) + x(t) = 6cos(r) with x (0) = 2 and x'(0) = 3 x (t) = 2 cos(r) + 3 sin(i) + 3r sin(t)
9. *" (1) + 3x'(1) = 12 with x (0) = 5 and x'(0) = 1 x (1) = 4+ 4t+ e-31

In Problems 10 through 19, use your computer implementation of the Runge-Kutta method of order N = 4 to solve the given differential equation or system of equations. Plot each approximation.

10. A certain resonant spring system with a periodic forcing function is modeled by

<!-- formula-not-decoded -->

Use the Runge-Kutta method to solve the differential equation over the interval 10, 2] using M = 40 steps and h = 0.05.

11. The mathematical model of a certain RL electrical circuit is

<!-- formula-not-decoded -->

with Q(0) = 0 and Ø'(0) = 0. Use the Runge-Kutta method to solve the differential equation over the interval [0, 2] using M = 40 steps and h = 0.05. Remark. I (1) = e'(1) is the current at time

2. At time 1, a pendulum makes an angle x (1) with the vertical axis. Assuming that ther s no friction, the equation of motion i

<!-- formula-not-decoded -->

where m is the mass and / is the length of the string. Use the Runge-Kutta method to solve the differential equation over the interval [0, 2] using M = 40 steps and h = 0.05 if g = 32 ft/sec? and

- (a) I = 3.2 ft and x (0) = 0.3 and x'(0) = 0.
- (b) I = 0.8 ft and x (0) = 0.3 and x' (0) = 0.
3. Predator-prey model. An example of a system of nonlinear differential equation s the predator-prey problem. Let x(t) and y(r) denote the population of rabbits an foxes, respectively, at time t. The predator-prey model asserts that (r) and y(r)

<!-- formula-not-decoded -->

A typical computer simulation might use the coefficients

<!-- formula-not-decoded -->

Use the Runge-Kutta method to solve the system of differential equations over the interval [0, 5] using M = 50 steps and h = 0.2 if

- (b) x (0) = 5000 rabbits andy (0) = 100 foxes.
- (a) x (0) = 3000 rabbits and y(0) = 120 foxes.
- formed by the solution set is one of the curves shown in Figure 9.18.
15. Solver=-3x- 2y-2xy, y'= 2x-y+2y3 with x (0) = 0.8 and y(0) = 0.6 over [0, 4] using h = 0.1. For this system, the origin is classified as a spiral point that is asymptotically stable. The polygonal path formed by the solution set is one of the curves shown in Figure 9.19.
15. Solve x' = y? -x?, y'= 2xy with x (0) = 2.0 and y(0) = 0.1 over [0.0, 1.5] using h = 0.05. For this svstem. there is an unstable saddle point at the origin. The lygonal path formed by the solution set is one of the curves shown in Figure 9.20

<!-- image -->

Figure 9.18 Solutions to the system t'="- xy and y'=-y + xy.

<!-- image -->

Figure 9.20 Solutions to the system x=y? -x'and y'= 2xy.

Figure 9.19 Solutions to the system x'=-3x-2y-2xy? and y' = 2x y + 2y3.

<!-- image -->

Figure 9.21 Solutions to the system *'= 1 - y and y' = x3 - y?

<!-- image -->

17. Solve x' = 1 - y. y = x' - y? with x (0) = -1.2 and y (0) = 0.0 over [0, 5] using h = 0.1. The point (1, 1) is a spiral point that is asymptotically stable, and the point (- 1. I) is an unstable saddle point. The polygonal path formed by the solution set is one of the curves shown in Figure 9.21.
18. Solve x' = x3 - 2xy?, y = 2x'y - y" with x (0) = 1.0 and y(0) = 0.2 over 0. 2] using h = 0.025. This system has an unstable critical point at the origin. The polygonal path formed by the solution set is one of the curves shown in Figure 9.22.
19. Solve x' = x2 \_ y', y' = 2xy with x (0) = 2.0 and y(D) = 0.6 over [0.0, 1.6] using h = 0.02. The origin is an unstable critical point. The polygonal path formed by the solution set is one of the curves shown in Figure 9.23.

Figure 9.22 Solutions to

<!-- image -->

Figure 9.23 Solutions to the system *'=x? - y'and y' = 2xy.

<!-- image -->

## 9.8 Boundary Value Problems

Another type of differential equation has the form

<!-- formula-not-decoded -->

with the boundary conditions

<!-- formula-not-decoded -->

## This is called a boundary value problem.

The conditions that guarantee that a solution to (1) exists should be checked before any numerical scheme is applied; otherwise, a list of meaningless output may be generated. The general conditions are stated in the following theorem.

Theorem 9.8 (Boundary Value Problem). Assume that f (t, x, y) is continuous on the region R = {(t, x, y) : a =1 = b, -00 &lt; x &lt; 00, -00 &lt; y &lt; 00) and that af/ax = fx(1,x, y) and af/dy = fy(1, x, y) are continuous on R. If there exists a constant M &gt; 0 for which fx and fy satisfy

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## then the boundary value problem

<!-- formula-not-decoded -->

has a unique solution x = x(t) for a &lt; 1 &lt; b.

The notation y = x'(t) has been used to distinguish the third variable of the funttion f(1, x, r'). Finally, the special case of linear differential equations is worthy of mention.

Corollary 9.1 (Linear Boundary Value Problem). Assume that f in Theorem 9.8 has the form f(r, x, y) = p(t)y + q(t)x + r(t) and that f and its partial derivatives af/ax = q(t) and af/ay = p(1) are continuous on R. If there exists a constant M &gt; 0 for which p(t) and q (t) satisfy

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

then the linear boundary value problem

<!-- formula-not-decoded -->

has a unique solution x = x (t) overa ≤ t &lt; b.

## Reduction to Two I.V.P's: Linear Shooting Method

Finding the solution of a linear boundary problem is assisted by the linear structure of the equation and the use of two special initial value problems. Suppose that u(r) is the unique solution to the I.V.P.

- (9) ""= D(t)u (t) + q(1)u(r) + r (t) with u(a) = a and u(a) = 0.

Furthermore, suppose that u(t) is the unique solution to the I.V.P.

<!-- formula-not-decoded -->

Then the linear combination

<!-- formula-not-decoded -->

is a solution to x" = p(1)x'(1) + q(t)x (1) + r (1) as seen by the computation

<!-- formula-not-decoded -->

The solution × (f) in equation (11) takes on the boundary values

<!-- formula-not-decoded -->

Imposine he boundary condie sob on to 8(12) produces C = (B - 4) /04.

<!-- formula-not-decoded -->

Remark. If q fulfills the hypotheses of Corollary 9.1, this rules out the troublesome a test on a for e t regred solution Te details are r the reader to investigate in the exercise

Example 9.17. Solve the boundary value problem

<!-- formula-not-decoded -->

with x (0) = 1.25 and x (4) = -0.95 over the interval [0, 4].

<!-- formula-not-decoded -->

Table 9.15 The Approximate Solutions (*;) = (u; + w;) to the Equation *" (1) = 1715(1 1722+1

| "j 1.250000   |   0.000000 | 1.250000   |
|---------------|------------|------------|
| 1.220131      |   0.097177 | 1.317308   |
| 1.132073      |   0.194353 | 1.326426   |
| 0.990122      |   0.29153  | 1.281652   |
| 0.800569      |   0.388707 | 1.189276   |
| 0.570844      |   0.485884 | 1.056728   |
| 0.308850      |   0.583061 | 0.891911   |
| 0.022522      |   0.680237 | 0.702759   |
| -0.280424     |   0.777413 | 0.496989   |
| -0.592609     |   0.874591 | 0.281982   |
| - 0.907039    |   0.971767 | 0.064728   |
| -1.217121     |   1.06894  | -0.148177  |
| -1.516639     |   1.16612  | -0.350518  |
| -1.799740     |   1.2633   | -0.536443  |
| -2.060904     |   1.36047  | -0.700430  |
| -2.294916     |   1.45765  | -0.837265  |
| -2.496842     |   1.55483  | -0.942014  |
| -2.662004     |   1.652    | -1.010000  |
| -2.785960     |   1.74918  | -1.036779  |
| -2.864481     |   1.84636  | - 1.018123 |
| -2.893535     |   1.94354  | —0.950000  |

Then the required approximate solution is {x;} = (u; + wjl. Sample computation, are given in Table 9.15, and Figure 9.24 shows their graphs. The reader can verify that 0(1) = ! is the analytic solution for boundary value problem (10); that is,

<!-- formula-not-decoded -->

with the initial conditions v(0) = 0 and v' (0) = 1.

The approximations in Table 9.16 compare numerical solutions obtained with the linear shooting method with the step sizes h = 0.2 and h = 0.1 and the analytic solution

<!-- formula-not-decoded -->

· graph of the approximate solution when h = 0.2 is given in Figure 9.25. Included i le table are columns for the error. Since the Runge-Kutta solutions have error of orde O(h*), the error in the solution with the smaller step size h = 0.1 is about 1 the error of the solution with the large step size h = 0.2. ·

Program 9.10 will call Program 9.9 to solve the initial value problems (9) and (10). Program 9.9 approximates solutions of systems of differential equations using a modification of the Runge-Kutta method of order N = 4. Thus, it is necessary to save

<!-- image -->

-3

For 9) = VI cal apach is the sos on and c) used to

<!-- formula-not-decoded -->

Table 9.16 Numerical Approximations for x 1) = 1#12* (1) - 17(2x11) +1

|      | n20.2      | x (1)) exact   |   x (t ;) - x; error |             | h = 0.1           | x (rj) exact             | x(ty)-x/ error             |
|------|------------|----------------|----------------------|-------------|-------------------|--------------------------|----------------------------|
|      | 1.250000   | 1.250000       |             0        | 0.0         | 1.250000 1.291116 | 1.250000                 | 0.000000                   |
| 0.2  | 1.317308   | 1.317350       |             4.2e-05  | 0.1 0.2 0.3 | 1.317348 1.328986 | 129117 1.317350 1.328990 | 0.000001 0.000002 0.000004 |
| 0.41 | 1.326426   | 1.326505       |             7.9e-05  | 0.4 0.5     | I.326500 1.310508 | 1.326505 1.310514        | 0.000005 0.000006          |
|      | 1.281652   | 1.281762       |             0.00011  | 0.6         | 1.281756          | 1.281762                 | 0.000006                   |
|      | 1.189276   | 1.189412       |             0.000136 | 0.8         | 1.189404          | 1.189412                 | 0.000008                   |
| ãño  | 1.056728   | I.056886       |             0.000158 | 1.0         | I.056876          | 1.056886                 | 0.000010                   |
|      | 0.891911   | 0.892086       |             0.000175 | 1.2         | 0.892076          | 0.892086                 | 0.000010                   |
|      | 0.496989   | 0.497187       |             0.000198 | 1.6         | 0.497175          | 0.497187                 | 0.000012                   |
|      |            | 0.064931       |             0.000203 | 2.0         | 0.064919          | 0.064931                 | 0.000012                   |
|      | -0.350518  | -0.350325      |             0.000193 | 2.4         | -0.350337         | -0.350325                | 0.000012                   |
| 2.8  | -0.700430  | -0.700262      |             0.000168 | 2.8         | -0.700273         | -0.700262                | 0.000011                   |
| 3.2  | -0.942014  | -0.941888      |             0.000126 | 3.2         | -0.941895         | -0.941883                | 0.000007                   |
| 3.6  | - 1.036779 | - 1.036708     |             7.1e-05  | 3.6         | -1.036713         | -1.036703                | 0.000005                   |
| 4.0  | -0.950000  | -0.950000      |             0        | 4.0         | -0.950000         | -0.950000                | 0.000000                   |

the equations (9) and (10) in the form of the system of equations (11) of Section 9.7. As an illustration, consider the boundary value problem in Example 9.17. The follow-

Figure 9.25 The graph of the numerical approximation for

<!-- image -->

<!-- formula-not-decoded -->

ing M-file, named F1, will save the I.V.P. (9) in the form of a system of differential using the command plot (L (:, 1), L(:, 2)).

```
equations. function Z=F1 (t,Z) x=Z (1); y=Z (2) ; Z=[y, 2*t*y/(1+t^2)-2*x/(Itt'2)+1]; A similar M-file, named F2, will save the I.V.P. (10) (just let r (t) = 0 in F1) in the appropriate form. A plot of the approximation obtained from Program 9.10 can be constructed by
```

```
Program 9.9 (Runge-Kutta Method of Order N = 4 for Systems). To approximate the solution of the system of differential equations X' (1) = fn(1, x1 (t),...,*n(t)) with xj (a) = 01,.. x, (a) = d, over the interval [a, b]. - a and b are the end points of the interval
```

```
function [T,Z]=rks4(F,a,b,Za,M) %Input - F is the system input as a string 'F› % % - Za= [x(a) y(a)] are the initial conditions % - M is the number of steps
```

```
Uutput - I is the vector of step Z-[x1(t)...xn(t)]; where xk(t) is the approximatio to the kth dependent variable k1=h*feval(F,T(j),Z(j,:)); k2-h*feval(F,T(j)+k/2,Z(j,:)+k1/2) ; k3=h*feval(F,T(j)+k/2,Z(j,:)+k2/2) ; *4=h*feval (F,T(j) +k, Z(j, :)+k3) ; Z(j+1,:)=Z(j,:)+(k1+2*k2+2*k3+k4)/6;
```

```
h= (b-a) /M; I=zeros (1,M+1) ; 2=zeros (Mt:, length (Za)) ; I=a: hib; Z(1, :) =Za; for j=1:M end Program 9.10 (Linear Shooting Method). To approximate the solution of the boundary value problem x" = p(t)x'(r) + 9(1)x (1) + r (7) with x(a) = a and x(b) = B over the interval la, b] by using the Runge-Kutta method of order N = 4. function L=linsht (F1, F2, a, b, alpha, beta, M) /Input - F1 and F2 are the systens of first-order equations representing the I.V.P.'s (9) and (10), respectively; % input as strings 'F1', 'F2' % - a and b are the end points of the interval % - alpha = x(a) and beta = x(b); boundary conditions % - M is the number of steps %Output - L =[T' X]; where T' is the (M+1) ×1 vector of % abscissas and X is the (M+1)x1 vector of ordinates /Solve the system F1 Za= [alpha, O] ; [T, Z]=ks4(F1, a, b, Za, M) ; U=Z(:,1) ; %Solve the system F2 Za= [0,1] ; [I, Z] =rks4(F2, a, b,Za, M) ; V=Z (:,1) ; %Calculate the solution to the boundary value problem X=U+(beta-U(+1))*V/V(M+1) ; L= [T' X] ;
```

## Exercises for Boundary Value Problems

1. Verify that the function x (7) is the solution to the boundary value problem.
2. x" = (-2/1)x' + (2/13)x + (10 cos(In(r))) / 1' over [1, 3] with x (1) = 1 and x (3) = -1.

<!-- formula-not-decoded -->

- (b) x"=-2x'- 2x +e-' + sin(21) over [0, 4] with x (0) = 0.6 and x (4) = -0.1.

<!-- formula-not-decoded -->

- (c) ×"= -4x' - 4x + 5 cos(42) + sin(2t) over [0, 2] with x (0) = 0.75 and x (2) = 0.25.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

2. Does the boundary value problem in Exercise 1(e) satisfy the hypotheses of Corollary 9.1? Explain.
3. If q fulfills the hypothesis of Corollary 9.1, show that v (f) = 0 is the unique solution to the boundary value problem

<!-- formula-not-decoded -->

## Algorithms and Programs

1. (a) Use Programs 9.9 and 9.10 to solve each of the boundary value problems in Exercise 1, using the step size h = 0.05.
2. (b) Graph your solution and the actual solution on the same coordinate system.
2. Construct programs analogous to Program 9.9 based on
4. (b) the Adams-Bashforth-Moulton method, and
5. (a) Heun's method.
6. Hamming's method.
3. (a) Modify Program 9.10 to call each of your programs from Problem 2.
8. (b) Use your programs to solve each of the five boundary value problems in Exercise I using the step size h = 0.05.
9. (c) Graph your solutions and the actual solution on the same coordinate system.

## 9.9 Finite-difference Method

Methods involving difference quotient approximations for derivatives can be used for solving certain second-order boundary value problems. Consider the linear equation

<!-- formula-not-decoded -->

over [a, b] with x (a) = a and x (b) = B. Form a partition of [a, b] using the points a = 10 &lt; 1] &lt; ... &lt; IN = b, where h = (b-a)/Nandt, = a + jh for j = 0, 1, ....N. The central-difference formulas discussed in Chapter 6 are used to approximate

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

o start the derivation, we replace each term x(ti) on the right side of (2) and ( ith x; and the resulting equations are substituted into (I) to obtain the relatio

<!-- formula-not-decoded -->

Next, we drop the two terms O(h2) in (4) and introduce the notation ps = p(tj), y. = q(tj), and rj = r(ty); this produces the difference equation

<!-- formula-not-decoded -->

which is used to compute numerical approximations to the differential equation (1). This is carried out by multiplying each side of (5) by h? and then collecting terms involving x j-1, Xj, and xj+1 and arranging them in a system of linear equations:

<!-- formula-not-decoded -->

for j = 1,2, ..., N - 1, where xo = a and Xv = B. The system in (6) has the familiar tridiagonal form, which is more visible when displayed with matrix notation:

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

When computations with step size h are used, the numerical approximation to the solution is a set of discrete points | (tj, * j)); if the analytic solution x (ty) is known. we can compare x; and x (tj).

## Example 9.18. Solve the boundary value problem

<!-- formula-not-decoded -->

with x (0) = 1.25 and x (4) = —0.95 over the interval TO. 41.

The functions p, q, and r are p(t) = 2t/(1 + 12), q(t) = - 2/(1 + 1), and r (1) = 1. respectively. The finite-difference method is used to construct numerical solutions (x, l using the system of equations (6). Sample values of the approximations (x;, a), (x; 2), (x, 3l. and (xj 4) corresponding to the step sizes h1 = 0.2, h2 = 0.1, h3 = 0.05, and 41 = 0.025 are given in Table 9.17. Figure 9.26 shows the graph of the polygonal path formed from ((1), xj.1)} for the case hy = 0.2. There are 41 terms in the sequence generated with h2 = 0.1, and the sequence (x),2) only includes every other term from these computations; they correspond to the 21 values of (t/) given in Table 9.17. Similarly, the sequences (x, 3) and (x, 4) are a portion of the values generated with step sizes h3 = 0.05 and ha = 0.025. respectively, and they correspond to the 21 values of (t;) in Table 9.17.

Next we compare numerical solutions in Table 9.17 with the analytic solution: x(r) = 1.25 + 0.4860896521 - 2.251? + 2t arctan(1) - | In(1 + 12) + |12 In(1 + x}). The numerica.

Table 9.17 Numerical Approximations for x" (r) = 1+72* (1) 1+71(1) +1

| h = 0.2    | *12 h = 0.1     | * j.3 h = 0.05   | / = 0.025   | * (t) exact   |
|------------|-----------------|------------------|-------------|---------------|
| 1.250000   | 1.250000        | 1.250000         | 1.250000    | 1.250000      |
| 1.314503   | 1.316646        | 1.317174         | 1.317306    | 1.317350      |
| 1.320607   | 1.325045        | 1.326141         | 1.326414    | 1.326505      |
| 1.272755   | 1.279533        | 1.281206         | 1.281623    | 1.281762      |
| 1.177399   | 1.186438        | 1.188670         | 1.189227    | 1.189412      |
| 1.042106   | 1.053226        | 1.055973         | 1.056658    | 1.056886      |
| 0.874878   | 0.887823        | 0.891023         | 0.891821    | 0.892086      |
| 0.683712   | 0.698181        | 0.701758         | 0.702650    | 0.702947      |
| 0.476372   | 0.492027        | 0.495900         | 0.496865    | 0.497187      |
| 0.260264   | 0.276749        | 0.280828         | 0.281846    | 0.282184      |
| 0.042399   | 0.059343        | 0.063537         | 0.064583    | 0.064931      |
| -0.170616  | -0.153592       | -0.149378        | -0.148327   | -0.147977     |
| -0.372557  | -0.355841       | -0.351702        | --0.350669  | - 0.350325    |
| --0.557565 | -0.541.546      | -- 0.537580      | -0.536590   | - 0.536261    |
| -0.720114  | -0.705188       | -0.701492        | -0.700570   | -0.700262     |
| -0.854988  | -0.841551       | -0.838223        | -0.837393   | -0.837116     |
| -0.9572:50 | -0.945700       | - 0.942839       | -0.942125   | - 0.941888    |
| -1.022221  | -1.012958       | - 1.010662       | - 1.010090  | - 1.009899    |
| -1.045457  | - 1.038880      | - 1.037250       | - 1.036844  | - 1.036709    |
| - 1.022727 | -1.019238       | - 1.018373       | -1.018158   | - 1.018086    |
| -0.950000  | -0.950000&#124; | -0.950000        | -0.950000   | -0.950000     |

solutions can be shown to have error of order O (42). Hence reducing the step size by a factor of f results in the error being reduced by about !. A careful scrutiny of Table 9.18 will reveal that this is happening. For instance, at t; = 1.0 the errors incurred with step sizes h1, h2, h3, and ha are ej.1 = 0.014780, ej,2 = 0.003660, ej.3 = 0.000913, and ej.4 = 0.000228, respectively. Their successive ratios e j,2/ej.1 = 0.003660/0.014780 = 0.2476, ej.3/ej,2 = 0.000913/0.003660 = 0.2495, and ej.4/ej.3 = 0.000228/0.000913 = 0,2497 are approaching !.

Finally, we show how Richardson's improvement scheme can be used to extrapolate the seemingly inaccurate sequences {xj.1). (xj.2), {xj.3), and {xj.«) and obtain six digits of precision. Eliminate the error terms O(h2) and O((h/2)?) in the approximations (x;a) and {x j,2) by generating the extrapolated sequence (z),1) = |(4x),2 - xj.1)/3). Similarly, the error terms 0((h/2)) and Ol(h/4)) for {x; 2) and (x),3) are eliminated by generating (2j,2) = ((4xj.3 - xj,2)/3). It has been shown that the second level of Richardson's improvement scheme applies to the sequences (z; al and (2;2), so the third improvement is {(162 j,2 - zj.1)/15} (see Reference (41]). Let us illustrate the situation by finding the

Figure 9.26 The graph of the numerical approximation for * (1) = u(1) + W(1) which is the solution to

<!-- image -->

<!-- formula-not-decoded -->

extrapolated values that correspond to 1j = 1.0. The first extrapolated value is

<!-- formula-not-decoded -->

The second extrapolated value is

<!-- formula-not-decoded -->

Finally, the third extrapolation involves the terms 2j.1 and 2j.2:

<!-- formula-not-decoded -->

This last computation contains six decimal places of accuracy. The values at the other points are given in Table 9.19.

Program 9.12 will call Program 9.11 to solve the tridiagonal system (6). Program 9.12 requires that the coefficient functions p(r), q(r), and r(t) (boundary value problem (I)) be saved in M-files p.m, q. m, and r.m, respectively.

Program 9.11 (Tridiagonal Systems). To solve the tridiagonal system C X = B, where C is a tridiagonal matrix.

function X=trisys (A,D,C, B)

Table 9.18 Errors in Numerical Approximations Using the Finite-difference Method

|                                                                                                                                                                   | = ej,2                                                                                                                                                            | × (1j) - xj.3 =ej.3                                                                                                                                                |                                                                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| h1 = 0.2 0.000000 0.002847 0.005898 0.009007 0.012013 0.014780 0.017208 0.019235 0.020815 0.021920 0.022533 0.022639 0.022232 0.021304 0.019852 0.017872 0.015362 | h2 = 0.1 0.000000 0.000704 0.001460 0.002229 0.002974 0.003660 0.004263 0.004766 0.005160 0.005435 0.005588 0.005615 0.005516 0.005285 0.004926 0.004435 0.003812 | h3 = 0.05 0.000000 0.000176 0.000364 0.000556 0.000742 0.000913 0.001063 0.001189 0.001287 0.001356 0.001394 0.001401 0.001377 0.001319 0.001230 0.001107 0.000951 | = ej,4 h4 = 0.025 0.000000 0.000044 0.000091 0.000139 0.000185 0.000228 0.000265 0.000297 0.000322 0.000338 0.000348 0.000350 0.000344 0.000329 0.000308 0.000277 |

```
%Input - A is the subdiagonal of the coefficient matrix - D is the main diagonal of the coefficient matrix - C is the superdiagonal of the coefficient matrix - B is the constant vector of the linear systen %Output - X is the solution vecto N=length (B) ; for k=2:N mu1t=A(k-1)/D(k-1); D(K)=D (k)-mult*C(k-1); B (k) =B (k)-mult*B(k-1); end X(N) =B(N) /D(N) ; for k= N-1: -1:1 X(K) = (B(1) -C(K) *X (4+1))/D(k) ; end
```

Table 9.19 Extrapolation of the Numerical Approximations (x j.l), (x j.2), (xj3) Obtained with the Finite-difference Method

|     | 4512-21 3 =2j.1   |   4x;3-X12 3 = 2j,2 | 163,2-341                                    | * (1) Exact solution       |
|-----|-------------------|---------------------|----------------------------------------------|----------------------------|
| 0   | 1.250000          |            1.25     | 1.250000 1.326504 1.281762 1.189412 1.056886 | 1.250000 1.189412 1.056886 |
| 0.2 | 1.317360          |            1.31735  | 1.317350                                     | 1.317350                   |
| 0.4 | 1.326524          |            1.32651  |                                              | 1.326505                   |
| 0.6 | 1.281792          |            1.28176  |                                              | 1.281762                   |
| 0.8 | 1.189451          |            1.18941  |                                              |                            |
| 1   | 1.056932          |            1.05689  |                                              |                            |
| 1.2 | 0.892138          |            0.89209  | 0.892086                                     | 0.892086                   |
| 1.4 | 0.703003          |            0.702951 | 0.702947                                     | 0.702948                   |
| 1.6 | 0.497246          |            0.497191 | 0.497187                                     | 0.497187                   |
| 1.8 | 0.282244          |            0.282188 | 0.282184                                     | 0.282181                   |
| 2   | 0.064991          |            0.064935 | 0.064931                                     | 0.064931                   |
| 2.2 | -0.147918         |           -0.147973 | -0.147977                                    | -0.147977                  |
| 2.4 | -0.350268         |           -0.350322 | -0.350325                                    | -0.350325                  |
| 2.6 | -0.536207         |           -0.536258 | -0.536261                                    | -0.536261                  |
| 2.8 | -0.700213         |           -0.700259 | -0.700263                                    | -0.700262                  |
| 3   | -0.837072         |           -0.837113 | -0.837116                                    | -0.837116                  |
| 3.2 | -0.941850         |           -0.941885 | -0.941888                                    | -0.941888                  |
| 3.4 | -1.009870         |           -1.0099   | - 1.009899                                   | -1.009894                  |
| 3.6 | - 1.036688        |           -1.03671  | -1.036708                                    | -1.03670~                  |
| 3.8 | - 1.018075        |           -1.01808  | -1.018086                                    | -1.018080                  |
| 4   | -0.950000         |           -0.95     | -0.950000                                    | -0.95000:1                 |

```
Program 9.12 (Finite-difference Method). To approximate the solution of the boundary value problem x" = p(1)x'(1) + q(1)x (t) + r (t) with x(a) = a and x(b) = B over the interval [a, b] by using the finite-difference method of order 0 (h?). Remark. The mesh is a = 11 < ... < Ix+1 = b and the solution points are i=l
```

## function F=findiff (p,q,r, a, b, alpha, beta, N)

```
%Input - p,q, and I are the coefficient functions of (1) input as strings; 'p','q','I' - a and b are the left and right end points - alpha=x(a) and beta=x (b) - N is the number of steps %Output - F=[T' X']: where T' is the 1xN vector of abscissas and X' is the 1xN vector of ordinates
```

```
/ Initialize vectors and h T=zeros (1, N+1) ; X=zeros (1,N-1) ; Va-zeros (1, N-2) ; Vb=zeros (1,N-1) ; Vc=zeros (1,N-2) ; Vd=zeros (1,N-1) ; h= (b-a)/N; %Calculate the constant vector B in AX=B Vt-ath:h:ath*(N-1); Vb=-h"2*feval (r, Vt) ; Vb (1) =Vb (1)+(1th/2*feval(p,Vt (1))) *21pha; Vb (N-1) = Vb (N-1) + (1-h/2+feval (p, Vt (N-1)))*beta; %Calculate the main diagonal of A in AX=B Vd=2+h"2*feva.l (q,Vt); %Calculate the superdiagonal of A in AX=B Vta=Vt (1,2:N-1) ; Va=-1-h/2*feval (p,Vta); %Calculate the subdiagonal of A in AX=B Vtc=Vt (1, 1:N-2) ; Vc=-1+h/2*feval(p,Vtc); %Solve AX-B using trisys X=trisys (Va, Vd, Vc, Vb) ; I= [a, Vt, b] ; X= [alpha, X, beta] ; F=[T' X'];
```

## Exercises for Finite-difference Method

- n Exercises 1 through 3, use the finite-difference method to approximate x (a + 0.5).
- (a) Leth, = 0.5 and do one step by hand calculation. Then let h2 = 0.25 and do two steps by hand calculation.
- (c) Compare your results from parts (a) and (b) with the exact value x (a + 0.5).
- (b) Use extrapolation of the values in part (a) to obtain a better approximation (i.e., 2y.1 = (4xj,2 -xJ.1)/3).
- 1.x"= 2x'- x + 12 - 1 over [0, 1] with x (0) = 5 and x(l) = 10 *(1) = 1+41+5

<!-- formula-not-decoded -->

3. x" - (1/t)x' + (1/12)x = 1 over [0.5, 4.5] with x (0.5) = 1 and x (4.5) = 2 x (t) = t - 0.2525826491t - 2.528442297t in(t)
4. Assume that p, q, and r are continuous over the interval [a, b] and that q(1) ≥ 0 for ≤ 1 ≤ b. If h satisfies 0 &lt; h &lt; 2/M, where M = max, ≤i≤bllp(t)|), prove thi e coefficient matrix of (6) is strictly diagonally dominant and that there is a uniqu solution.
5. Assume that p(t) = C1 &gt; O and q(t) = C2 &gt; 0. (a) Write out the tridiagonal linear system for this situation. (b) Prove that the tridiagonal system is strictly diagonall! dominant and hence has a unique solution, provided that C1/C2 ≤ h.

## Algorithms and Programs

- Use Programs 9.11 and 9.12 to solve the given boundary problem using step size: = 0.1 and h = 0.01. Plot your two approximate solutions and the actual solutior on the same coordinate system.
- (a) x"= 2x'- x + 17 - 1 over [0, 1] with x (0) = 5 and x (1) = 10 x (t) = 12 + 41 + 5
- (b) x"+ (1/t)x' + (1 - 1/(412))x = 0 over (1, 6] with x (1) = 1 and x(6) = 0 0.2913843206 cos(2) + 1.001299385 sin (t) х (1) =
- (C) x" - (I/t)x' + (1/f')x = 1 over [0.5, 4.5] with x (0.5) = 1 and x (4.5) = 2 x (t) = 12 - 0.2525826491t - 2.528442297r In(t)

in Problems 2 through 7, use Programs 9.11 and 9.12 to solve the given boundary problem using step sizes h = 0.2, h = 0.1, and h = 0.05. For each problem, graph the thice solutions on the same coordinate system.

- 2."= (-2/1)x'+ (2/12)x + (10 cos(In(r)) /12 over [I, 3] with x(1) = 1 and x (3) =

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

- -05
8. Construct a program that will call Programs 9.11 and 9.12 and carry out the extrapolation process illustrated in Example 9.18 and Table 9.19.
9. For each of the given boundary value problems, use your program from Problem 8 and the step sizes 4 = 0.1, h = 0.05, and h = 0.025 to construct a table analogous
- to Table 9.19. Plot your extrapolated solution and the actual solution on the same coordinate system.
- *"+ (1/1)x'+ (1 - 1/(41))x = 0 over [1, 6] with x(1) = 1 and x (6) = 0 0.2913843206 cos(r) + 1.001299385 sin(r)
- (a) x"= 2x' - x + 1 - 1 over [0, 1] with x (0) = 5 and x (1) = 10 *(1) = 1 + 41 + 5
- *"- (1/1)x' + (1/f")x = 1 over [0.5, 4.5] with x (0.5) = 1 and x (4.5) = 2 x (t) = 12 - 0.2525826491t - 2.528442297t In(r)

<!-- image -->

## Solution of Partial Differential Equations

Many problems in applied science, physics, and engineering are modeled mathematically with partial differential equations. A differential equation involving more than one independent variable is called a partial differential equation (PDE). It is not necessary to have taken a specialized course in PDEs to understand the rudimentary principles involved in obtaining computer solutions. In this chapter we will study finitedifference methods which are based on formulas for approximating the first and second derivatives of a function. We start by classifying the three types of equations unde investigation and introduce a physical problem for each case. A partial differentia equation of the form

<!-- formula-not-decoded -->

where A, B, and C are constants, is called quasilinear. There are three types of quasilinear equations:

- (2) If B' - 4AC « 0, the equation is called elliptic.
- (3) If B' - 4AC = 0, the equation is called parabolic.
- (4) If B' - AAC &gt; 0, the equation is called hyperbolic.

for xg sple of a he disbalic equation, we consider the one dimensional mulel

<!-- formula-not-decoded -->

<!-- image -->

with the given initial position and velocity functions

<!-- formula-not-decoded -->

and the boundary values

<!-- formula-not-decoded -->

The constant p is the mass of the string per unit length and T is the tension in the Stigure 10, am of a string with fixed ends at the locations (0, 0) and L, 0)ion shot

As an example of a parabolic equation, we consider the one-dimensional model for heat flow in an insulated rod of length L (see Figure 10.2). The heat equation, which involves the temperature u(x, t) in the rod at the position x and time 1, is

<!-- formula-not-decoded -->

the initial temperature distribution at t = 0 is

<!-- formula-not-decoded -->

und the boundary values at the ends of the rod are

<!-- formula-not-decoded -->

all z. We can check this out by direct substitution. The second-order partial derivatives of the solution (14) are

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Substitution of these quantities into (1) produces the desired relationship:

<!-- formula-not-decoded -->

The particular solution that has the boundary values 4(x. O) = f(x) and u, (x, 0) = 0 requires that F(x) = G(x) = f(x)/2 and is left for the reader to verify.

## Two Exact Rows Given

The accuracy of the numerical approximations produced by the equations in (7) depends on the truncation errors in the formulas used to convert the partial differential equation into a difference equation. Although it is unlikely to know values of the exact solution for the second row of the grid, if such knowledge were available, using the increment k = ch along the t-axis will generate an exact solution at all the other points 2225 throughout the grid.

Theorem 10.1. Assume that the two rows of values ui,1 = u(x,, 0) and ui2 = "(x;, k), for i = n, are the exact solutions to the wave equation (1). If the step size k = h/c is chosen along the r-axis, then r = 1 and formula (7) becomes

<!-- formula-not-decoded -->

Furthermore, the finite-difference solutions produced by (17) throughout the grid are exact solution values to the differential equation (neglecting computer round-off error).

Proof: Use d'Alembert's solution and the relation ck = h. The calculation x; - ctj = (i - 1)/ - c(j - 1)k = (i - 1)h - (j - I)h = (i - j)h and a similar one producing xi tctj = (i t j-2)h are used in equation (14) to produce the following special form

<!-- formula-not-decoded -->

for i = 1, 2, ....n and j = 1, 2. ..., m. Applying this formula to the terms

Hi+1,j, Hi-1.j, and ui, j-l on the right side of (17) yields

<!-- formula-not-decoded -->

for i = 1, n and j = 1,2,...,m.

Theorem 10.1 does not guarantee that the numerical solutions are exact when numerical calculations based on (9) and (13) are used to construct approximations uiz in the second row. Indeed, truncation error will be introduced if ui,2 # 4(x;, k) for some i, where 1 ≤ i ≤ n. This is why we endeavor to obtain the best possible values for the second row by using the second-order Taylor approximations in equation (13).

Example 10.1. Use the finite-difference method to solve the wave equation for a vibrating string:

<!-- formula-not-decoded -->

with the boundary conditions

<!-- formula-not-decoded -->

For convenience we choose h = 0.1 and k = 0.05. Since c = 2, this yields r = ck/h = 2(0.05)/0.1 = 1. Since g(x) = 0 and r = 1, formula (13) for creating the second row is

<!-- formula-not-decoded -->

Substituting r = 1 into equation (7) gives the simplified difference equation

<!-- formula-not-decoded -->

Applying formulas (21) and (22) successively to generate rows will produce the approximations to u(x, f) given in Table 10.1 for 0 &lt; x; &lt; 1 and 0 ≤ tj ≤ 0.50.

The numerical values in Table 10.1 agree to more than six decimal places of accuracy with those obtained with the analytic solution u(x, 1) = sin(Tx) COS(211) + sin(ZTx) cOs(47F).

Table 10.1 Solution of the Wave Equation (19) with Boundary Conditions (20)

|      | x2         |        *3 |        X4 |            |            |            |            | xg        | X1a          |
|------|------------|-----------|-----------|------------|------------|------------|------------|-----------|--------------|
| 0    | 0.896802   |  1.53884  |  1.76007  | 1.538842   | 1.000000   | 0.363271   | -0.142040  | -0.363271 | -0,278768    |
| 0.05 | 0.769421   |  1.32844  |  1.53884  | 1.380037   | 0.951056   | 0.428980   | 0.000000   | -0.210404 | -0.181636    |
| 0.1  | 0.431636   |  0.769421 |  0.948401 | 0.951056   | 0.809017   | 0.587785   | 0.360616   | 0. 181636 | 0.068364     |
| 0.15 | 0.000000   |  0.051599 |  0.181636 | 0.377381   | 0.587785   | 0.740653   | 0.769421   | 0.639384  | 0.36 3271    |
| 0.2  | -0.380037  | -0.587785 | -0.519421 | -0.181636  | 0.309017   | 0.769421   | 1.019421   | 0.951056  | 087&#124;020 |
| 0.25 | -0.587785  | -0.951056 | -0.951056 | -0.587785  | 0.000000   | 0.587785   | 0.951056   | 0.951056  | 0.587785     |
| 0.3  | 0.571020   |  0.951056 | -1.01942  | --0.769421 | - 0.309017 | 0.181636   | 0.519421   | 0.587785  | 0. 380037    |
| 0.35 | -0.363271  | -0.639384 | -0.769421 | -0.740653  | -0.587785  | -0.377381  | -0.181636  | -0.051599 | 0.000000     |
| 0.4  | - 0.058364 | -0.181636 | -0.360616 | -0.587785  | -0.809017  | -0.951056  | -0.948401  | -0.769421 | -0.431656    |
| 0.45 | 0.181636   |  0.210404 |  0        | -0.428980  | -0.951056  | - 1.380037 | - 1.538842 | -1.328438 | -0.769421    |
| 0.5  | 0.278768   |  0.363271 |  0.14204  | -0.363271  | - 1.000000 | - 1.538842 | -1.760074  | -1.538842 | -0.896802    |

Figure 10.6 The vibrating string for equations (19) and (20).

<!-- image -->

A three-dimensional presentation of the data in Table 10.1 is given in Figure 10.6.

Example 10.2. Lise the finite-difference method to solve the wave equation for a vibrating string:

<!-- formula-not-decoded -->

## with the boundary conditions

<!-- formula-not-decoded -->

Table 10,2 Solution of the Wave Equation (23) with Boundary Conditions (24)

|      |        | 13     | X4     |         | 16     |        |        |        | 110    |
|------|--------|--------|--------|---------|--------|--------|--------|--------|--------|
| 0    | 0.100  | 0.200  | 0.300  | 0.400   | 0.500  | 0.600  |  0.45  |  0.3   | 0.150  |
| 0.05 | 0.100  | 0.200  | 0.300  | 0.400   | 0.500  | 0.475  |  0.45  |  0.3   | 0.150  |
| 0.1  | 0.100  | 0.200  | 0.300  | 0.400   | 0.375  | 0.350  |  0.325 |  0.3   | 0.150  |
| 0.15 | 0.100  | 0.200  | 0.300  | 0.275   | 0.250  | 0.225  |  0.2   |  0.175 | 0.150  |
| 0.2  | 0.100  | 0.200  | 0.175  | 0.150   | 0.125  | 0.100  |  0.075 |  0.05  | 0.025  |
| 0.25 | 0.100  | 0.075  | 0.050  | 0.025   | 0.000  | -0.025 | -0.05  | -0.075 | -0.100 |
| 0.3  | -0.025 | -0.050 | -0.075 | -0.100  | -0.125 | -0.150 | -0.175 | -0.2   | -0.100 |
| 0.35 | -0.150 | -0.175 | —0.200 | -0.225  | —0.250 | —0.275 | -0.3   | -0.2   | -0.100 |
| 0.4  | —0.150 | -0.300 | -0.325 | -0.350  | —0.375 | —0.400 | -0.3   | -0.2   | -0.100 |
| 0.45 | —0.150 | -0,300 | -0.450 | - 0.475 | 0.500  | -0.400 | -0.3   | -0.2   | -0.100 |
| 0.5  | —0.150 | -0.300 | —0.450 | -0,600  | -0.500 | —0.400 | -0.3   | -0.2   | —0.100 |

Figure 10.7 The vibrating string for equations (23) and (24).

<!-- image -->

For convenience we choose h = 0.1 and * = 0.05. Since c = 2, this again yields r = 1. Applying formulas (21) and (22) successively to generate rows will produce the proximations to u(x, 1) given in Table 10.2 for 0 ≤ x¡ ≤ 1 and 0 ≤ tj ≤ 0.50. A thre mensional presentation of the data in Table 10.2 is given in Figure 10.

Program 10.1 approximates the solution of the wave equation ((1) and (2)). A threedimensional presentation of the output matrix U can be obtained by using the commands mesh (U) or surf (U). Additionally, the command contour (U) will produce a graph analogous to Figure 10.3, while the command contour3 (U) will produce the three-dimensional analogy of Figure 10.3.

Program 10.1 (Finite-difference Solution for the Wave Equation). To approxinate he solution of 41(21) = 4xx (1, 1) Over R = 1(1, 1) : 0 = x ≤a,0 = " ≤b) with «(0,1) = 0, 1(a, 1) = 0, for 0 = 1 = b, and u(x, 0) = f(x), 4, (x, O) = g(x), for 0 ≤ x ≤ a.

## function U = finedif(f,g,a, b,c,n,m)

```
%Input - f=U(x,O) as a string 'f' ..: % - g=ut (x,O) as a string 'g' - a and b right end points of [0, a] and [0, b] - * the constant in the ware equation - n and m number of grid points over lO, al and [0, b] %Dutput - U solution matrix; analogous to Table 10.1 %Initialize parameters and U h#a/(n-1); k=b/ (m-1); I=C*k/h; r2=r*2; I22=x"2/2; S1=1-I~2; s2=2-2*r~2; U=zeros (n, m) ; /Compute first and second rows for i=2:n-1 U(i, 1)=feval (f,h* (i-1)) ; U (i, 2)=s1*feval(f,h*(i-1))+k*feval(g,h*(i-1)) ... +122*(feval(f,h*i) +feval (f,h*(1-2))) ; end %Compute remaining rows of u for j=3:m, for i=2: (n-1), U(i, j) = s2*U(i,j-1)+2*(U(i-l,j-1)+U(i+1,j-1))-U(i, j-2) ; end end
```

## Exercises for Hyperbolic Equations

1. (a) Verify by direct substitution that u(x, 1) = sin(ntx) cos(2nt) is a solution to the wave equation ur (x, 1) = 4u xx (x, t) for each positive integer n = 1, 2,....
- b) Verity by eirect substitution that ux, no indea cosive its a solio [xr (x, l) for each positive integer n = 1 2,....
2. Assume that the initial position and velocity are u (x, O) = f(x) and u, (x, O) = 0, respectively. Show that the d'Alembert solution for this case is

<!-- formula-not-decoded -->

3. Obtain a simplified form of the difference equation (7) in the case h = 2ck.

In Exercises 4 and 5, use the finite-difference method to calculate the first three rows of the approximate solution for the given wave equation. Carry out your calculations by hand (calculator).

4. Urr (x, 1) == AUxx (x, i), for 0 ≤ x ≤ 1 and 0 ≤ 1 ≤ 0.5, with the boundary conditions

<!-- formula-not-decoded -->

Let h = 0.2, k = 0.1, and r = 1.

5. 41(x, 1) = 4Uxx (x, 1), for 0 ≤ x ≤ 1 and 0 ≤ 1 ≤ 0.5, with the boundary conditions

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Let h = 0.2, k = 0.1, and r = 1.

6. Assume that the initial position and velocity are 4(x, 0) = f(x) and u, (x, O) = g(x), respectively. Show that the d'Alembert solution for this case is

<!-- formula-not-decoded -->

7. For the equation up (x, t) = 9uхr(x, f), what relationship between h and k must occur in order to produce the difference equation u; +1 = u¡+1.; † u¡-|,i - u¡, i-1?
8. What difficulty might occur when trying to use the finite-difference method to solve Ur (I, t) = 42xx (*, t) with the choice k = 0.02 and h = 0.03?

## Algorithms and Programs

In Problems 1 to 8, use Program 10.1 to solve the wave equation 4r (x, 1) = cUrr (x. 1), for 0 ≤ x ≤ a and 0 ≤ i &lt; b, with the boundary conditions

<!-- formula-not-decoded -->

for the given values. Use the surf and contour commands to plot your approximate solutions.

1. Use a = 1, b = 1, c = 1, f(x) = sin(rx), and g(x) = O. For convenience, choose h = 0.1 and k = 0.1.
2. Use a = 1, b = 1, c = 1, f(x) = x- x?, and g(x) = 0. For convenience, choose h = 0.1 and k = 0.1.

<!-- formula-not-decoded -->

4. Use a = 1, b = 1, c = 2, f(x) = sin(rx), g(x) = 0, it = 0.1, and k = 0.05.
5. Usea= 1b= 1,c= 2, f(x) =x- x°, 8(x) = 0, h = 0.1, and k = 0.05.
6. Repeat Problem 3, but with c = 2 and k = 0.05.
7. Repeat Froblem 1, but with f(x) = sin(27x) + sin(47x).
8. Repeat Froblem 1, but with c = 2, f(x) = sin(27x) + sin(47x), and k = 0.05.

## 10.2 Parabolic Equations

## Heat Equation

As egarople of parabolic differential equations, we consider the one dimensional

<!-- formula-not-decoded -->

with the initial condition

<!-- formula-not-decoded -->

and the boundary conditions

<!-- formula-not-decoded -->

<!-- image -->

The heat equation models the temperature in an insulaled rod with ends held at constant temperatures cy and c2 and the initial temperature distribution along the rod being f(x). Although analytic solutions to the heat equation can be obtained with Fourier series, we use the problem as a prototype of a parabolic equation for numerical solu-

## Derivation of the Difference Equation

Assume that the rectangle R = ((x, t) : 0 ≤ x ≤ a, 0 ≤ t &lt; b} is subdivided into n - 1 by m - 1 rectangles with sides Ax = h and At = k, as shown in Figure 10.8 Start at the kottom row, where 1 = 11 = 0, and the solution is u(x;, 11) = f(x). A method for computing the approximations to u(x, t) at grid points in successive rows ,...,m, will be developed

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

The grid spacing is uniform in every row: xi+1= x; +h (and xi-1 = xi -h), and it is uniform in every column: tj+1 = t; + k. Next, we drop the terms O(k) and 0(12) and use the approximation i. j for u(x;, lj) in equations (4) and (5), which are in turn substituted into equation (1) to obtain

<!-- formula-not-decoded -->

<!-- image -->

which approximates the solution to (1). For convenience, the substitution r = c°k/h? is introduced in (6), and the result is the explicit forward-difference equation

<!-- formula-not-decoded -->

Equation (7) is employed to create the (/ + 1)th row across the grid, assuming that approximations in the jth row are known. Notice that this formula explicitly gives the 'alue ui j+1 in terras of 4, - 1.j, 4i. j, and u¡+1.j. The computational stencil representin he situation in formula (7) is given in Figure 10.

The simplicity of formula (7) makes it appealing to use. However, it is important to use numerical techniques that are stable. If any error made at one stage of the calculations is eventually dampened out, the method is called stable. The explicit forward-difference equation (7) is stable if and only if r is restricted to the interval 0 &lt; r ≤ 4. This means that the step size k must satisfy k ≤ h2/(2c'). If this condition is not fulfilled, errors committed in one line {ui, l might be ragnified in subsequen ines (4i.p) for some p » j. The next example illustrates this point.

Example 10.3. Use the forward-difference method to solve the heat equation

<!-- formula-not-decoded -->

with the initial condition

<!-- formula-not-decoded -->

and the boundary conditions

<!-- formula-not-decoded -->

For the first illustration, we use the step sizes Ax = h = 0.2 and At = k = 0.02 and c = 1, so the ratio is r = 0.5. The grid will be n = 6 columns wide by m = 11 rows high. In this case, formula (7) becomes

<!-- formula-not-decoded -->

Table 10.3 Using the Forward-difference Method with r = 0.5

|                   | x = 0.00          | *2 = 0.20                                                                                   |   x3 = 0.40 |   *4 = 0.60 |   x5 = 0.80 |   ×6 = 1.00 |
|-------------------|-------------------|---------------------------------------------------------------------------------------------|-------------|-------------|-------------|-------------|
| 11 = 0.00 12=0.02 | 0.000000 0.000000 | 0.640000 0.480000 0.400000 0.320000 0.260000 0.210000 0.170000 0. 137500 0.111.250 0.090000 |    0.96     |    0.96     |    0.64     |           0 |
|                   |                   |                                                                                             |    0.8      |    0.8      |    0.48     |           0 |
| 13 = 0.04         | 0.000000          |                                                                                             |    0.64     |    0.64     |    0.4      |           0 |
| 14 = 0.06         | 0.000000          |                                                                                             |    0.52     |    0.52     |    0.32     |           0 |
| 15 = 0.08         | 0.000000          |                                                                                             |    0.42     |    0.42     |    0.26     |           0 |
| 16 = 0.10         | 0.000000          |                                                                                             |    0.34     |    0.34     |    0.21     |           0 |
| 17 = 0.12         | 0.000000          |                                                                                             |    0.275    |    0.275    |    0.17     |           0 |
| 18 = 0.14         | 0.000000          |                                                                                             |    0.2225   |    0.2225   |    0.1375   |           0 |
| 19 = 0.16         | 0.000000          |                                                                                             |    0.18     |    0.18     |    0.11125  |           0 |
| 110 = 0.18        | 0.000000          |                                                                                             |    0.145625 |    0.145625 |    0.09     |           0 |
| 411 = 0.20        | 0.000000          | 0.072812                                                                                    |    0.117813 |    0.117813 |    0.072812 |           0 |

Figure 10.10 Using the forward difference method with r = 0.5.

<!-- image -->

Formula (11) is stable for r = 0.5 and can be used successfully to generate reasonably accurate approximations to u(x, t). Successive rows in the grid are given in Table 10.3 4 three-dimensional presentation of the data in Table 10.3 is given in Figure 10.10

For our second illustration, we use the step sizes Ax = h = 0.2 and At = k = 1 = 0.033333, so that the ratio is r = 0.833333. In this case, formula (7) becomes

<!-- formula-not-decoded -->

Table 10.4 Using the Forward-difference Method with r = 0.833333

|                |   x&#124; = 0.00 |   *2 = 0.20 |   x3 = 0.40 |   *4 = 0.60 |   15 = 0.80 |   x6 = 1.00 |
|----------------|------------------|-------------|-------------|-------------|-------------|-------------|
| f] = 0.000000  |                0 |    0.64     |    0.96     |    0.96     |    0.64     |           0 |
| 12 = 0.033333  |                0 |    0.373333 |    0.693333 |    0.693333 |    0.373333 |           0 |
| tз = 0.066667  |                0 |    0.328889 |    0.425667 |    0.426667 |    0.328889 |           0 |
| 14 = 0.100000  |                0 |    0.136296 |    0.345185 |    0.345185 |    0.136296 |           0 |
| 15 = 0.133333  |                0 |    0.19679  |    0.171111 |    0.171111 |    0.19679  |           0 |
| 16 = 0.166667  |                0 |    0.011399 |    0.19251  |    0.19251  |    0.011399 |           0 |
| 17 = 0.200000  |                0 |    0.152826 |    0.041584 |    0.041584 |    0.152826 |           0 |
| 1g = 0.233333  |                0 |   -0.06723  |    0.134286 |    0.134286 |   -0.06723  |           0 |
| tg = 0.266667  |                0 |    0.156725 |   -0.033644 |   -0.033644 |    0.156725 |           0 |
| t10 = 0.300000 |                0 |   -0.13252  |    0.124997 |    0.124997 |   -0.13252  |           0 |
| [11 = 0.333333 |                0 |    0.192511 |   -0.089601 |   -0.089601 |    0.192511 |           0 |

Figure 10.11 Using the forward difference method with r= 0.833333.

<!-- image -->

Formula (12) is unstable in this case, because r » 4, and errors committed at one row will be magnified in successive rows. Numerical values that turn out to be imprecise approx imations to u(x, i), for 0 ≤ r = 0.33333, are given in Table 10.4. A three-dimensional presentation of the data in Table 10.4 is given in Figure 10.11.

The difference equation (7) has accuracy of the order O(k) + O(h?). Because the term O (k) decreases linearly as k tends to zero, it is not surprising that it must be made small to produce good approximations. However, the stability requirement introduces further considerations. Suppose that the solutions over the grid are not sufficiently accurate and that both the increments Ax = ho and At = ko must be reduced. For simplicity, suppose that the new x increment is Ax = h1 = ho/2. If the same ratio r is used, kg must satisfy

<!-- formula-not-decoded -->

This results in a doubling and quadrupling of the number of grid points along the x-axis and t-axis, respectively. Consequently, there must be an eightfold increase in the total computational effort when reducing the grid size in this manner. This extra effort is usually prohibitive and demands that we explore a more efficient method that does not have stability restrictions. The method proposed will be implicit rather than explicit. The apparent rise in the level of complexity will have the immediate payoff of being unconditionally stable.

## The Crank-Nicholson Method

An implicit scheme, invented by John Crank and Phyllis Nicholson (see Reference 1291), is based on numerical approximations for solutions of equation (1) at the point (.1. 1+ k/2) that lies between the rows in the grid. Specifically, the approximation used fis u, (i, t + k/2) is obtained from the central-difference formula,

<!-- formula-not-decoded -->

The approximation used for Uxx (x, l + k/2) is the average of the approximations ". (x, 1) and 4xr (t, r + k), which has an accuracy of the order 0(h?):

<!-- formula-not-decoded -->

In a fashion similar to the previous derivation, we substitute (13) and (14) into (1) and milertue the diference quad ok 3). Then employing the notation u., = « (., ,)

<!-- formula-not-decoded -->

Also, the substitution r = ck/h? is used in (15). But this time we must solve for the three "yet to be computed" values u; -1, j+1, ui.j+1, and u¡+1,/+1. This is accomplished

<!-- image -->

Nicholson stencil.

by placing them all on the left side of the equation. Then rearrangement of the terms in equation (15) results in the implicit difference formula

<!-- formula-not-decoded -->

for i = 2, 3, .... n - 1. The terms on the right-hand side of equation (16) are al known. Hence the equations in (16) form a tridiagonal linear system AX = B. The six points used in the Crank-Nicholson formula (16), together with the intermediate grid point where the numerical approximations are based, are shown in Figure 10.12.

Implementation of formula (16) is sometimes done by using the ratior = 1. In this case the increment along the t-axis is At = k = h2/c2, and the equations in (16) simplify and become

<!-- formula-not-decoded -->

for i = 2,3,.... n- 1. The boundary conditions are used in the first and last equations (i... 11./ = 11j+1 = cy and un.) = Un,j+1 = c2, respectively). Equations (17) are especially pleasing to view in their tridiagonal matrix form AX = B

<!-- image -->

When the Crank-Nicholson method is implemented with a computer, the linear system AX = B can be soived by either direct means or by iteration.

Table 10.5 The Values u(xi, fi) Using the Crank-Nicholson Method with 1, = (J - 1)/100

|     | x2 = 0.1       |   ×3 = 02 |                         | *4=0.3 &#124; x9=0.4 x6 = 0.5   |                        | ×7 = 0.6   |   xg = 0.7 | xg = 0.8        | 110 = 09   |
|-----|----------------|-----------|-------------------------|---------------------------------|------------------------|------------|------------|-----------------|------------|
|     |                |  1.53884  | 1.118034                | &#124; 0.363271                 | 0.000000               | 0.363271   |   1.11803  | 1.538842        | 1.118034   |
|     |                |  0.928778 | 0.862137&#124; 0.617659 |                                 | 0.490465               | 0.617659   |   0.862137 | 0.928778        | 0.616905   |
|     | 0.394184       |  0.647957 | 0.718601 0.680009       |                                 | 0.648834&#124;0.680009 |            |   0.718601 | 0.647957        | 0.394184   |
|     | 0.288660       |  0.506682 | 0.625285                | &#124; 0.666493                 | 0.673251               | 0.666493   |   0.625285 | &#124; 0.506682 | 0.288660   |
|     | 0.233112       |  0.425766 | 0.556006                | 0.625082                        | 0.645788               | 0.625082   |   0.556006 | 0.425766        | • 0.233112 |
| 16  | 0.199450       |  0.372035 | 0.499571                | 0.575402                        | 0.600242               | 0.575402   |   0.499571 | 0.372035        | 0.199450   |
| i7  | 0.175881       |  0.33149  | 0.451058                | 0.525306                        | 0.550354               | 0.525306   |   0.451058 | 0.331490        | 0.175881   |
| ig  | 0.157405       |  0.298131 | 0.408178                | 0.477784                        | 0.501545               | 0.477784   |   0.408178 | 0.298131        | 0.157405   |
| ig  | 0.141858       |  0.2693   | 0.369759                | 0.433821                        | 0.455802               | 0.433821   |   0.369759 | 0.269300        | 0.141858   |
| 410 | 0.128262       |  0.243749 | 0.335117                | 0.393597                        | 0.413709               | 0.393597   |   0.335117 | 0.243749        | 0.128262   |
|     | 111 / 0.116144 |  0.220827 | 0.303787                | 0.356974                        | 0.375286               | 0.356974   |   0.303787 | 0.220827        | 0.116144   |

## Example 10.4. Use the Crank-Nicholson method to solve the equation

<!-- formula-not-decoded -->

with the initial condition

<!-- formula-not-decoded -->

and the boundary conditions

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

For simplicity, we use the step sizes Ax = i = 0.1 and Ar = k = 0.01 so that the ratio is r = 1. The grid will be n = 11 columns wide by m = 11 rows high. Applying the algorithm generates the values in Table 10.5 for 0 &lt; x, &lt; 1 and 0 ≤ ty ≤ 0.1.

The values obtained with the Crank-Nicholson method compare favorably with the analytic solution u(x, t) = sin(rx)e=74 + sin(37x)e-9r", the true values for the final row being

| 1&#124;0.115285 0.219204 &#124;0.301570&#124;0.3543851 0.372569 0.354385&#124; 0.301570 0.219204   | 0.115285   |
|----------------------------------------------------------------------------------------------------|------------|

## A three-dimensional presentation of the data in Table 10.5 is given in Figure 10.13. •

Program 10.2 (Forward-difference Method for the Heat Equation). To approxb) with u(x, 0) = f(x), for 0 ≤ * ≤ a, and u(0,1) = ci, u(a, 1) = c2, for 0&lt;15b.

function U=forwdif (f, c1, c2, a, b, c, a, m)

<!-- image -->

```
Figure 10.13 u = u(x;, fj) from the Crank-Nicholson method. %Input - f=u (x,O) as a string 'f' - c1=u(0, t) and c2=u(a, t) - a and b right end points of [O, a] and [O, b] · c the constant in the heat equation % - I and i number of grid points over [0, al and LO, b %Output - U solution matrix; analogous to Table 10.4 %Initialize parameters and U h=a/ (1-1) ; k=b/ (m-1) ; r=c 2*k/h~2; 8=1-2*I; U=zeros (n,m) ; %Boundary conditions U(1, 1:m) = c1; U(n, 1:m) =c2; %Generate first row U(2:1-1,1) = feval(f,hih: (n-2) *2)'; %Generate remaining rows of U for j=2:m for i=2:n-1 U (1, j)=s*U(i, j-1)+I*(U(i-1,j-1)+U(i+1,j-1)); end
```

## end

D=U';

```
Program 10.3 (Crank-Nicholson Method for the Heat Equation). To approximate the solution of 4(x, 1) = 2Uxxx, 1) Over R= (x, 8) : 0 ≤ x ≤4,0 ≤ 1 5b! with (x, 0) = f(x), for 0 ≤ * ≤ a, and u(0, 1) = c1, 4(a, 1) = c2, for 051 ≤ b.
```

```
function U=crnich(f, C1, C2, a, b, C,1,I) Input -f'=u (x,0) % as a string 'f' - cl=u (O,t) and c2=u (a, t) % · a and b right end points of [0, al and [O, b % - o the constant in the heat equation % - I and m number of grid points over [O, al and 10, b %Output - U solution matrix; analogous to Table 10.E %Initialize parameters and U h=a/(n-1); k=b/ (m-1) ; I=C~ 2*k/h~2; 1=2+2/r 2=2/I-2 U=zeIos (n, m) ; %Boundary conditions U(1,1:m) =c1; U(n, 1:m) =c2; %Generate first row U(2:1-1,1) =feval (f,h:h: (n-2) *h) ' ; Forn the diagonal and off-diagonal elements of A an 'the constant vector B and solve tridiagonal system Ax= Va (1,1: 1) = s1 *ones (1,n) ; V1 (1) =1; Va (1) = 1; Va=-ones (1, 1-1); Va (n-1) =0; Vc=-ones (1, n-1) ; Vc (1) =0; Vb (1) =c1; Vb (1) = c2; for j=2:m for i=2:1-1 Vb(i)=U(i-1,j-1)+U(i+1, j-1)+s2*U(i, j-1);
```

```
X=trisys (Va, Vd, Vc, Vb) ; U (1:0, j)=x'; end J=U'
```

## Exercises for Parabolic Equations

- Verify by direct substitution that u(x, 1) = sin(23x)e-4n2721 is a solution to the heat equation u, (x, 1) = 44xx (x, 1) for each positive integer n = 1,2, ....
- (b) Verify by direct substitution that u(x, 1) = sin(nTx)е-(спл)?, is a solution to the heat equation u, (x, 1) = cuxx (x, r) for each positive integer n = 1, 2,....
2. What difficulty might occur if At = k = h7/c? is used with formula (7)?

in Exercises 3 and 4, use the forward-difference method to calculate the first three rows of the approximate solution for the given heat equation. Carry out your calculations by hand (calculator).

3. u, (x. 1) = Hex (x,t), for 0 &lt; x &lt; 1 and 0 ≤ t &lt; 0.1, with the initial condition u (x, O) = f(x) = sin(rx), for t = 0 and 0 ≤ x ≤ 1, and the boundary conditions

<!-- formula-not-decoded -->

Let h = 0.2, k. = 0.02, and r = 0.5.

4. Us (x, 1) = UxI (i, t), for 0 &lt; * &lt; 1 and 0 ≤ 1 ≤ 0.1, with the initial condition u(x, O) = f(x) = 1- 12x - 11, for: = 0 and 0 = x ≤ 1, and the boundary conditions

<!-- formula-not-decoded -->

for x = 1 and 0≤ t ≤ 0.1.

5. Suppose that At = k = 17/ (207).
2. (a) Use this in formula (16) and simplify.
3. (b) Express the equations in part (a) in the matrix form AX = B.
4. Is the matrix in part (b) strictly diagonally dominant? Why?
6. Show that u(x. 1) = [=| aje-(in) sin(jTx) is a solution to ur (x, 1) = it (x, 1). for 0 ≤ x ≤ 1 and 0 &lt; 1, and has the boundary values u (0, 1) = 0, u (1, t) = 0, and u(x.O) = TN, a; sin (jrx).
7. Consider the analytic solution u(x, 1) = sin(zx)e-7?1 + sin(3лx)e (37) that was discussed in Example 10.4.
7. (a) Hold x fixed and determine lim, →∞ u(x, t).
8. (b) What does this mean physically?
8. Suppose that we wish to solve the parabolic equation u, (x. 1) - 4, x (x, t) = h (x).
10. (a) Derive the explicit forward-difference equation for this situation.
11. (b) Derive the implicit difference formula for this situation.
9. Suppose that equation (11) is used and that f(x) ≥ 0, g1(1) = 0, and g2(1) = 0.
13. (b) Make a conjecture concerning the maximum of u(x;, in) in row n as n tends to
14. (a) Sole ma memories : 1) in now i is les than or equal

## Algorithms and Programs

In Problems 1 and 2, use Program 10.3 to solve the heat equation u, (x. 1) = c'4xr(x. 1). for 0 &lt; x &lt; 1 and O &lt; t &lt; O.1, with the initial condition u(x, O) = f(x), for 1 = 0 and 0 ≤ x ≤ 1, and the boundary conditions

<!-- formula-not-decoded -->

for the given values. Use the surf and contour commands to plot your approximate solutions.

1. Use f(x) = sin(rx) + sin(2x), h = 0.1, k = 0.01, and r = 1.
2. Use f(x) = 3 - 13x-11- 13x-21, h = 0.1,k = 0.01 and r = 1.
3. (a) Modify Programs 10.2 and 10.3 to accept the boundary conditions u(0.) = 81(1) #0 andu (a, 1) = 82(r) #0.
- b) Use your modified Program 10.3 to solve the heat equations in Problems 1 an‹ 2, but use the boundary condition:

<!-- formula-not-decoded -->

in place of cl = c2 = 0.

- (e) Use the surf and contour commands to plot your approximate solutions.
4. Construct programs to implement your explicit forward-difference equations and implicit difference formula from parts (a) and (b) of Exercise B, respectively.
5. Use your programs from Problem 4 to solve the heat equation u, (x, 1) - 4 xx (x, 1) = sin(x), for 0 &lt; * &lt; 1 and O &lt; 1 &lt; 0.20, with the initial condition u (x, O) = f(x) = sin(Tx) + sin(3xx) and the boundary conditions

<!-- formula-not-decoded -->

Let h = 0.2, k = 0.02, and r = 0.5.

## 10.3 Elliptic Equations

As examples of elliptic partial differential equations, we consider the Laplace, Poisson, and Helmholtz equations. Recall that the Laplacian of the function u(x, y) is

<!-- formula-not-decoded -->

With this notation, we can write the Laplace, Poisson, and Helmholtz equations in the following forms:

$$(2) 7ºи =0 Laplace's equation,$$

$$(3) Y'u=g(x.y) Poisson's equation,$$

$$(4) 7'4+f(x, y)u = g(x, y) Helmholtz's equation.$$

It is often the case that the boundary values for the functions g and f are known at all points on the sides of a rectangular region R in the plane. In this case, each of these equations can be solved by the numerical technique known as the finite-difrence

## The Laplacian Difference Equation

The Laplaciar operator must be expressed in a discrete form suitable for numerical computations. The formula for approximating f" (x) is obtained from

<!-- formula-not-decoded -->

When this is applied to the function u(x, y) to approximate Uxx (x, y) and Uyy (x, y) and the results are added, we obtain

Assume that the rectangle R = {(x,y) : 0 ≤ x ≤ a, 0 ≤ y ≤ b, where b/a = m/n} is subdivided into n - 1 x m - 1 squares with side h (i.e., a = nh and b = mh), as shown in Figure 10.14.

To solve Laplace's equation, we impose the approximation

<!-- formula-not-decoded -->

which has order of accuracy O(h') at all interior grid points (x, y) = (x;, yj) for i = 2,....n - 1 and ; = 2, .., m - 1. The grid points are uniformly spaced: x;+1 = x; + h, xi-1 = x; -h. yit1 = yi +h, and yi-1 = yi -h. Using the approximation uj. ; for u(x;, yj), equation (7) can be written in the form

<!-- formula-not-decoded -->

Figure 10.15 The Laplace stencil.

<!-- image -->

<!-- image -->

which is known as the five-point difference formula for Laplace's equation. This formula relates the function value ui,j to its four neighboring values u¡+1,j, 4i-1.j. bain to Laplacians shoutional form 1s. The term he's can be eliminated in (8) t

<!-- formula-not-decoded -->

## Setting Up the Linear System

Assume that the values u(x, y) are known at the following boundary grid points:

<!-- formula-not-decoded -->

Then applying the Laplacian computational formula (9) at each of the interior points of R will create a linear system of (n - 2) equations in (n - 2) unknowns, which is

<!-- image -->

solved to obtain approximations to u(x, y) at the interior points of R. For example, suppose that the region is a square, that n = m = 5, and that the unknown values of (Ji, yj) at the nine interior grid points are labeled p1. P2. ..., po and positioned i he grid as shown in Figure 10.16

The Laplacian computational formula (9) is applied at each of the interior grid points, and the result is the system AP = B of nine linear equations:

<!-- formula-not-decoded -->

Example 10.5. Find an approximate solution to Laplace's equation Y2u = O in the rectangle R = ((x, y) : 0 ≤ x ≤ 4. 0 ≤ y ≤ 4), where u(x, y) denotes the temperature at the point (x, y) and the boundary values are and

```
и (x, 0) = 20 and u(x, 4) = 180 for 0 < x <4, u(O, y) = 80 and (4, y) = 0 for 0 < y < 4.
```

See Figure 10.17 for the grid to be used.

Figure 10.17 The 5 × 5 grid in Example 10.5.

<!-- image -->

## Applying formula (9) in this case, the linear system AP = B is

<!-- formula-not-decoded -->

The solution vector P can be obtained by Gaussian elimination (or more efficient schemes can be devised, such as the extension of the tridiagonal algorithm to pentadiagonal systems). The temperatures at the interior grid points are expressed in vector form

<!-- formula-not-decoded -->

## Derivative Boundary Conditions

The Neumann boundary conditions specify the directional derivative of u (x, y) normal to an edge. For our illustration we will use the zero normal derivative condition,

<!-- formula-not-decoded -->

Figure 10.18 The Neumann stencils.

<!-- image -->

For applications in the area of heat flow, this means that the edge is thermally insulated and the heat flux throughout the edge is zero.

Suppose that × = Xr is held fixed and that we are considering the right edge x =i of the rectangle R = {(x, y) : 0 ≤ x ≤ a, 0 ≤ y ≤ b). The normal boundary conditior to be used along this edge is

<!-- formula-not-decoded -->

Then the Laplace difference equation for the point (In, yj) is

<!-- formula-not-decoded -->

le value Un+!.j is unknown, because it lies outside the region R. However, we ca se the numerical differentiation formu.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- image -->

This formula relates the function value un, j to its three neighboring values un-l.j, Un. j+1, and Un. j- 1.

The computational stencils for the other edges can be derived similarly (see Figure 10.18). The four cases for the Neumann computational stencils are summarized

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

approximations for u(xi, y) at boundary points will involve appropriate Neumann computational stencils (14) to (17). The Laplacian computational formula (9) is still used to determine approximations for u(xi, Yj) at the interior points of R.

Example 10.6. Find an approximate solution to Laplace's equation T'u = O in the rectangle R = |(x, y) : 0 ≤ x ≤ 4,0 ≤ y ≤ 4), where u(x, y) denotes the temperature at the point (x, y) and the boundary values are shown in Figure 10.19:

<!-- formula-not-decoded -->

The Neumann computational formula (14) is applied at the boundary points qi, 92, and 43, and the Laplace computational stencil (9) is applied at the other points 94, 95, .... 91z. The result is a linear system A @ = B involving 12 equations in 12 unknowns:

<!-- formula-not-decoded -->

The solution vector Q can be obtained by Gaussian elimination (or more efficient schemes can be devised, such as the extension of the tridiagonal algorithm to pentadiagonal systems). The temperatures at the interior grid points and along the lower edge are expressed in vector form as

<!-- formula-not-decoded -->

## Iterative Methods

The preceding method showed how to solve Laplace's difference equation by conbetter approximations require a finer mesh grid, many equations might be needed. Fo example, the solution of Laplace's equation with the Dirichlet boundary conditions re uires solving a system of (n - 2)(m - 2) equations. If R is divided into a mode umber of squares, say 10 by 10, there would be 91 equations involving 91 unknown Hence it is sensible to develop techniques that will reduce the amount of storage. An iterative method would require only the storage of the 100 numerical approximations {is if throughout the grid.

Let us start with Laplace's difference equation

<!-- formula-not-decoded -->

•

and suppose that the boundary values u (x, y) are known at the following grid points:

<!-- formula-not-decoded -->

Equation (18) is rewritten in the following form that is suitable for iteration:

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

is the average of the 2n + 2m - 4 boundary values given in (19), can be used for this The speed of convergence for reducing all the residuals (ri j) to zero is increased b sing the method called successive overrelaxation (SOR). The SOR method uses th iteration formula

<!-- formula-not-decoded -->

where the parameter w lies in the range 1 ≤ co &lt; 2. In the SOR method, formula (22) is swept across the grid until [rij| &lt; €. The optimal choice for « is based on the study of eigenvalues of iteration matrices for linear systems and is given in this case by the

<!-- formula-not-decoded -->

If the Neumann boundary condition is specified on some portion of the boundary, we must rewrite equations (14) through (17) in a form that is suitable for iteration. The

four cases are summarized next and include the relaxation parameter «:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Example 10.7. Use an iterative method to compute an approximate solution to Laplace's equation V' = 0 in R = ((x, y) : 0 ≤ x ≤ 4,0 ≤ y ≤ 4), where the boundary values are:

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

For illustration, the square is divided into 64 squares with sides Ax = h = 0.5 and Ay = h = 0.5. The initial value at the interior grid points was set at uij = 70 for each i = 2, ..., 8 and j = 2, ..., 8. The SOR method was used with the parameter ( = 1.44646 (substitute n = 9 and m = 9 in formula (23)). After 19 iterations, the residual was uniformly reduced (i.e.,|ri il ≤ 0.000606 &lt; 0.001). The resulting approximations are given in Table 10.6. Because of the discontinuity of the boundary function at the corners the boundary values u1.1 = 50. 49,1 = 10, 41.9 = 130, and 49,9 = 90 have been introduced in Table 10.6 and Figure 10.20; they were not used in the computations at the interior grid points. A three-dimensional presentation of the data in Table 10.6 is given in Figure 10.20

Example 10.8. Use an iterative method to compute an approximate solution to Laplace's equation V'u = 0 in R = {(x. y) : 0 ≤ x ≤ 4,0 ≤ y ≤ 4), where the boundary value

<!-- formula-not-decoded -->

For illustration, the square is divided into 64 squares with sides Ax = h = 0.5 and Ay = h = 0.5. Starting values using linear interpolation were used along the edge when

· Table 10.6 Approximate Solution to Laplace's Equation with Dirichlet Conditions

|    |     |       *2 |          |       24 |         | 26            |       x7 |      18. |    |
|----|-----|----------|----------|----------|---------|---------------|----------|----------|----|
|    | 130 | 180      | 180      | 180      | 180.000 | 180.000       | 180      | 180      | 90 |
| У8 |  80 | 124.821  | 141.172  | 145.414  | 144.005 | 137.478       | 122.642  |  88.607  |  0 |
|    |  80 | 102.112  | 113.453  | 116.479  | 113.126 | 103.266       |  84.4844 |  51.7856 |  0 |
|    |  80 |  89.1736 |  94.0499 |  93.921  | 88.7553 | 77.9737&#124; |  60.2439 |  34.051  |  0 |
|    |  80 |  80.5319 |  79.6515 |  76.3999 | 70.0003 | 59.6301       |  44.4667 |  24.1744 |  0 |
|    |  80 |  73.3023 |  67.6241 |  62.0267 | 55.2159 | 46.0796       |  33.8184 |  18.1798 |  0 |
| УЗ |  80 |  65.0528 |  55.5159 |  48.8671 | $2.7568 | 35.6543       |  26.5473 |  14.7266 |  0 |
|    |  80 |  51.3931 |  40.5195 |  35.1691 | 31.2899 | 27.2335       |  21.99   |  14.1791 |  0 |
|    |  50 |  20      |  20      |  20      | 20.0000 | 20.0000       |  20      |  20      | 10 |

Figure 10.20 u = u(x, y) with Dirichlet boundary values.

<!-- image -->

y = yı = 0. The initial value at the interior grid points was set at ui; = 70 for each i = 2,...,8 and j = 2,..., 8. Then the SOR method was emploved with the parameter · = 1.44646 (as in Example 10.7). After 29 iterations, the residual was uniformly reduced; (i.e., Iri./l ≤ 0.000998 &lt; 0.001). The resulting approximations are given in Table 10.7. Because of the discontinuity of the boundary functions at the comers, the boundary values 41.9 = 130 and 499 = 90 have been introduced in Table 10.7 and Figure 10.21; they were not used in the computations at the interior grid points. A three-dimensional presentation of the data in Table 10.7 is given in Figure 10.21.

Table 10.7 Approximate Solution to Laplace's Equation with Mixed Boundary Conditions

|    |     | x2      |       x3 |          |      1.5 |          |       x7 |                | xg      |
|----|-----|---------|----------|----------|----------|----------|----------|----------------|---------|
|    | 130 | 180.000 | 180      | 180      | 180      | 180      | 180      | 180.000        | 90.0000 |
|    |  80 | 126.457 | 142.311  | 146.837  | 145.468  | 138.762  | 123.583  | 89.1008        | 0.0000  |
| V7 |  80 | I03.518 | 115.951  | 119.568  | 116.27   | 105.999  |  86.4683 | 52.8201        | 0.0000  |
| V6 |  80 | 91.6621 |  98.4053 |  99.2137 |  94.0461 |  82.4936 |  63.4715 | 35.7113        | 0.0000  |
| У5 |  80 | 84.7247 |  86.7936 |  84.8347 |  78.2063 |  66.4578 |  49.2124 | 26.5538        | 0.0000  |
|    |  80 | 80.4424 |  79.2089 |  75.1245 |  67.486  |  55.9185 |  40.3665 | 21.2915 0.0000 |         |
| Уз |  80 | 77.8354 |  74.4742 |  68.9677 |  60.6944 |  49.3635 |  35.0435 | 18.2459 0.0000 |         |
| V2 |  80 | 76.4244 |  71.8842 |  65.5772 |  56.96   |  45.7972 |  32.1981 | 16.6485        | 0.0000  |
|    |  80 | 75.9774 |  71.0605 |  64.4964 |  55.7707 |  44.667  |  31.3032 | 16.1500(       | 0.0000  |

Figure 10.21 u = u(x, y) for a mixed problem.

<!-- image -->

## Poisson's and Helmholtz's Equations

Consider Poisson's equation

<!-- formula-not-decoded -->

Using the notation gi,j = g(x;, yj), the generalization of formula (20) for solving (28) over the rectangular grid is

<!-- formula-not-decoded -->

## Consider Helmholtz's equation

<!-- formula-not-decoded -->

Using the notation fi, = f(xi, Yj), the generalization of formula (20) for solving (30) over the rectangular grid is

<!-- formula-not-decoded -->

These formulas are explored in greater detail in the exercises.

## Improvements

A modification of (8) that can be employed is the nine-point difference formula for Laplace's equation:

<!-- formula-not-decoded -->

The truncation error for the nine-point difference formula is of the order O (h4) when it is used to solve the Poisson or Helmholtz equation; thus there is no improvement if the nine-point difference formula is used instead of the five-point difference formula. However, when the nine-point formula is used to solve Laplace's equation V'u = 0. the truncation error is of the order O(h) and there is an advantage to using the ninepoint difference formula.

Program 10.4 (Dirichlet Method for Laplace's Equation). To approximate the with u(x, 0) = f(x), u(x, b) = f2(x), for 0 ≤ x ≤ a, and u(0, y) = f3(y), u(a. y) = f4(y), for 0 ≤ y ≤ b. It is assumed that Ax = Д = h and that integers , n and m exist so that a = nh and b= mh.

function U=dirich(f1,f2,f3,14, a, b, h, tol, max1)

```
%Input - f1,f2,f3,f4 are boundary functions input as strings % - a and b right end points of [0, al and [0, b] % - h step size % - tol is the tolerance %Output - U solution matrix; analogous to Table 10.6 /Initialize parameters and U n=fix (a/h)+1; m=fix(b/h) +1; ave= (a* (feval (†1, 0) +feval (f2,0)) ...
```

```
+b* (feval (f3,0) +feval (f4,0))) / (2*at2*b); U=ave*ones (д,m) ; %Boundary conditions U(1,1:) = feval (f3,0:h: (m-1)*1)'; U(1,1:m)= feval (f4,0:h: (m-1)*h) ' ; U(1:n, 1) =feval (f1,0:h: (n-1)*1) ; U(1:n, m) =feval (12,0:h: (0-1)*12) ; U (1,1)=(U(1,2) +U (2,1))/2; U (1,) = (U(1,m-1) +U(2, m)) / 2; U(I, 1) = (U(1-1, 1) +U (n, 2)) / 2; U(1, 11)=(U(n-1, m)+U(n, m-1))/2; %SOR parameter w=4/ (2+sgrt(4-(cos(pi/(n-1))+cos(pi/(m-1)))^2)); %Refine approximations and sweep operator throughout %the grid cnt=0; while((err>tol)&(cnt<=max1)) erI=0; for j=2:m-1 for i=2:n-1 Ie|x=(U(i,j+1)+U(i,j-1)+U(1+1,j)+U(1-1,j)-4*U(1.31) /A; U(i,j)=U(i, j)+reIx; if (err<=abs(relx)) err=abs(relx) ; end end cnt=cnt+1; i end U-flipud (U'):
```

## Exercises for Elliptic Equations

1. (a)
2. (b) Solve the equations in part (a) for pl, p2, P3, and pa.
2. (a) Determine the system of six equations in the six unknowns q1, 92, .... 96 for computing approximations for the harmonic function u(x, y) in the rectangle R = |(x, y) : O ≤ x ≤ 3,0 ≤ y ≤ 3) (see Figure 10.23). The boundary values are
4. (b) Solve the equations in part (a) for 91, 42,.... 96.
3. (a) Show that u(x, y) = ay sin(x) sinh(y) + b, sinh (x) sin(y) is a solution of La.
6. (b) Show that u(x, y) = an sin(nx) sinh(ny) + b, sinh(nx) sin(ry) is a solution of Laplace's equation for each positive integer n = 1,2,....
1. Let u(x, y) = x2 - y?. Determine the quantities u (x + h, y), u(x - h, y), u (x, y +h, nd u (x, y - 1), substitute them into equation (7), and simplif

```
и(x, O) = 10 и (О, y) = 70 and and и (х, 3) = 90 и (3, y) = 0 for 0<x < 3. for 0 < y <3.
```

<!-- image -->

```
u(x,3)=90 and u(x,0) =90 for 0<x <3. 4(0,y) = 70 and u(3,y) = 0 for 0 ≤ y < 3.
```

<!-- image -->

5. (a) Suppose that u has the formu(x.y) =ax?+bxy+ cy?+dx +ey+ f. Find a relationship among the coefficients which guarantees that uxr + Uyy = 0.
2. Find the coefficients of the polynomial u(x, y) given in part (a) that satisf the partial differential equation in part (a) and also the boundary condition: 4(x. D) = 0 and u(x, B) = 0.
3. (b) Suppose that u has the form given in part (a). Find a relationship among the coefficients which guarantees that 4xx+ 4yy=- 1.
4. Find the coefficients of the polynomial u(x, y) given in part (a) that satisfy the partial differential equation in part (b) and also the boundary conditions u(x.O) = 0 and u(x, B) = 0.
6. Solve 4xx tHyy = -4u over R= ((x, y) : 05x ≤ 1,0 ≤ y ≤ 1] with the boundary values

<!-- formula-not-decoded -->

7. Determine the system of four equations in four unknowns pl. p2, p2, and p4 for implementing the Laplace nine-point difference equation on the 4 × 4 grid shown in Figure 10.24.

## Algorithms and Programs

1. (a) Ise Program 10.4 to compute approximations for the harmonic function u (x, y 1 the rectangle R = 1(x, y) : 0 &lt; x &lt; 15.0 &lt; y &lt; 15: use h =05 Th boundary values are

<!-- formula-not-decoded -->

- Use the surf command to plot your approximation from part (a) and compare t with the exact solution u (x, y) = x4 - 6x-,2 + v4.
2. Modify Program 9.11 (Tridiagonal Systems) to solve a pentadiagonal system.
3. (a) Use a 5 x 5 grid similar to that in Example 10.5 and determine the system of nine equations in the nine unknowns pl, p2, p3, ..., p9 for computing approximations for the harmonic function u(x, y) in the rectangle R = (x. )) : D = × ≤ 4,0 ≤ y = 4). The boundary values are

<!-- formula-not-decoded -->

- (b) Use your modification of Program 9.11 to solve for pl. p2..... pa.
- (d) Use a 9 x 9 grid similar to that in Example 10.7 and Program 10.4 to solve for the approximations.
- (c) Use Program 10.4 to solve for the approximations.
4. (a) Use a 5 × 5 grid similar to that in Example 10.6 and determine the system of 12 equations in the 12 unknowns 41, 42, ..., 412 for computing approximations for the harmonic function u(x, y) in the rectangle R = ((x, y) : 0 ≤ x ≤ 4, O ≤ y ≤ 4). The boundary values are

<!-- formula-not-decoded -->

- (b) Use your modification of Program 9.11 to solve for q1, 92,.... 912.
- (d) Use a 9 × 9 grid similar to that in Example 10.8 and a modification of Program 10.4 to solve for the approximations.
- (e) Modify Program 10.4 to solve for the approximations.
5. (a) Using a 5 × 5 grid, derive the nine equations involving the nine unknowns pi. p2, P3,.... po for computing approximations for the solution u (x, y) to Poisson's equation with g(x, y) = 2 in the rectangle R = |(x, y) : 0 ≤ x ≤ 1. 0 ≤ y ≤ 1). The boundary values are

<!-- formula-not-decoded -->

- (b) Use your modification of Program 9.11 to solve for pi. pz,.... p9.
- (d) Use a 9 × 9 grid and your modification of Program 10.4 to solve for the approximations.
- (c) Modify Program 10.4 to solve for the approximations.
6. (8) Using a 5 x 5 grid, derive the nine equations involving the nine unknowns pi, P2, P3..... ps for computing approximations for the solution u (x, y) to Poisson's equation with g(x, y) = y in the rectangle R = ((x. y) : 0 &lt; x &lt; 1. O ≤ y ≤ 1). The boundary values are

<!-- formula-not-decoded -->

- Use your modification of Program 9.11 to solve for p1, p2,.... pg.
- Modify Program 10.4 to solve for the approximations.
- Use a 9 × 9 grid and your modification of Program 10.4 to solve for the approx-

<!-- image -->

## Eigenvalues and Eigenvectors

The design of certain engineering systems involves the maximum stress theory of fuilure. This theory is based on the assumption that the maximum principal stress acting on a body determines its failure. The related mathematical result is the principal axes theorem for a linear transformation Y = AX. In two dimensions there exists hisis vectors V1 and U2 so that the effect of this transformation is to stretch space in the directions parallel to U, and U2 by the amount 21 and 22, respectively. Consider the symmetric matrix

<!-- formula-not-decoded -->

Figure 11.1 (a) Preimages U1 = [3 1]' and /2 = [-1 3]' for the transformation Y = AX. (b) The image vectors V, = AU, = [I2 4]and V2=AV¿=[-2 6]:

<!-- image -->

the principal directions are U1 = 3 1] and Uz = [-1 3], with corresponding eigenvalues 21 = 4 and 22: = [⅞ = [½ = ; 2, respectively. Images of these vectors are V1 = [-= 6l = 21-1 3l. This transformation stretches the quarter-circle shown in Figure 11.1(a) into the quarter ellipse shown in Figure 11.11(b).

## 11.1 Homogeneous Systems: The Eigenvalue Problem

## Background

We will now review some ideas from linear algebra. Proofs of the theorems are either left as exercises or can be found in any standard text on linear algebra (see Reference [132]).

In Chapter 3 we saw how to solve n linear equations in n unknowns. It was assumed that the determinant of the matrix was nonzero and hence that the solution was unique. In the case of a homogeneous system AX = 0, if det(A) # O, the unique solution is the trivial solution X = 0. If det(A) = 0, there exist nontrivial solutions to 4X = 0. Suppose that det (A) = 0, and consider solutions to the homogeneous linea system

<!-- formula-not-decoded -->

The system of equations (1) always has the trivial solution x1 = 0,x2 = 0,...xn = 0. Gaussian elimination can be used to obtain a solution by forming a set of relationships between the variables.

Example 11.1. Find the nontrivial solutions to the homogeneous system

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Use Gaussian elimination to eliminate x1 and the result is

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Since the third equation is a multiple of the second equation, this system reduces to two equations in three unknowns:

<!-- formula-not-decoded -->

We can select one unknown and use it as a parameter. For instance, let x3 = 1: then the second equation implies that x2 = i and the first equation is used to compute x1 = -1 Therefore, the solution can be expressed as the set of relations:

<!-- formula-not-decoded -->

where z is any real number.

<!-- formula-not-decoded -->

mplies that c1 = 0, cz = O, .... Cn = 0. If the vectors are not linearly independen hey are said to be linearly dependent. In other words, the vectors are linearly deper dent if there exists a set of numbers {cr, c2,.... cn) not all zero, such that equation (2) holds.

Two vectors in f? are linearly independent if and only if they are not parallel. Three vectors in 173 are linearly independent if and only if they do not lie in the same heorem 11.1. The vectors U1. Uz,.... Un are linearly dependent it and only it! ast one of them is a linear combination of the others

A desirable feature for a vector space is the ability to express each vector as a linear combination of vectors chosen from a small subset of vectors. This motivates the next definition.

<!-- formula-not-decoded -->

as shown in equation (3).

Theorem 11.3. Let Ki, K2, ..., Km be vectors in 9".

- (4) If m &gt; n, then the vectors are linearly independent.
- (5) If m = n, the vectors are linearly dependent if and only if det (K) = 0, where K = [K: Kz ... Km].

## Eigenvalues

Applications of mathematics sometimes encounter the following equations: What are the singularities of A - il, where 2 is a parameter? What is the behavior of the sequence of vectors (A' Xo)jEn? What are the geometric features of a linear trans formation? Solutions for problems in many different disciplines, such as economics, engineering, and physics, can involve ideas related to these equations. The theory of eigenvalues and eigenvectors is powerful enough to help solve these otherwise in tractable problems.

Let A be a square matrix of dimension n x n and let X be a vector of dimension n. The product Y = AX can be viewed as a linear transformation from n-dimensional space into itself. We want to find scalars 2 for which there exists a nonzero vector X such that

<!-- formula-not-decoded -->

that is, the linear transformation T(X) = AX maps X onto the multiple 2 X. When this occurs, we call X an eigenvector that corresponds to the eigenvalue 1, and together they form the eigenpair 2, X for A. In general, the scalar à and vector X can involve complex numbers. For simplicity, most of our illustrations will involve real calculations. However, the techniques are easily extended to the complex case. The identity matrix 1 can be used to express equation (6) as AX = 2IX, which is then rewritten in the standard form for a linear system as

<!-- formula-not-decoded -->

The significance of equation (7) is that the product of the matrix (A - 2I) and the nonzero vector X' is the zero vector! According to Theorem 3.5, this linear system has nontrivial solutions if and only if the matrix A - 2T is singular, that is.

<!-- formula-not-decoded -->

This determinant can be written in the form

<!-- formula-not-decoded -->

When the determinant in (9) is expanded, it becomes a polynomial of degree n, which is called the characteristic polynomial

<!-- formula-not-decoded -->

There exist exactly n roots (not necessarily distinct) of a polynomial of degree n. Each root 2 can be substituted into equation (7) to obtain an underdetermined system of equations that has a corresponding nontrivial solution vector X. If 2 is real, a real eigenvector X can be constructed. For emphasis, we state the following definitions.

Definition 11.3 (Eigenvalue). If A is an n x n real matrix, then its n eigenvalues 21, 1z...., An are the real and complex roots of the characteristic polynomial

<!-- formula-not-decoded -->

Definition 11.4 (Eigenvector). "If 2 is an eigenvalue of A and the nonzero vector V has the property that

<!-- formula-not-decoded -->

then V is called an eigenvector of A corresponding to the eigenvalue i.

The characteristic polynomial (11) can be factored in the form

<!-- formula-not-decoded -->

where my is called the multiplicity of the eigenvalue 1j. The sum of the multiplicities of all eigenvalues is n: that is,

<!-- formula-not-decoded -->

The next three results concern the existence of eigenvectors.

Theorem 11.4. (a) For each distinct eigenvalue 2 there exists at least one eigenvector V corresponding to 1.

(b) If X has multiplicity r, then there exist at most r linearly independent eigenvectors VI, Vz,....V, that correspond to i.

Theorem 11.5. Suppose that A is a square matrix and 21, Az. ..., Ax are distinct eigenvalues of A, with associated eigenvectors V1, V2, ..., Vx, respectively; then (VI, V2,.... Vx) is a set of linearly independent vectors.

Theorem 11.6. If the eigenvalues of the n x n matrix A are all distinct, then there exist n eigenvectors V;, for j = 1,2, ...,n.

Theorem 11.4 is usually applied for hand computations in the following manner. The eigenvalue à of multiplicity r ≥ 1 is substituted into the equation

<!-- formula-not-decoded -->

Then Gaussian elimination can be performed to obtain the Gauss reduced form, which will involve n - k equations in n unknowns, where 1 ≤ * ≤ r. Hence there are k free variables to choose. The free variables can be selected in a judicious manner 1o produce k linearly independent solution vectors V1. V2,..., V, that correspond to i..

Example 11.2. Find the eigenpairs 2j, V; for the matrix

<!-- formula-not-decoded -->

Also, show that the eigenvectors are linearly independent.

The characteristic equation det (A - 2/) = 0 is

<!-- formula-not-decoded -->

which can be written as - (1 - 1) (2 - 3) (1 - 4) = 0. Therefore, the three eigenvalues are 21 = 1, 22 = 3, and 13 = 4.

Case (i): Substitute À; = 1 into equation (14) and obtain

<!-- formula-not-decoded -->

Since the sum of the first equation plus two times the second equation plus the third equation is identically zero, the system can be reduced to two equations in three unknowns:

<!-- formula-not-decoded -->

Choose ×2 = 2a. where a is an arbitrary constant; then the first and second equations are used to compute x! = a and x3 = a, respectively. Thus the first eigenpair is 2i= 1 Vi = [a 2a al'=a[1 2 1].

Case (ti): Substirute 12 = 3 into equation (14) and obtain

<!-- formula-not-decoded -->

This is equivalent to the system of two equations

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

This is equivalent to the two equations

<!-- formula-not-decoded -->

Choose x3 = c, where c is a constant, then use the second equation to compute x2 = -C: Then use the first equation to get x1 = c. Thus the third eigenpair is 13 = 4, V3 =

However be he at to are engie pro near afps and use Theorem 11 3. Form the determinant

<!-- formula-not-decoded -->

Since det([V, V. V3]) # 0, Theorem 11.3 implies that the vectors V1, V2, and V3 are

FASTE

<!-- formula-not-decoded -->

In general, the left eigenvector Y is not equal to the right eigenvector V. However, if A is real and metric=4), then

<!-- formula-not-decoded -->

Therefore, the right eigenvector V is a left eigenvector when A is symmetric. In the remainder of the book we consider only right eigenvectors.

An eigenvector V is unique only up to a constant multiple. Suppose that c is a scalar; then the following calculation shows that cV is an eigenvector:

<!-- formula-not-decoded -->

the following ways. Use one of the vector norms wig ways. Use one ce of eveueress, ve normalize the eigenvector in one of

<!-- formula-not-decoded -->

or

<!-- formula-not-decoded -->

and require that either || X|lo = 1 or || X||2 = 1.

## Diagonalizability

The eigenvalue situation is easiest to undersland for a diagonal matrix D that has the form

<!-- formula-not-decoded -->

Let E, = [0 0 ... 0 1 0 ...O]'be the standard hase vector, where the ith component is 1 and all other components are O. Then

<!-- formula-not-decoded -->

which implies that the eigenpairs of D are 4j, Ej for j = 1,2, ..., n. It is desirable to invent a simple way of transforming the matrix A into diagonal form so that the eigenvalues are left invariant. This is the motivation for the following definition.

Definition 11.5. Two n x n matrices 4 and B are said to be similar if there exists a nonsingular matrix K so that

<!-- formula-not-decoded -->

Theorem 11.7. Suppose that A and B are similar matrices and that i is an eigenvalue of A with corresponding eigenvector V. Then 1 is also an eigenvalue of B. If K-'AK = B, then Y = K-IV is an eigenvector of B associated with the eigen-

An n x n matrix A is called diagonalizable if it is similar to a diagonal matrix. The next theorem illuminates the intimate role of eigenvectors in this process.

heorem 11.8 (Diagonalization). The matrix A is similar to a diagonal matrix D d only if it has n linearly independent eigenvectors. If A is similar to D, th

<!-- formula-not-decoded -->

where the n eigenpairs are 2j: Vj, for j = 1, 2,...,n.

Theorem 11.8 implies that every matrix A that has n distinct eigenvalues is diagonalizable.

Example 11.3. Show that the following matrix is diagonalizable.

<!-- formula-not-decoded -->

In Example 11.2 we found the eigenvalues 1, = 1, 12 = 3, and 23 = 4 and the matrix of eigenvectors

The inverse matrix V-I is

<!-- formula-not-decoded -->

It is left to the reader to check the details in computing the product in (24):

<!-- formula-not-decoded -->

Hence we have shown that A can be diagonalized; thatis, V-LAV = D = diag(1, 3,4).=

A more general result relating the structure of a matrix to its eigenvalues is the following theorem.

Theorem 11.9 (Schur). Suppose that A is an arbitrary n x n matrix. A nonsingular matrix P exists with the property that T = P-'AP, where T is an upper-triangular matrix whose diagonal entries consist of the eigenvalues of A.

Certain types of structural analysis in engineering require that a basis of 1k" be selected that consists of the eigenvectors of A. This choice makes it easier to visualize how space is transformed by the mapping Y = T(X) = AX. Recall that the eigenpair 2j, Vj has the property that T maps V j onto the multiple of 1; Vj. This characteristic is exploited in the following theorem.

Theorem 11.10. Suppose that A is an n xin matrix that possesses n linearly independent eigenpairs 2;, V; for, j = 1,2, ...,n; then any vector X in *" has a unique representation as a linear combination of the eigenvectors:

<!-- formula-not-decoded -->

The linear transformation T(X) = AX maps X onto the vector

<!-- formula-not-decoded -->

Example 11.4. Suppose that the 3 × 3 matrix A has eigenvalues 11 = 2, 12 = -1. and 23 = 4, which correspond to the eigenvectors V, = [i 2 -21, V2 = -2 1 11. and V3 = |1 3 -4, respectively. If X = [-1 2 I], find the image of X under the mappıng T(X) = AY

We must first express X as a lincar combination of the eigenvectors. This is acconplished by solving the equation

for c1, c2, and c3. Observe that this is equivalent to solving the linear system

<!-- formula-not-decoded -->

The solution is cy = 2, c2 = 1, and c3 = -1. Using Definition 11.4, for eigenvectors. T (X) is found by the computation

<!-- formula-not-decoded -->

## Virtues of Symmetry

There is no easy way to determine how many linearly independent eigenvectors a matrix possesses without resorting to using the most effective algorithms in a professional software package such as EISPACK or MATLAB. However, it is known that a real symmetric matrix has n real eigenvectors and that for each eigenvalue of multiplicity m; there corresponds m ; linearly independent eigenvectors. Hence every real symmetric matrix is diagonalizable.

Definition 11.6 (Orthogonal). A set of vectors (V1, Vz, ..., Vn) is said to be orthogonal provided that

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

Theorem 11.11. An orthonormal set of vectors is linearly independent.

Remark. The zero vector cannot belong to an orthonormal set of vectors.

Definition 11.8 (Orthogonal Matrix). An n x n matrix A is said to be orthogonal provided that A' is the inverse of A; that is,

<!-- formula-not-decoded -->

which is equivalent to

<!-- formula-not-decoded -->

Also, Al is orthogonal if and only if the columns (and rows) of A form a set of orthonormal vectors.

Theorem 11.12. If A is a real symmetric matrix, there exists an orthogonal matrix K such that

<!-- formula-not-decoded -->

where D is a diagonal matrix consisting of the eigenvalues of A.

Corollary 11.1. If A is an n x n real symmetric matrix, there exist n linearly indeendent eigenvectors for A, and they form an orthogonal set

Corollary 11.2. The cigenvalues of a real symmetric matrix are all real numbers.

Theorem 11.13. Eigenvectors corresponding to distinct eigenvalues of a symmetric matrix are orthogonal.

Theorem 11.14. A symmetric matrix A is positive definite if and only if ail the eigenvalues of A are positive.

## Estimates for the Size of Eigenvalues

It is useful to find a bound for the magnitude of the eigenvalues of A. The following results will give some insights.

Definition 11.9 (Matrix Norm). Let ||X|| be a vector norm. Then a corresponding natural matrix norm is

<!-- formula-not-decoded -->

For the norm || Allo the following formula holds:

<!-- formula-not-decoded -->

Theorem 11.15. If 2 is any eigenvalue of A, then

<!-- formula-not-decoded -->

for any natural matrix norm ||All.

Theorem 11.16 (Gerschgorin's Circle Theorem). Assume that A is an n xn matrix and let C; denote the disk in the complex plane with center a jj and radius

<!-- formula-not-decoded -->

that is, Cj consists of all complex numbers z = x + iy such that

<!-- formula-not-decoded -->

If S = U"-, Ci, then all the eigenvalues of A lie in the set S. Moreover, the union of any k of these disks that do not intersect the remaining n - k must contain precisely * (counting multiplicities) of the eigenvalues.

Theorem 11.17 (Spectral Radius Theorem). Let A be a symmetric matrix. The spectral radius of A is |Allz and obeys the relationship

<!-- formula-not-decoded -->

## An Overview of Methods

have complex eigenvalues and eigenvectors.

1 and tadics ta poses or Diato technique be obe red ecater o and he first few subdominant eigenvectors. For real unsymmetric matrices, Householder' nethod is used to produce a Hessenberg matrix, followed by the LR or OR algorithm

## Exercises for Homogeneous Systems: The Eigenvalue Problem

1. For each of the following matrices find (i) the characteristic polynomial p(2), (ii) the igenvalues, and (il) an cigenvector for each eigenvalue
2. Determine the spectral radius of each of the matrices in Exercise I.

<!-- formula-not-decoded -->

3. Determine the l'll and | llo norms of each of the matrices in Exercise 1.
- (a) For any fixed A, show tha

<!-- formula-not-decoded -->

is an orthogonal matrix.

Remark. The matrix R is called a rotation matrix.

- (b) Determine all values of e for which all the eigenvalues of R are real.
5. In Section 3.2 the plane rotations Rx (a), Ry (B), and R. (r) were introduced.
- (a) For any fixed a, B, and y, show that Rx (a), Ry (B), and Ri(y), respectively re orthogonal matrices
- (b) Determine all values of a, B, and y for which all the eigenvalues of R. (a). Ry (B), and R. (y), respectively, are real

- (b) Show that the cigenvalues of A are 41 = a + 4 and iz = a - 1.
- (c) Show that the eigenvectors of A are V, = [2 ll' and Va = -1 2]'.
8. Assume that 1, V form an eigenpair of the matrix A. If k is a positive integer, prove that 2*, V are an eigenpair of the matrix A*.
9. Suppose that V is an eigenvector of A that corresponds to the eigenvalue 1 = 3. Prove that 1 = 9 is an eigenvalue of the matrix A? corresponding to V.
10. Suppose that V is an eigenvector of A thar corresponds to the eigenvalue 2 = 2 Prove that 2 = 4 is an eigenvalue of the matrix A-' corresponding to V.
12. Let A be an n x n square matrix with characteristic polynomial p(1) given by

<!-- formula-not-decoded -->

- (a) Show that the constant term of p(2) is Cn = (- 1)" det(A).
- Show that the coefficient of 2"- is c1=-(all +022+...+ann).
13. Assume that A is similar to a diagonal matrix; that is

<!-- formula-not-decoded -->

If k is a positive integer, prove that

## 11.2 Power Method

We now describe the power method for computing the dominant eigenpair. Its extension to the inverse power method is practical for finding any eigenvalue provided that a good initial approximation is known. Some schemes for finding eigenvalues use other methods that converge fast, but have limited precision. The inverse power method is then invoked to refine the numerical values and gain full precision. To discuss the situation, we will need the following definitions.

Definition 11.10. If 2, is an eigenvalue of A that is larger in absolute value than any other eigenvalue, it is called the dominant eigenvalue. An eigenvector V , corresponding to 2y is called a dominant eigenvector.

Definition 11.11. An eigenvector V is said to be normalized if the coordinate of largest magnitude is equal to unity (i.e., the largest coordinate in the vector V is the number 1)

It is easy to normalize an eigenvector [v1 V2 ... Un] by forming a new vector V = (1/C)[21 Uz Un], where c = v; and |vj| = maxi sisnilval).

Suppose that the matrix A has a dominant eigenvalue à and that there is a unique normalized eigenvector V that corresponds to 2. This eigenpair i, V can be found by the following iterative procedure called the power method. Start with the vector

<!-- formula-not-decoded -->

Generate the sequence (k} recursively, using

<!-- formula-not-decoded -->

where ck+1 is the coordinate of Yk of largest magnitude (in the case of a tie, choose the coordinate that comes first). The sequences (k} and (cx) will converge to V and

<!-- formula-not-decoded -->

chosen. Remark. If Xo is an eigenvector and Xo # V, then some other starting vector must be

For the malis. Use the power method to find the dominant eigenalue and eigenector

<!-- formula-not-decoded -->

Start with Xo = [1 1 1]' and use the formulas in (2) to generate the sequence ‹ ectors | Xx) and constants (cx). The first iteracion produce

<!-- formula-not-decoded -->

The second iteration produces

Table 11.1 Power Method Used in Example 11.5 to Find the Normalized Dominant Eigenvector V = [} } 1]' and Corresponding Eigenyalue 1 = 4

| AXk =                    |                                                                                    | CK+1Xx+1   |             |
|--------------------------|------------------------------------------------------------------------------------|------------|-------------|
| AXo = [6.000000 8.000000 | 12.00000] = 12.00000[0.500000 0.666667                                             |            |             |
| AX1 = [2.333333 3.333333 | 5.3333331 = 5.333333[0.437500 0.625000                                             |            | 1]' = c2X=  |
|                          | AX2 = [1.875000 2.750000 4.500000]' = 4.500000[0.416667 0.611111 1]' = c3X;        |            |             |
| AX3 = (1.722222          | 2.555556 4.222222]' = 4.222222[0.407895 0.605263                                   |            | 1]' = c4X4  |
| AX4 = [1.657895          | 2.473684 4.105263] = 4.105263&#124;0.403846 0.602564                               |            | 1] = c5X5   |
| AX5 = [1.628205          | 2.435897 4.051282&#124; = 4.051282[0.401899                                        | 0.601266   | 1] = c6X6   |
| AX6 = [1.613924          | 2.417722 4.025316] = 4.025316[0.400943                                             | 0.600629   | 1] = c7X7   |
| AX7 = [1.606918          | 2.408805 4.012579]' = 4.012579[0.400470                                            | 0.600313   | 11' = c8Xg  |
| AXg = [1.603448          | 2.404389 4.006270]' = 4.006270[0.400235                                            | 0.600156   | l] = coXy   |
| AXg = [1.601721          | 2.402191 4.003130]' = 4.003130[0.400117                                            | 0.600078   | 1T = c10X10 |
|                          | AXIO = 11.600860 2401095 4.001564&#124; = 4.0015640.400059 0.600039 1/ = CU*&#124; |            |             |

Iteration generates the sequence (Xx) (where Xx is a normalized vector):

The sequence of vectors converges to V = [} } I], and the sequence of constants converges to 2 = 4 (see Table 11.1). It can be proved that the rate of convergence is

Theorem 11.18 (Power Method). Assume that the n x r matrix A has n distinct eigenvalues 21. d2,..., An and that they are ordered in decreasing magnitude; that is,

<!-- formula-not-decoded -->

If Xo is chosen appropriately, then the sequences (Xx = [× (*) x(*) (ck) generated recursively by

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

will converge to the dominant eigenvector V 1 and eigenvalue 21, respectively. That is,

<!-- formula-not-decoded -->

Proof. Since A has n eigenvalues, there are n corresponding eigenvectors V j, for j = 1, 2, .... n, that are linearly independent, normalized, and form a basis for ndimensional space. Hence the starting vector Xo can be expressed as the linear combination

<!-- formula-not-decoded -->

sume that the coordinates of o araces so in au cha. *n] was chosen in such a manner that b1 # O. Also, Isjsn||x;|} = 1. Becaus (V)))=, are eigenvectors of A, the multiplication AXo, followed by normalization, produces

<!-- formula-not-decoded -->

After k iterations we arrive at

(11)

<!-- formula-not-decoded -->

Since we assurned that |2; I/|21| &lt; 1 for each j = 2, 3, 3,.... n, we have

<!-- formula-not-decoded -->

## Hence it follows that

<!-- formula-not-decoded -->

We have required that both k and V, be normalized and their largest component be 1. Hence the limiting vector on the left side of (13) will be normalized, with its largest component being 1. Consequently, the limit of the scalar multiple of V, on the right side of (13) exists and its value must be 1; that is,

<!-- formula-not-decoded -->

Therefore, the sequence of vectors (X) converges to the dominant eigenvector:

<!-- formula-not-decoded -->

Replacing k with k - 1 in the terms of the sequence in (14) yields

<!-- formula-not-decoded -->

and dividing both sides of this result into (14) yields

<!-- formula-not-decoded -->

Therefore, the sequence of constants (ck) converges to the dominant eigenvalue:

<!-- formula-not-decoded -->

and the proof of the theorem is complete.

## Speed of Convergence

In the light of equation (12) we see that the coefficient of V; in Xx goes to zero in proportion to (2/2,* and that the speed of convergence of (k) to V, is governed by the terms (22/2, jk. Consequently, the rate of convergence is linear. Similarly, the

•

ble 11.2 Comparison of the Rate of Convergence of the Power Method and Acceleration o he Power Method Using Aitken's 4? Techniqu

|                                                | Ex*k                                                                        | Ex*k       | Ex*k   |
|------------------------------------------------|-----------------------------------------------------------------------------|------------|--------|
| c1X1 = 12.000000(0.5000000 0.6666667           | 11: 4.3809524[0.4062500 0.6041667                                           |            |        |
| c2X2 =5.333333310.4375000 0.6250000            | 1]: 4.0833333[0.4015152 0.6010101                                           | 11' = 62X2 |        |
| сзХз = 4.5000000[0.4166667 0.611&#124;1&#124;1 | IT: 4.0202020[0.4003759 0.6002506                                           |            |        |
| с4Xд =4.2222222[0.4078947 0.6052632            | 1]: 4.0050125[0.4000938 0.6000625                                           | 1] =28+    |        |
| c5X5 =4.1052632/0.4038462 0.602564]            | 11: 40012508[0.4000234 0.6000156                                            |            |        |
| 6X6 = 4.051282110.4018987 0.6012658            | 1]: 4.0003125[0.4000059 0.6000039                                           | 1]' = E6X6 |        |
| 57*7=4.0253165[0.4009434 0.6006289             | 1]: 4.0000781[0.4000015 0.6000010                                           | 1l'=       |        |
|                                                | 8X8=4.012578610.4004702 0.6003135 1]: 4.0000195[0.4000004 0.6000002         | 1l= î8Xs   |        |
| cqg =4.0062696[0.4002347 0.6001565             | 11: 4.000004[0.400000106000001                                              | 1 = CoXc   |        |
|                                                | C10X10=4.003129910.4001173 0.6000782 II: 4.0000012&#124;0.4000000 0.6000000 |            |        |

convergence of the sequence of constants (ck) 10 2, is linear. The Aitken 42 method can be used for any linearly convergent sequence ( Pk) to form a new sequence

<!-- formula-not-decoded -->

that converges faster. In Example 11.4 this Aitken 42 method can be applied to speed

## Shifted-inverse Power Method

We will now discuss the shifted inverse power method. It requires a good starting approximation for an eigenvalue, and then iteration is used to obtain a precise solution Other procedures such as the QM and Given's method are used first to obtain the Our illustrations will focus on the case where the eigenvalues are distinct. The shifted

Theorem 11.19 (Shifting Eigenvalues). Suppose that 2, V is an eigenpair of A. If a is any constant, then 2 - a, V is an eigenpair of the matrix A - al.

Theorem 11.20 (Inverse Eigenvalues). Suppose that 1, V is an eigenpair of A. If 2 ‡ 0, then 1/2, V is an eigenpair of the matrix A-!

Figure 11.2 The location of a for the shifted-inverse power method.

<!-- image -->

Theorem 11.21. Suppose that 2, V is an eigenpair of A. If a # 1, then 1/(2 - a), V is an eigenpair of the matrix (A - al)-!.

Theorem 11.22 (Shifted-inverse Power Method). Assume that the n x n matrix A has distinct eigenvalues 21, À2, ..., An and consider the eigenvalue 2j. constant a can be chosen so that M1 = 1/(2, - a) is the dominant eigenvalue of (A - al)-!. Furthermore, if Xo is chosen appropriately, then the sequences {Xx = 1× (*) x (k) ... **]) and (ck) are generated recursively by

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

will converge to the dominant eigenpair 41, V; of the matrix (A - aI) -'. Finally. the corresponding eigenvalue for the matrix A is given by the calculation

<!-- formula-not-decoded -->

Remark. For practical implementations of Theorem 11.22, a linear system solver is used to compute Yk in each step by solving the linear system (A - aI)Yx = Xx.

Proof. Without loss of generality, we may assume that 11 &lt; 22 &lt; ... &lt; An. Select a number a (a # 2 ;) that is closer to 2, than any of the other eigenvalues (see Figure 11.2), that is,

<!-- formula-not-decoded -->

According to Theorem 11.21, 1/(2j - a), V is an eigenpair of the matrix (A - al)-. · Relation (21) implies that 1/12, - a| &lt; 1/11; - al for each i # j so that 111 = 1/(2; - a) is the dominant eigenvalue of the matrix (A - al) =1, The shifted-inverse power method uses a modification of the power method to determine the eigenpair 41, Vj. Then the calculation 2j = 1/M1 + a produces the desired eigenvalue of the matrix A.

Table 11.3 Shifted-inverse Power Method for the Matrix (A - 4.21) -' in Example 11.6: Convergence to the Eigenvector V = [3 } 1] and u1 = -5

| (A-al)-Xx = C*+1Xk+1                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| (A - aI) -' Xo = - 23.18181818 [0.4117647059 0.6078431373 11 = c1X1 (A - al) - 'X, = -5.356506239 10.4009983361 0.600665557411'=c2X2 (A-al)-&#124;X2 = -5.030252609 [0.4000902120 0.6000601413 11' = c3*3 (A - aI)-'X3 = - 5.002733697 [0.4000081966 0.6000054644 1]' = c4X4 (A-dI)- X4 = -5.000248382 [0.4000007451 0.6000004967 1]' = c5X5 (A-aI)-Xs =-5.000022579 [0.4000000677 0.6000000452 1] = c6X6 (A-dI)Xo=-5.000002053 10.4000000062 0.6000000041 1] =57X7 (1-a1)-X=-5.000000187 [O.4000000006 0.6000000004 1j = c8X8 (A-al)-X8=-5.000000017 [O.4000000001 0.6000000000 11' = caX, |

Example 11.6. Employ the shifted-inverse power method to find the eigenpairs of the matrix

<!-- formula-not-decoded -->

Use the fact that the eigenvalues of A are 21 = 4, 2z = 2, and 13 = 1, and select an appropriate a and starting vector for each case.

No Case i'ir. Orshe ermename i A 4 We select a the 2 and th 4, we select a = 4.2 and the starting vecto

<!-- formula-not-decoded -->

and get the vector Yo = [-9.545454545 - 14.09090909 -23.18181818]. Then com. pute c1 = -23.18181818 and X1 = [0.4117647059 0.6078431373 I]'. Iteration generates the values given in Table 11.3. The sequence (cx) converges to 41 = -5, which is the dominant eigenvalue of (A - 4.21) ', and (X/| converges to Vi = [3 3 1]. The eigenvalue 1, of A is given by the computation 2, = 1/u| +a = 1/(-5)÷4.2 = -0.2÷4.2 = 4.

Case (it): For the eigenvalue 2z = 2, we select a = 2.1 and the starting vector Xo = [1 1 1]. Form the matrix A - 2.17, compute the solution to

<!-- formula-not-decoded -->

and obtain the vector Yo = [11.05263158 21.57894737 42.63157895]'. Then c1 = 42.63157895 and vector X1 = [0.2592592593 0.5061728395 1]. Iteration produces the

```
(A -al) 'Xx= CK+1Xx+1 42.63157895 [0.2592592593 0.5061728395 1/ = q1X1 (A - al)-'X: = -9.350227420 [0.2494788047 D.4996525365 1]' =c2X2 (A -al)-X2 = - 10.03657511 [0.2500273314 0.5000182209 1] = cX3 (A - aI)-'X: = -9.998082009 [0.2499985612 0.4999990408 11' =c4X4 (A - al) -'X4 = -10.00010097 [0.2500000757 0.5000000505 11' =cg.Xs (A - dI) -'Xs = - 9.999994686 |0.2499999960 0.4999999973 11' = c6X6 (4-al)X = -10.00000028 [0.2500000002 0.50000001 !| = c7X7
```

Table 11.4 Shifted-inverse Power Method for the Matrix (A - 2.17) -' in Example 11.6: Convergence to the Dominant Eigenvector V = La § 1j and 111=-10

```
Table 11.5 Shifted-inverse Power Method for the Matrix (A - 0.8751) -' in Example 11.6: Convergence to the Dominant Eigenvector V = [$ { 1] and 41 = 8 (A- al)-'Xx = C*+1XX+1 (A - at) - Xo = -- 30.40000000 [O.5052631579 0.4947368421 11=0x (A - x7)-'X, = 8.404210526 [0.5002004008 0.4997995992 11' = c2X2 (A-xI)-X= = 8.015390782 [0.5000080006 0.4999919994 1]' = c3X3 (A - «I) -'X; = 8.000614449 [0.5000003200 0.499999680011 = c4X4 (A-al)-X, = 8.000024576 [0.5000000128 0.4999999872 1] = c5Xs (A-@I) -'Xs = 8.000000983 [0.5000000005 0.4999999995 11' = c6X6 (A-al)g = 8.000000039 [0.5000000000 0.5000000000 1/=c7Xy
```

```
values given in Table 11.4. The dominant eigenvalue of (A - 2.17) -' is u1 = - 10, and the eigenpair of the matrix A is 12 = 1/(-10) + 2.1 = - 0.1 + 2.1 = 2 and V2 = [4 | 1]. For the eigenvalue 13 = 1, we select a = 0.875 and the starting vector Xo = [O 1 1]'. Iteration produces the values given in Table. 11.5. The dominant eigenvalue of (A - 0.8751) -' is u1 = 8, and the eigenpair of matrix A is 13 = 1/8 + 0.875 = 0.125 + 0.875 = 1 and V3 = [} | 1]. The sequence (k) of vectors with the starting vector (O 1 1]' converged in seven iterations. (Computational difficulties were encountered when Xo = [1 1 I]' was used, and convergence took significantly longer.)
```

```
Program 11.1 (Power Method). To compute the dominant eigenvalue 21 and its have the dominance deny 0 > 0 2 ×
```

```
associated eigenvector V , for the n xn matrix A. It is assumed that the n eigenvalues function [lambda, V] =power 1 (A,X, epsilon, max 1)
```

```
- A is an nx matrix - X is the nx1 starting vector - epsilon is the tolerance - maxl is the maximum number of iterations %Output - lambda is the dominant eigenvalue - V is the dominant eigenvector %Initialize parameters lambda=0; cnt=0; erI=1; state=1; while ((cnt<=max1)&(state==1)) Y=A*X; %Normalize Y [m j]=max (abs(Y)) ; c1=t: dc=abs (lambda-c1) ; y=(1/c1)*Y; %Update X and lambda and check for convergence dv=norm (X-Y) ; err=max (dc,dv); X=Y; lambda=c1; state=0; if (err>epsilon) state=1; end cnt=cnt+1; end V=X;
```

```
Program 11.2 (Shifted-inverse Power Method). To compute the dominant eigenvalue 2j and its associated eigenvector V ; for the n x n matrix A. It is assumed that
```

```
%Input - A is an uxn matrix - X is the nx1 starting vector - alpha is the given shift - epsilon is the tolerance %Output - lambda is the dominant eigenvalue
```

```
the n eigenvalues have the property i, < 2z < .... in and that a is a real number such that 12; -al < 12; -al, for each i =1,2,..; -1, j+ 1,....n. function [lambda, V]=invpow (A,X, alpha, epsilon, max1) - maxi is the maximum number of iterations
```

```
% - V is the dominant eigenvector Initialize the matrix A-alphaI and parameters [n n]=size (A) ; A-A-alphateye (n) ; lambda=0; cut=0; err=1; state=1; while ((cnt<=max1)&(state==1)) %Solve system AY=X Y=A\X; %Normalize Y [m j]=max (abs (Y)) ; c1=m; dc=abs (lambda-c1) ; y=(1/c1)*Y; %Update X and lambda and check for convergence dv=norm (X-Y) ; err=max(dc,dv); X=Y; lambda=c1; state=0; if (eri>epsilon) state=1; end cnt=cnt+1; end 1ambda=alpha+1/c1; V=X;
```

## Exercises for Power Method

1. Let i, V be an eigenpair of A. If a is any constant, show that i - a, V is an eigenpair
2. of the matrix A - al.
2. Let 1, V be an eigenpair of A. If d # O, show that 1/2, V is an eigenpair of the
4. matrix A-!.
3. Let 2, V be an eigenpair of A. If a # 2, show that 1/(2 -- a), V is an eigenpair of the matrix (A - aT)-!.
4. Deflation techniques. Suppose that 11, A2, 13, ..., An are the eigenvalues of A with associated eigenvectors V1, V2. V3..... Vn and that ày has multiplicity 1. If X is

any vector with the property that X'V, = 1, prove that the matrix

has eigenvalues 0, 122, 13,..., An with associated eigenvectors V1, W≥, W3,.... Wr where V; and W; are related by the equation

5. Markov processes and eigenvalues. A Markov process can be described by a square matrix A whose entries are all positive and the column sums all equal 1. For illus. tration, let Po = [x (0) y 0)] record the number of people in a certain city who use

<!-- formula-not-decoded -->

- If AP; = P; for some j, then P; = V is said to be the steady-state distribution for the Markov process. Thus, if there is a steady-state distribution, then 1 = 1 must be an eigenvalue of A. Additionally, the steady-state distribution V is an eigenvector associated with 2 = 1 (i.e., solve (A -I)V = 0).
- matrix A.
- (a) For the example given above; verify that 2 = 1 is an eigenvalue of the transition
- (b) Yenty hat the set of cigenvectors associated with i = 1 is (e43/2 1f : 1 €
- part (b) to verify that the steady-state distribution is (30,000 20,000].
- (c) Assume that the population of the city was 50,000. Use your results from

## Algorithms and Programs

- In Problems 1 through 4 use:
- (b) Program 11.2 to find the other eigenpairs.
- (a) Program 11.1 to find the dominant eigenpair of the given matrices

<!-- formula-not-decoded -->

5. Suppose that the probability that a user of brand X will switch to brand Y or Z is 0.4

<!-- formula-not-decoded -->

- (a) Verify that 2 = 1 is an eigenvalue of A.
- (b) Determine the steady-state distribution for a population of 80,000.
- Suppose that the coffee industry consists of five brands B1, B2, B3, B4, and Bs. As ume that each customer purchases a 3-pound can of coffee each month and 60 mi ion pounds of coffee is sold each month. Regardless of brand, each pound of coffe epresents a profit of one doliar. The coffee industry has empirically determined th following transition matrix A for monthly coffee sales, where dij represents the probability that a customer will purchase brand B, given that their previous purchase was brand Bj.

<!-- formula-not-decoded -->

An advertising agency guarantees the manufacturer of brand B, that, for $40 milhon a year, they can change the first column of A to [0.3 0.1 O.1 0.2 0.3]'. Should the manufacturer of brand B, hire the advertising agency?

7. Write a program, based on the deflation technique in Exercise 4, to find all the eigenvalues of a given matrix. Your program should call Program 11.1 as a subroutine to determine the dominant eigenvalue and eigenvector at each iteration.
8. Use your program from Problem 7 to find all the eigenvalues of the following matri.

<!-- formula-not-decoded -->

## 11.3 Jacobi's Method

Jacobi's method is an easily understood algorithm for finding all eigenpairs for a symmetric matrix. It is a reliable method that produces uniformly accurate answers for the solution is guaranteed for all real symmetric matrices when Jacobi's method ed. This limitation is not severe since many practical problems of applied ma ematics and engineering involve symmetric matrices. From a theoretical viewpoint, the method embodies techniques that are found in more sophisticated algorithms. For nstructive purposes, it is worthwhile to investigate the details of Jacobi's method

## Plane Rotations

We start with some geometrical background about coordinate transformations. Let A Jenote a vector in n-dimensional space and consider the linear transformation X = R X, where R is an n x a matrix:

<!-- formula-not-decoded -->

Here all off-diagonal elements of R are zero except for the values I sin $, and all diagonal elements are 1 except for cos . The effect of the transformation Y = R.X is easy to grasp:

<!-- formula-not-decoded -->

The transformation is seen to be a rotation of n-dimensional space in the Xp*q-plane through the angle . By selecting an appropriate angle , we could make either yp = 0 oi ya = 0 in the image. The inverse transformation X = R-'Y rotates space in the same xpły-plane through the angle -ф. Observe that R is an orthogonal matrix; that

<!-- formula-not-decoded -->

## Similarity and Orthogonal Transformations

Consider the eigenproblem

<!-- formula-not-decoded -->

Suppose that K is a nonsingular matrix and that B is defined by

<!-- formula-not-decoded -->

Multiply both members of (2) on the right side by the quantity K-' X. This produces

<!-- formula-not-decoded -->

We define the change of variable

<!-- formula-not-decoded -->

When (4) is used in (3), the new eigenproblem is

<!-- formula-not-decoded -->

Comparing (1) and (5), we see that the similarity transformation (2) preserved the eigenvalue 2 and that the eigenvectors are different, but are related by the change of variable in (4).

Suppose that the matrix R is an orthogonal matrix (i.c., R-' = R') and that D is defined by

<!-- formula-not-decoded -->

Multiply both terms in (6) on the right by R'X to obtain

<!-- formula-not-decoded -->

We define the change of variable

<!-- formula-not-decoded -->

Now use (8) in (7) to obtain a new eigenproblem,

<!-- formula-not-decoded -->

As before, the eigenvalues of (1) and (9) are the same. However, for equation (9) the change of variable (8) makes it easier to convert X to Y and Y back into X because R-' = R'.

In addition, suppose that A is a symmetric matrix (i.e., A = A'). Then we find that

<!-- formula-not-decoded -->

Hence D is a symmetric matrix. Therefore, we conclude that if A is a symmetric matrix and R is an orthogonal matrix the transformation of A to D given by (6) preserves symmetry as well as eigenvalues. The relationship between their eigenvectors is given by the change of variable (8).

## Jacobi Series of Transformations

Start with the real symmetric matrix A. Then construct the sequence of orthogonal matrices R1, R?...., R, as follows:

<!-- formula-not-decoded -->

We will show how to construct the sequence (Rj) so that

<!-- formula-not-decoded -->

In practice we will stop when the off-diagonal elements are close to zero. Then we will have

<!-- formula-not-decoded -->

The construction produces

<!-- formula-not-decoded -->

If we define

<!-- formula-not-decoded -->

then R-'AR = D, which implies that

<!-- formula-not-decoded -->

Let the columns of R be denoted by the vectors X1, X2,.... Xn. Then R can he expressed as a row vector of column vectors:

<!-- formula-not-decoded -->

The columns of the products in (16) now take on the form

<!-- formula-not-decoded -->

From (17) and (18) we see that the vector Xj, which is the jth column of R, is an eigenvector that corresponds to the eigenvalue 2j.

## General Step

Each siep in the Jacobi iteration will accomplish the limited objective of reduction of the two off-diagonal elements a pa and dap to zero. Let R, denote the first orthogonal matrix used. Suppose that

<!-- formula-not-decoded -->

reduces the elements apg and aup to zero, where R, has the form

<!-- formula-not-decoded -->

Here all off-diagonal elements of Ri are zero except for the element s located in row p, column q and the element -s located in row q, column p. Also note that all diagonal elements are I except for the element c, which appears at two locations, in row p column p, and in row q, column q. The matrix is a plane rotation where we have used the notation c = cosø and s = sinø.

We must verify that the transformation (19) will produce a change only to rows p and q and columns p and q. Consider postmultiplication of A by Ri and the product B = ARI:

<!-- formula-not-decoded -->

The row by column rule for multiplication applies, and we observe that there is no change to columns 1 to p- 1 and p+ 1 to q - 1 and q + 1 to n. Hence only columns p and q are altered.

<!-- formula-not-decoded -->

I similar argument shows that premultiplication of A by Ry Will Only alter rows nd q. Therefore, the transformatio

<!-- formula-not-decoded -->

will alter only columns p and q and rows p and q of A. The elements dik of Di are computed with the formulas

<!-- formula-not-decoded -->

and the other elements of D, are found by symmetry.

## Zeroing out dpg and dap

The goal for each step of Jacobi's iteration is to make the two off-diagonal elements dpy and dap zero. The obvious strategy would be to observe the fact that

<!-- formula-not-decoded -->

where &amp; is the angle of rotation that produces the desired effect. However, some ingenious maneuvers with trigonometric identities are now required. The identity for cot is used with (25) to define

<!-- formula-not-decoded -->

Suppose that apa # O and we want to produce dpa = 0. Then using the last equation in (24), we obtain

<!-- formula-not-decoded -->

This can be rearranged to yield-s)/(cs) = (449-4pp)/apq, which is used in (26, to solve for e:

<!-- formula-not-decoded -->

Although we can use (28) with formulas (25) and (26) to compute c and s, less end off eror is propagated if we compute tan and use it in later computations. So

<!-- formula-not-decoded -->

Now divide the numerator and denominator in (26) by c' to obtain

0=1-53/c2

- =

2s/c

1 - 12

2t which yields the equation

<!-- formula-not-decoded -->

Since 1 = tan, the smaller root of (30) corresponds to the smaller angle of rotation with Iø| ≤ J/4. The special form of the quadratic formula for finding this root is

<!-- formula-not-decoded -->

where sign(0) = 1 when 8 ≥ 0 and sign(e) = -1 when 0 &lt; O. Then c and s are computed with the formulas

<!-- formula-not-decoded -->

## Summary of the General Step

Ve can now outline the calculations required to zero out the element dpq. First, selec! ow p and column q for which apa # O. Second, form the preliminary quantities

<!-- formula-not-decoded -->

Third, to construct D = D1, use

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Updating the Matrix of Eigenvectors

iteration, leep have computati prod R ...R. When we stop at the mri.

<!-- formula-not-decoded -->

where Vn is an orthogonal matrix. We need only keep track of the current matrix V;. or j = 1,2, ..., n. Start by initializing V = I. Use the vector variables XP and X' o store columns p and q of A, respectively. Then for each step perform the calculatio

<!-- formula-not-decoded -->

## Strategy for Eliminating a pa

The speed of convergence of Jacobi's method is seen by considering the sum of the squares of the off-diagonal elements:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

The reader can verify that the equations given in (34) can be used to prove that

<!-- formula-not-decoded -->

At each step we let S; denote the sum of the squares of the off-diagonal elements of D;. Then the sequence {S;) decreases monotonically and is bounded below by zero. Jacobi's original algorithm of 1846 selected, at each step, the off-diagonal element apa of largest magnitude to zero out and involved a search to compute the value

<!-- formula-not-decoded -->

This choice will guarantee that (S;) converges to zero. As a consequence, this proves that (Dj) converges to D and (V ,) converges to the matrix V of eigenvectors (see

A tolerance value e is selected; then a sweep is made throughout the matrix and, if an matrix is on. If has been heed that tie convergence at the quad a or Both the starts by observing that the sum of the squares of the diagonal elements increases with each iteration; that is, if

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

then

<!-- formula-not-decoded -->

Consequently, the sequence (D) converges to the diagonal matrix D. Notice that the

<!-- formula-not-decoded -->

Another variation of the method, called the threshold Jacobi method, is left for th reader to investigate (see Reference [178]).

Example 11.7. Use Jacobi iteration to transform the following symmetric matrix into diagonal form.

<!-- formula-not-decoded -->

The computational details are left for the reader. The first rotation matrix that will zero out a13 = 3 is

<!-- formula-not-decoded -->

Calculation reveals that A2 = R14, R, is

<!-- formula-not-decoded -->

Next, the element a 12 = - 2.055770 is zeroed out and we get

<!-- formula-not-decoded -->

After 10 iterations we arrive at

<!-- formula-not-decoded -->

It will take six more iterations for the diagonal elements to get ciose to the diagonal matrix

```
D = diag(3.295699, 8.407662, 11.704301, 6.592338).
```

However, the off-diagonal elements are not small enough, and it will take three more iterations for them to be less than 10-° in magnitude. Then the eigenvectors are the columns of the matrix V = R, R2... Ris, which is

<!-- formula-not-decoded -->

Program 11.3 (Jacobi Iteration for Eigenvalues and Eigenvectors). To compute the full set of eigenpairs (2,, Vija, of the n x n real symmetric matrix 4. Jacobi iteration is used to find all eigenpairs.

```
%of greatest magnitude in A [m1 p]=max (abs(D-diag(diag(D)))) ; [m2 q]=max (m1) ; p=p(q) ; while(state==1) %Zero out Dpq and Dap t=D (p,q)/ (D(q,q)-D(p,p)) ; c=1/sqrt (t~2+1); s=c*t; R= [c s; -s c] ; D([p q],:) =R'*D ([p q],: ); D(:, [p q]) =D(:, [p q]) *R; V(:, [p q]) =V(:, [p q]) *R;
```

```
function [V, DJ=jacobil (A, epsilon) Input - A is an nun matrix % - epsilon is the tolerance %Dutput - V is the nxn matrix of eigenvectors % - D is the diagonal nxn matrix of eigenvalues %Initialize V,D, and parameters D=A; [n, n] = size (A) ; V=eye (n) ; state=1; %Calculate row p and column q of the off-diagonal element
```

```
Im1 pl-max (abs(D-diag(diag(D)))) ; [m2 q] =max (m1) ; p=p (q) ; if (abs(D(p, q)) <epsilon*sqrt(sum(diag(D)."2)/I)) state=0; end end D=diag(diag(D)) ;
```

## Exercises for Jacobi's Method

1. Mass-spring systems. Consider the undamped mass-spring system shown in Fig re 11.3. The mathematical model describing the displacements from static equilib rium is

<!-- formula-not-decoded -->

- (a) Use the substitutions x j (1) = v; sin(cut + f) for j = 1, 2, 3, where A is a constant, and show that the solution to the mathematical model can be reformulated as follows:

<!-- formula-not-decoded -->

<!-- image -->

fundamental solutions:

<!-- formula-not-decoded -->

where w, = VA;, for j= 1, 2,3.

Remark. These three solutions are referred to as the three principal modes of vibration.

2. The homogeneous linear system of differential equations

<!-- formula-not-decoded -->

can be written in the matrix form:

<!-- formula-not-decoded -->

- Verify that 2, [1 1]' and 3, [1 2]' are eigenpairs of the matrix A.
- By direct substitution into the matrix form of the system, verify that both X (1) = e2 [i 1] and X(1) = e3' [1 2] are solutions of the system of differential equa-
- Be dire i stil zty the man form of the syre verify hit enial

Remark. If the matrix A has n distinct eigenvalues, then it will have n linearly independent eigenvectors. In this case the general solution of a homogeneous system of differential equations can be written as a linear combination: that is,

3. Use the technique (by hand) outlined in Exercise 2 to solve each of the following initial value problems.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Algorithms and Programs

1. Use Program 11.3 to find the eigenpairs of the given matrix with a tolerance of € = 10-?. Compare your results with those obtained from the MATLAB command eig by entering [eig(A) diag(D)] in the MATLAB command window.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

2. Use the technique outlined in Exercise 1 and Program 11.3 to find the eigenpairs and the three principal modes of vibration for the undamped mass-spring systems with the following coefficients.
2. (1)K1=3,k2=2,k3= = 1,my = 1,m2 = 1,m3=1
3. (b) /1=$k2=$k3=m1=4m2=4,m3=4
4. (C) K1 = 0.2,k2 = 0.4,k3 = 0.3, my = 2.5, m2 = 2.5, m3 = 2.5
3. Use the technique outlined in Exercise 2 and Program 11.3 to find the general solution of the given homogeneous system of differential equations.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

4. Modify Program 11.3 to implement the "cyclic" Jacobi method.
5. Use your program from Problem 4 on the symmetric matrices in Problem 1. In particular, compare the number of iterations required by your cyclic program and Program i1.3 to satisfy the given tolerance.

## 11.4 Eigenvalues of Symmetric Matrices

## Householder's Method

Each transformation in Jacobi's method produced iwo zero off-diagonal elements, but subsequent iterations might make them nonzero. Hence many iterations are required to

Theorem 11.23 (Householder Reflection). If X and Y are vectors with the same norm, there exists an orthogonal symmetric matrix P such that

<!-- formula-not-decoded -->

where

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Since P is both orthogonal and symmetric, it follows that

<!-- formula-not-decoded -->

Proof: Equation (3) is used and defines W to be the unit vector in the direction X Y: hence

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

where c = - |X - Y|z. Since X and Y have the same norm, the parallelogram rule for vector addition can be used 1o see that Z= (X + Y)/2 = X+ (c/2) W is orthogonal to vector W (see Figure 11.4). This impies that

Now we can use (5) to expand the preceding equation and get

<!-- formula-not-decoded -->

Figure 11.4 The vectors W. X.Y. and Z involved in the Houscholder reflection.

<!-- image -->

The crucial step is to use (7) and express c in the form

<!-- formula-not-decoded -->

Now (8) can be used in (6) to see that

<!-- formula-not-decoded -->

Since the quantity W'X is a scalar, the iast equation can be writen as

<!-- formula-not-decoded -->

Luoking at (9), we see that P = 1 - 2WW'. The matrix P is symmetric becilus:

<!-- formula-not-decoded -->

The following calculation shows that P is orthogonal:

<!-- formula-not-decoded -->

and the proof is complete.

It should be observed that the effect of the mapping Y = PX is to reflect through the line whose direction is Z, hence the name Householder reflection.

Corollary 11.3 (kth Householder Matrix). Let A be an n x n matrix, and X any vector. If k is an integer with 1 ≤ k ≤ n - 2, we can construct a vector W, and matrix PK=1 - 2Wx Wi so that

<!-- formula-not-decoded -->

Proof. The key is to define the value S so that || X||2 = ||Y lIz and then invoke Thenrem 11.23. The proper value for S must satisfy

<!-- formula-not-decoded -->

which is readily verified by computing the norms of X and Y:

<!-- formula-not-decoded -->

The vector W is found by using equation (3) of Theorem 11.23:

<!-- formula-not-decoded -->

Less round-off error is propagated when the sign of S is chosen to be the same as the sign of *x+1: hence we compute

<!-- formula-not-decoded -->

The number R in (13) is chosen so that || W|l2 = 1 and must satisfy

<!-- formula-not-decoded -->

Therefore, the matrix Pk is given by the formula

<!-- formula-not-decoded -->

and the proof is complete.

## Householder Transformation

Suppose that A is a symmetric n x n matrix. Then a sequence of n - 2 transformations of the form PAP will reduce A to a symmetric tridiagonal matrix. Let us visualize le process when n = 5. The first transformation is defined to be PAPi, where P s constructed by applying Corollary 11.3, with the vector X being the first column c the matrix A. The general form of P, is

<!-- formula-not-decoded -->

where the letter p stands for some element in P1. As a result, the transformation PIAP, does not affect the element an of A:

<!-- formula-not-decoded -->

The element denoted u1 is changed because of premultiplication by P1, and v1 is changed because of postmultiplication by P'1; since Aj is symmetric, we have 4! = v1. The changes to the elements denoted w have been affected by both premultiplication and postmultiplication. Also, since X is the first column of A, equation (10) implies

The second Householder transformation is applied to the matrix A, defined in (18) and is denoted P2AP2, where P2 is constructed by applying Corollary 11.3, with the vector X being the second column of the matrix Al. The form of P2 is

<!-- formula-not-decoded -->

where p stands for some element in P2. The 2 × 2 identity block in the upper-left corner ensures that the partial tridiagonalization achieved in the first step will not b Itered by the second transformation P,A, P.,. The outcome of this transformation i

<!-- formula-not-decoded -->

The elements u2 and u2 were affected by premultiplication and postmultiplication by P2. Additional changes have been introduced to the other elements w by the transformation.

The third Householder transformation, PзA2P3, is applied to the matrix A2 defined in (20), where the corollary is used with X being the third column of A2. The form of Ps is

<!-- formula-not-decoded -->

Again, the 3 x 3 identity block ensures that P3A2P3 does not affect the elements of A2, which lie in the upper 3 × 3 corner, and we obtain

<!-- formula-not-decoded -->

Thus it has taken three transformations to reduce A to tridiagonal form.

For efficiency, the transformation PAP is not performed in matrix form. The next result shows that it is more efficiently carried out via some clever vector manipulations.

Theorem 11.24 (Computation of One Householder Transformation). If P is a Householder matrix, the transformation PAP is accomplished as follows. Let

<!-- formula-not-decoded -->

and compute

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Then

<!-- formula-not-decoded -->

Proof. First, form the product

<!-- formula-not-decoded -->

Using equation (23), this is written as

<!-- formula-not-decoded -->

Now use (27) and write

<!-- formula-not-decoded -->

When this quantity is expanded, the term 2(2W W'V W') is divided into two portions and (28) can be rewritten as

<!-- formula-not-decoded -->

Under the assumption that A is symmetric, we can use the identity (W'A) = (W'A') = V'. The tricky part is to observe that (WV) is a scalar quantity; hence it can commute freely about in any term. Another scalar identity, W'V = (W'V)', is used to obtain the relation WW= (WV)W = W(WV) = W(WV) = ((Wv)W} = (W'VW). These results are used in the terms of (29) in parentheses to get

<!-- formula-not-decoded -->

Now the distributive law is used in (30) and we obtain

<!-- formula-not-decoded -->

Finally, the definition for @ given in (25) is used in (31) and the outcome is equa ion (26), and the proof is complete.

## Reduction to Tridiagonal Form

Suppose that A is a symmetric n x n matrix. Start with

<!-- formula-not-decoded -->

Construct the sequence P1, P2, ..., Pn-1 Of Householder matrices, so that

<!-- formula-not-decoded -->

where Ak has zeros below the subdiagonal in columns 1, 2, ..., k. Then An-2 is a symmetric tridiagonal matrix that is similar to 4. This process is called Householder's tridagon fom. Us Hauscholer's method to reduce the following matrix to symmeti

<!-- formula-not-decoded -->

The details are left for the reader. The constants S = 3 and R = 301/2 = 5.477226 are used to construct the vector

<!-- formula-not-decoded -->

Then matrix muitiplication V = AW is used to form

<!-- formula-not-decoded -->

The constant c = W'V is then found to be

<!-- formula-not-decoded -->

Then the vector Q - V - cW = V + 0.9 W is formed:

<!-- formula-not-decoded -->

The computation A1 = Ao - 2W l' - 20W produces

<!-- formula-not-decoded -->

The final step uses the constants S = -3.1622777, R = 6.0368737, c = - 1.2649111 and the vectors

<!-- formula-not-decoded -->

The tridiagonal matrix A2 = A1 - 2WØ' - 2OW is

<!-- formula-not-decoded -->

rogram 11.4 (Reduction to Tridiagonal Form). To reduce the n x n symmetri atrix A to tridiagional form by using n - 2 Householder transformation function I=house (A)

```
%Input - A is an nxn symmetric matrix %Output - I is a tridiagonal matrix [n, n] =size (A) ; for k=1:n-2 %Construct W S=n0r™(A(Is+1:n,k)) ; if (A(k+1,k) <0) s=-s; end I=sqrt (2*S* (A(k+1,k)+s));
```

```
W(1:k)=zeros (1,k); W(K+1)= (A(k+1,k)+s)/I; W(·+2:1)=A(k+2:0,k) /I; %Construct V V (1:k) =zeros (1, k); V(k+1:n)=A(k+1:n,kt1:n)*W(k+1:n)'; %Construct Q C=W(k+1:n)*V(k+1:n)'; Q (1:k) =zeros (1,k) ; Q(K+1:1)=V(k+1:n)-c*W(k+1:n); %Form Ak A (k+2:n, k) =zeros (n-k-1, 1); A (k, k+2:1) =zeros (1, n-k-1) ; A (k+1,k) =-s; A(k, k+1) =-s; A(k+1:n, k+1:n)=A (k+1:n, k+1: n) -2*W(k+1:n)*Q(k+1:n)-2*Q(X+1:n)'*W(k+1:n); end I=A;
```

## The QR Method

matrix 2, = @ and an upper-triangular matrix U1 = U so that A, = A has the factorization

<!-- formula-not-decoded -->

Then form the product

<!-- formula-not-decoded -->

Since O, is orthogonal, we can use (34) to see that

<!-- formula-not-decoded -->

Therefore, A2 can be computed with the formula

<!-- formula-not-decoded -->

Since Of = Di', it follows that A2 is similar to A1 and has the same eigenvalues. In general, construct the orthogonal matrix Ok and upper-triangular matrix U, so that

<!-- formula-not-decoded -->

Then define

<!-- formula-not-decoded -->

Again, we have Ok = Or', which implies that Axt1 and Ak are similar. An important consequence is that Ak is similar to A and hence has the same structure. Specifically, we can conclude that if A is tridiagonal then Ak is also tridiagonal for all k. Now suppose that A is written as

<!-- formula-not-decoded -->

We can find a plane rotation Pn-1 that reduces to zero the element of A in location (n, n - 1), that is,

<!-- formula-not-decoded -->

Continuing in a similar fashion, we can construct a plane rotation Pn-2 that will reduce to zero the element of Pn-1A A located in position (n - n n - After After n- 1 steps we arrive at

<!-- formula-not-decoded -->

Since each plane rotation is represented by an orthogonal matrix, equation (42) implies that

<!-- formula-not-decoded -->

Direct multiplication of U by Q will produce all zero elements below the lower second diagonal. The tridiagonal form of A2 implies that it also has zeros above the upper second diagonal. Investigation will reveal that the terms r; are used only to compute these zero elements. Consequently, the numbers (ry) do not need to be stored or used in the computer.

For each plane rotation P, it is assumed that we store the coefficients cj and si that define it. Then we do not need to compute and store @ explicitly; instead we can use the sequences (c j) and (sj) together with the correct formulas to unravel the product

<!-- formula-not-decoded -->

## Acceleration Shifts

As outlined above the QR method will work, but convergence is slow even for matrices of small dimension. We can add a shifting technique that speeds up the rate of convergence. Recall that if 2; is an eigenvalue of A then 1j - si is an eigenvalue of the matrix B = A - sil. This idea is incorporated in the modified step

<!-- formula-not-decoded -->

then form

<!-- formula-not-decoded -->

where (si) is a sequence whose sum is 2 j; that is, 2j = 51 + 52 + ... + Skj.

Ar each stage the correct amount of shift is found by using the four elements in the lower-right corner of the matrix. Start by finding dy and compute the eigenvalues of the 2 × 2 matrix

<!-- formula-not-decoded -->

They are xy and x2 and are the roots of the quadratic equation

<!-- formula-not-decoded -->

The value s; in equation (45) is chosen to be the root of (48) that is closest to dr.

Then OR iterating with shifting is repeated until we have en-| = O. This will roduce the first eigenvalue 1, = s1 + 52 + ... + Sk . A similar process is repeated wi le upper n - 1 rows to obtain ey-2 ~ 0, and the next eigenvalue is 1z. Successive ite ation is applied to smaller submatrices until we obtain e2 ~ O and the eigenvalue An-2 Finally, the quadratic formula is used to find the last two eigenvalues. The details can

Example 11.9. Find the eigenvalues of the matrix

<!-- formula-not-decoded -->

In Example 11.8, a tridiagonal matrix A, was constructed that is similar to M. We start our diagonalization process with this matrix:

<!-- formula-not-decoded -->

The four elements in the lower right corner are d3 = - 1.4, da = 1.4, and e3 = -0.2 and are used to form the quadratic equation

<!-- formula-not-decoded -->

Calculation produces the roots x1 = -1.41421 and x2 = 1.41421. The root closest to da is chosen as the first shift si = 1.41421, and the first shifted matrix is

<!-- formula-not-decoded -->

Next, the factorization A1 - s1l = Q,01 is computed:

<!-- formula-not-decoded -->

Then the matrix product is computed in the reverse order to obtain

<!-- formula-not-decoded -->

The second shift is s2 = -0.06024, the second shifted matrix is A2- s21 = 8202, and

<!-- formula-not-decoded -->

The third shift is s3 = 0.00027, the third shifted matrix is 43 - 531 = 2303, and

<!-- formula-not-decoded -->

The first cigenvalue, rounded to 5 decimal places is given in the calculation

<!-- formula-not-decoded -->

Next 2, is placed in the last diagonal position of Ad and the process is repeated, bul changes are made only in the upper 3 × 3 corner of the matrix

<!-- formula-not-decoded -->

In a similar manner, one more shift reduces the entry in the second row and third column to zero (to ten decimal places):

<!-- formula-not-decoded -->

Hence the second eigenvalue is

<!-- formula-not-decoded -->

Finally, 22 is placed on the diagonal of As in the third row and column to obtain

<!-- formula-not-decoded -->

The final computation requires finding the eigenvalues of the 2 × 2 matrix in the upper-leti corner of As. The characteristic equation is

<!-- formula-not-decoded -->

which reduces to

<!-- formula-not-decoded -->

The roots are x1=5.00000 and x2 = -5.29150, and the last two eigenvalues are computed with the calculations

<!-- formula-not-decoded -->

and

<!-- formula-not-decoded -->

Program 11.5 can be used to approximate all the eigenvalues of a symmetric tridiagonal matrix. The program follows directly from the previous discussion, but with two notable exceptions. First, the MATLAB command eig is used to find the roots of the characteristic equation (48) of each 2 × 2 submatrix (47). Second, the QR factorization of the matrix A; - s; I (45) is executed using the MATLAB command [Q, R] =qI (B), which produces an orthogonal matrix Q and an upper-triangular matrix R, such that B=Q*R (readers will be asked to write their own Q R factorization program).

Program 11.5 (The Q R Method with Shifts). To approximate the eigenvalues of a symmetric tridiagonal matrix A using the QR method with shifts.

## function D=qr2 (A, epsilon)

```
/Input - A is a symmetric trídíagonal nxn matrix % - epsilon is the tolerance %Output - D is the nx1 vector of eigenvalues %Initialize parameters [n, n] =size (A) ; I=n; D=zeros (n, 1) ; B=A; while (m>1) while (abs (B(m, m-1))>=epsilon) %Calculate shift S=eig(B(I-1:m,m-1:m)) ; [j, k]=min (Labs (B (m,m) * [1 1] '-S)]) ; %QR factorization of B [Q,U]=q (B-S (k) *eye (1)) ; %Calculate next B B=U*D+S (k) *eye (m); end %place mth. eigenvalue in A (m,m) A(1:m,1:m) =B; %Repeat process on the m-1 X m-1 submatrix of A m=m-1; B=A(1:m, 1: m) ; end D=diag(A) ;
```

## Exercises for Eigenvalues of Symmetric Matrices

1. In the proof of Theorem 11.23, carefully explain why Z is perpendicular to W.
2. If X is any vector and P = 1 - 2XX', show that P is a symmetric matrix.
3. Let X be any vector and set P = I - 2XX'.
4. (a) Find the quantity P'P.
5. (b) What additional condition is necessary in order that P be an orthogonal matrix?

## Algorithms and Programs

In Problems 1 through 6 use:

- (b) Program 11.5 to find the eigenvalues of the given matrix.
- (a) Program 11.4 to reduce the given matrix to tridiagonal form.

```
2.75 3 2 1. 23 -0.25 2. 3. 11 2 -0.75 L 1.25 -0.25 -0.75 1.25 2.75 1.25 -0.75 1.25 2.75 -0.25 -0.75 -0.25 2.75] 3.6 4.4 4.4 2.6 12-04 - 28 1.2 -0.4 4. 0.8 1.2 0.8 -4.0 -2.8 - 1.6 -0.4 -4.0 -2.8 2.0 0.8 - 2.8 18 3. 1= lay whereau slits is and i, j = 1,2,..., 30. i ÷j · A = la: I. where a, = cos(sin(i + J)) i = and i, j = 1,2,..., 40.
```

## Appendix: An Introduction to MATLAB

This appendix introduces the reader to programming with the software package MATLAB. It is assumed that the reader has had previous experience with a high-level pro. gramming language and is familiar with the techniques of writing loops, branching using logical relations, calling subroutines, and editing. These techniques are directly applicable in the windows-type environment of MATLAB.

consists of an extensive library of numerical routines, easily accessed two- and threeand executing the algorithms in this textbook.

The reader should work through the following tutorial introduction to MATLAB (MATLAB commands are in typewriter type). The examples illustrate typical input and output from the MATLAB Command Window. To find additional information bout commands, options, and examples, the reader is urged to make use of the on-lin elp facility and the Reference and User's guides that accompany the software

## Arithmetic Operations

|          | Addition       |
|----------|----------------|
|          | Subtraction    |
|          | Multiplication |
| /        | Division       |
|          | Power          |
| pi, e, i | Constants      |

```
Ex. » (2+3*p1)/2 ans = 5.7124
```

## Built-in Functions

Below is a short list of some of the functions available in MATLAB. The following exople illustrates how functions and arithmetic operations are combined. Descriptio other available functions may be found by using the on-line help facilit

```
abs (#) cos (#) exp (#) 10g (#) 10g10(#) sin (#) tan (#) sqrt (#) floor (#) acos (#) cosh (#) tanh (#) Ex. >3*cos(sqrt (4.7)) ans = -1.6869
```

The default format shows approximately five significant decimal figures. Entering the command format long will display approximately 15 significant decimal figures.

```
Ex. »format long 3*cos(sqrt (4.7)) ans = -1. 68686892236893
```

## Assignment Statements

Variable names are assigned to expressions by using an equal sign.

```
Ex. >>a=3-f100r (exp(2.9)) a= -15
```

A semicolon placed at the end of an expression suppresses the computer echo (outpul).

```
Ex. >>b=sin(a) ; Note: b was not displayed. >>2*b^2 ans= 0.8457
```

## Defining Functions

In MATLAB the user can define a function by constructing an M-file (a file ending in.m) in the M-file Editor/Debugger. Once defined, a user-defined function is called in the same manner as built-in functions.

```
Ex. Place the function fun(x) = 1 + x - x2/4 in the M-file fun.m. In the Editor/Debugger one would enter the following: function y=fun (x) y=1+x-x.^2/4; We will explain the use of " ^" shortly. Different letters could be used for the variables and a different name could be used for the function, but the same format would have 1o be followed. Once this function has been saved as an M-file named fun. m, it can be called in the MATLAB Command Window in the same manner as any function. »›cos (fun (3)) A useful and efficient way to evaluate functions is to use the feval command. This command requires that the function be called as a string. Ex. »feval ('fun', 4) ans= 1 Matrices All variables in MATLAB are treated as matrices or arrays. Matrices can be entered directly: Ex. >A= [1 2 3;4 5 6;7 8 91 A= 123 456 789 Semicolons are used to separate the rows of a matrix. Note that, the entries of the matrix must be separated by a single space. Alternatively, a matrix can be entered row by row. Ex. >>A= [1 23 4 5 6 7 8 9] A = 123 4 5 6 789 Matrices can be generated using built-in functions. Ex. »Z=zeros(3,5); creates a 3 x 5 matrix of zeros creates the displayed 1 × 5 matrix
```

```
»X=ones (3,5) ; creates a 3 x 5 matrix of ones >Y=0:0.5:2 y=
```

0 0.5000 1.0000 1.5000 2.0000

```
>>cos (Y) creates a 1 × 5 matrix by taking the cosine of each entry of y ans= 1.0000 0.8776 0.5403 0.0707-0.4161 The components of matrices can be manipulated in several ways. another way to select a submatrix of A
```

```
Ex. >>A (2,3) select a single entry of A ans= 6 »A (1:2,2:3) select a submatrix of A ans= 23 »A ([1 31, [1 31) ans= 79 >>A (2,2) =tan (7.8); assign a new value to an entry of A
```

Additional commands for matrices can be found by using the on-line help facility or consulting the documentation accompanying the software.

## Matrix Operations

```
+ - Addition Subtraction Multiplication Power Conjugate Transpose Ex. >B= [1 2;3 4]: C is the transpose of B
```

```
»C-B' >>3* (B*C) ^3 ans= 13080 29568 29568 66840 3(BC)3
```

## Array Operations

One of the most useful characteristics of the MATLAB package is the number of functions that can operate on the individual elements of a matrix. This was demonstrated earlier when the cosine of the entries of a 1 × 5 matrix was taken. The matrix operations of addition, subtraction, and scalar multiplication already operate elementwise, but the matrix operations of multiplication, division, and power do not. These three operations can be made to operate elementwise by preceding thern with a period: .*,./, and . ^. It is important to understand how and when to use these operations. Array operations are crucial to the efficient construction and execution of MATLAB programs and graphics.

```
>>A"2 produces the matrix product AA ans= 7 10 15 22 >>A. ^2 ans= squares each entry of A 1 4 9 16 >> cOs (A. /2) divides each entry of A by 2, then takes the cosine of each entry ans= 0. 8776 0.5403
```

```
Ex. >>A=[1 2;3 4]; 0.0707-0.4161
```

## Graphics

MATLAB can produce two- and three-dimensional plots of curves and surfaces. Op tions and additional features of graphics in MATLAB can be found in the on-line fa cility and the documentation accompanying the software.

The plot command is used to generate graphs of two-dimensional functions. Thi following example will create the plot of the graphs of y = cos(x) and y = cos (x) over the interval [0, ].

```
Ex. >>x=0:0.1:pi; »> y=cos (x); >>z=cos(x).^2; ›plot (x,y,x,z, 'o')
```

The first line specifies the domain with a step size of O.1. The next two lines define the two functions. Note that, the first three lines all end in a semicolon. The semicolon is necessary to suppress the echoing of the matrices x, y, and z on the command screen. The fourth line contains the plot cornmand that produces the graph. The first two terms in the plot command. x and y, plot the function y = cos(r). The third and fourth terms, x and z, produce the plot of y = cos (x). The last term, 'o', results in o's being plotted at each point (k, 2k) where Zk == cos (x).

In the third line the use of the array operation ", ^" is critical. First the cosine of each entry in the matrix x is taken, and then each entry in the matrix cos (x) is squared using the . " command.

The graphics command fplot is a useful alternative to the plot command. The form of the command is fplot ('name', [a, b], n). This command creates a plot of the function name. m by sampling n points in the interval [a, b]. The default number for n is 25.

```
Ex. »fplot('tanh', [-2, 2]) plots y = tanh(x) over [-2, 2]
```

The plot and plot3 commands are used to graph parametric curves in two- and threedimensional space, respectively. These commands are particularly useful in the visualization of the solutions of differential equations in two and three dimensions

- Ex. The plot of the ellipse c(t) = (2 cost), 3 sin(r)), where 0 ≤ t ≤ 2n, is produced with the following commands: &gt;&gt;t=0:0.2:2+pi; &gt;&gt;plot (2*cos(t),3*sin(t)) Ex. The plot of the curve c(t) = (2 cos(r), 12, 1/1), where 0.1 ≤ 1 ≤ 4m, is produced with the following commands: »&gt;t=0.1:0.1:4*pi;

```
»plot3(2*cos(t), t. ^2,1. /t.
```

```
Ex. >>x=-pi:0.1:pi; >>y=x; »[x, y] =neshgrid (x,y); >>z=sin(cos(x+y)) ; >>mesh (z)
```

## Loops and Conditionals

| Relational Operators   | Equal to                 |
|------------------------|--------------------------|
| -=                     | Not equal to             |
|                        | Less than                |
| >                      | Greater than             |
| <=                     | Less than or equal to    |
| >=                     | Greater than or equal to |

```
Logical Operators And От (Complement) (True if both operands are true) (True if cither or both operands are true) Boolean Values True False
```

```
for (loop-variable = loop-expression) executable-statements end if (logical-expression) executable-statements else (logical- expression) executable-statements end while (while-expression) executable-statements
```

The for, if, and while statements in MATLAB operate in a manner analogous to their ounterparts in other programming languages. These statements have the following basic form:

The following example shows how to use nested loops to generate a matrix. The following file was saved as a M-file named nest. m. Typing nest in the MATLAB Command Window produces the matrix A. Note, when viewed from the upper-left corner, that the entries of the matrix A are the entries in Pascal's triangle

```
Ex. for i=1:5 A (1, 1)=1; A (1, i) =1; for i=2:5 for j=2:5 A (i, j)=A (i, j-1)+A(i-1, j); end end
```

The break command is used to exit from a loop.

```
Ex. for k=1: 100 x=sgrt (k) ; if ((k>10)&(x-f100r(x)==0)) break end
```

```
end k The disp command can be used to display text or a matrix. Ex. 2=10; k=0; while k<=n x=k/3; disp (Ex x"2 x*31) K=k+1; end
```

## Programs

An efficient way to construct programs is to use user-defined functions. These func tions are saved as M-files. These programs allow the user to specify the input and utput parameters. They are easily called as subroutines in other programs. The fol owing example allows one to visualize the eflects of moding out Pascal's triangle wit a prime number. Type the following function in the MATLAB Editor/Debugger and

```
Ex. function P=pasc (n,m) %Input - · is the number of rows " I is the prime number /Output - P is Pascal's triangl‹ for j=1:n P(j,1) =1;P (1, j) =1; end for k=2:1 for j=2:n P(k, j)«rem(P(k, j-1), m) +rem (P(k-1, j), m) ; end end
```

Vow in the MATLAB Command Window enter P=pasc (5, 3) to see the first five row of Pascal's triangle mod 3. Or try P=pasc (175, 3) ; (note the semicolon) and then typ spy (P) (generates a sparse matrix for large values of n).

## Conclusion

Al this point the reader should be able to create and modify programs based on the gorithms in this textbook. Additional information on commands and information egarding the use of MATLAB on your particular platform can be found in the on-lin help facility or in the documentation accompanying the software.

## Some Suggested References for Reports

Approximation of Functions (34. 44, 114. 149, 157, 161, 182] Band Systems of Equations [29, 35, 41. 128, 160. 192] Basic Splines (B-splines) [35, 96. 101. 149, 160] Calculus and Computers [13. 18, 36. 55. 110, 111, 120, 122, 134, 162, 176, 179] Chuleski's Faclurization [9. 29, 40, 41, 51, 90, 97, 152, 153, 160] Condition Number of a Matrix [9, 19. 29, 40, 41, 57, 62, 74, 94, 96, 98, 101. 117, 128. 145, 152, 153, 160. 192) Differential Equation |7, 31, 33, 39, 42, 99, 104, 136, 138, 152, 171. 173] Dynamical Systems [2, 17, 48, 164] Economization of Power Series [3, 9, 29, 41, 51, 62, 76, 85, 88, 117, 153, 184} Engincering Usage of Numerical Methods [6. 17, 20. 31, 33, 39, 54, 59, 71, 88. 91. 104, 131. 136, 141, 163. 174, 183, 190, 195] Error Propagation (4, 9. 40, 4l. 49, 51. 78, 79. 81, 133, 142. 145, 153, 204] Extrapolation [19. 29. 35, 40, 41. 78, 117, 153] Fast Fourier Transform [25, 29, 33, 40. 51. 62. 79. 96. 98. 112, 136, 141, 145. 144. 150.152.153.155,169.210] Floating-point Arithmetic 18, 9, 35, 40. 41, 51, 57, 62, 90, 101. 103. 128, 129. 142. 153, 181, 184, 208| Forward-difference Formulas [9, 29, 40, 41, 51, 76, 78, 81, 85, 90, 94, 105, 117. 128,

143. 145, 153. 181, 1841

```
Gauss-Jordan Method [29, 44, 51, 62, 79. 85, 90, 117, 152] Hermite Interpolation f9, 29, 40, 41, 79, 81, 90, 92, 128, 153, 191, 193, 208] Hexadecimal Numbers [8, 35, 51, 101, 142] Ill-conditioned Matrices [9, 19, 29, 40, 41, 47, 49, 62, 94, 101, 128, 145, 153. 192. 197] Inverse Interpolation [9, 19, 29, 35, 41, 62, 81, 128, 153, 166, 181, 191] Iterated Interpulation [29, 78, 81, 90, 126, 128, 129, 181, 184, 208) Iterative Improvement (Residual Correction) [8, 9, 19, 29, 40, 41, 49, 51, 58. 72, 90). 94.96.97.117,137,152, 153.160] Least Squares [39, 92, 109, 112, 152] Legendre Polynomials (9, 29. 40, 41, 75, 152, 153] Linear Programming (Simplex Method) [ 19, 27, 35, 37, 41, 44, 50, 53, 79, 83, 94, 104.115, 135, 152, 153, 154, 165. 169] Linear Systems |61, 66, 74, 82, 152, 159| Loss of Significance (Cancellation) [3, 8. 35, 40, 79, 142] Mathematical Modeling [15, 17, 22, 23. 32. 39, 42, 64, 72, 83, 95, 98, 102, 104. 107, 113, 115, 116. 131. 135, 136, 190] Monte Carlo Methods [35. 41, 57, 76, 83, 87, 98, 112. 115. 135, 152. 154] Multiple Integrals [29. 62. 67. 85. 96, 112. 117, 152. 153] Newton-Cotes Formulas [9. 29. 62. 76, 78, 81. 90, 94. 97. 105. 117. 126. 128. 152, 153. 154. 160. 175. 193. 208] Norms of Vectors and Maurices [9, 19, 29, 40, 49, 62, 90, 94, 96, 101, 117, 128, 145, 153.1921 Orthogonal Polynomials [9, 19, 29, 34, 41), 41, 44, 76, 81, 90, 96, 126, 128, 143, 145. 149. 152, 153, 169] Piruting Strategies [9, 29, 35, 40, 41, 58. 79, 96, 101, 117, 128, 145, 146, 152, 153, 160] Programming [12, 103, 119, 150, 151, 152] QR Algorithm (3. 9, I0, 19, 79, 40, 41, 74, 85, 92, 97, 114, 128, 1.52, 153, 169, 175, Quasi-Newton Methods [29, 96, 97, 139, 152, 153] Quotient Difference Algorithm [3, 29. 62, 78, 79, 86, 112, 152, 200] Relaxation Methods [19, 29, 40, 4|. 62, 90, 139, 152, 199, 207] Remes Algorithm [9. 19. 56, 88, 128, 149, 152, 153] Round off Errors [4, 9, 29. 35, 41, 51, 76, 79, 81, 90, 94, 101, 117, 128, 146, 153, 160, 181, 184, 186, 204] Scientific Computing [5. 71, 98, 103, 150, 151, 152, 158, 159, 160]
```

Secant Method (Convergence) [9, 35, 40, 41, 153, 160] Software for Numerical Analysis [32, 52, 82, 84, 95, 97, 98, 124, 125, 150, 151, 152, 158, 159, 160, 178] SOR Method [10, 29, 40, 41, 49, 137, 139, 152, 160, 175, 199, 207] Stability of Differential Equations [3, 8, 9, 29, 40, 60, 76, 78, 79, 96, 101, 128, 146, 152, 153, 160] Step-size Control for Differential Equations [29, 40, 60, 75, 101, 117, 160] Stiff Differential Equations (9, 29, 40, 57, 60, 98, 117, 152, 153, 160, 173]

## Bibliography and References

1. Aberth, Oliver (1988). Precise Numerical Analysis, Wm. C. Brown, Dubuque,
2. Aburdene, Maurice F. (1988). Computer Simulation of Dynamic Systems, Win. C. Brown, Dubuque, la.
3. Acton, Forman S. (1970). Numerical Methods That Work, Harper &amp; Row, New
4. Adby, P. R., and M. A. H. Dempster (1974). Introduction to Optimization Methods, Halsted Press, New York.
6. Al-Khafaji, Amir Wadi, and John R. Tooley (1986). Numerical Methods in Engineering Practice, Holt, Rinehart and Winston, New York.
5. Aho, Alfred V., John E. Hopcroft, and Jeffrey D. Ullman (1974). The Design and Analysis of Computer Algorithms, Addison-Wesley, Reading, Mass.
7. Ascher, Uri M., Robert M. M. Mattheij, and Robert D. Russell (1988). Numerical Solution of Boundary Value Problems for Ordinary Differential Equations, Prentice Hall, Englewood Cliffs, N.J.
9. Atkinson, Kendall E. (1988). An Introduction to Numerical Analysis, 2nd ed., John Wiley, New York.
8. Atkinson, Kendall E. (1985). Elementary Numerical Analysis, John Wiley, New York.
10. Atkinson, Laurence V., and P. J. Harley (1983). An Introduction to Numerical Methods with Pascal, Addison-Wesley, Reading, Mass.

11. Bailey, Paul B., Lawrence F. Shampine, and Paul E. Waltman (1968). Nonlinear Two Point Boundary Value Problems, Academic Press, New York.
12. Barnard, David T., and Robert G. Crawford (1982). Pascal Programming Problems and Applications, Reston, Reston, Va.
13. Beckman, Charlene E., and Ted Sundstrom (1990). Graphing Calculator Laboratory Manual for Calculus, Addison-Wesley, Reading, Mass.
14. Bender, Carl M., and Steven A. Orszag (1978). Advanced Mathematical Methods for Scientists and Engineers, McGraw-Hill, New York.
15. Bender, Edward A. (1978). An Introduction to Mathematical Modeling, John Wiley, New York.
16. Bennett, William Ralph (1976). Introduction to Computer Applications for Nonscience Students, Prentice Hall, Englewood Cliffs, N.J.
17. Bennett, William Ralph (1976). Scientific and Engineering Problem-Solving with the Computer, Prentice Hall, Englewood Cliffs, N.J.
18. Bitter, Gary G. (1983). Microcomputer Applications for Calculus, Prindle, Weber &amp; Schmidt, Boston.
19. Blum, E. K. (1972). Numerical Analysis and Computation: Theory and Practice. Addison-Wesley, Reading, Mass.
20. Borse, G. J. (1985). FORTRAN 77 and Numerical Methods for Engineers, Prindle, Weber &amp; Schmidt, Boston.
21. Brainerd, Walter S., and Lawrence H. Landweber (1974). Theory of Computation, John Wiley, New York.
22. Brams, Steven J., William F. Lucas, and Philip D. Straffin, eds. (1983). Political and Related Models, Springer-Verlag, New York.
23. Braun, Martin, Courtney S. Coleman, and Donald A. Drew, eds. (1983). Differential Equation Models, Springer-Verlag, New York.
24. Brent, Richard P. (1973). Algorithms for Minimization without Derivatives. Prentice Hall, Englewood Cliffs, N.J.
25. Brigham, E. Oran (1988). The Fast Fourier Transform and Its Applications. Prentice Hall, Englewood Cliffs, N.J.
26. Buck, R. Creighton (1978) Advanced Calculus 3rd ed., McGraw Hill, Ner York.
27. Bunday, Brian D. (1984). Basic Linear Programming, Edward Arnold, Baltimore Md.
28. Bunday, Brian D. (1984). Basic Optimisation Methods, Edward Arnold, Baltimore, Md.
29. Burden, Richard L., and J. Douglas Faires (1985). Numerical Analysis, 3rd ed., Prindle, Weber &amp; Schmidt, Boston.
30. Burnett, David S. (1987). Finite Element Analysis: From Concepts to Applications, Addison-Wesley, Reading, Mass.
31. Carnahan, Brice, H. A. Luther, and James O. Wilkes (1969). Applied Numerical Methods, John Wiley, New York.
32. Carroll, John M. (1987). Simulation Using Personal Computers, Prentice Hall, Englewood Cliffs, N.J.
33. Chapra, Steven C. (1985). Numerical Methods for Engineers: With Personal Computer Applications, McGraw-Hill, New York.
34. Cheney, Ward (1966). Introduction to Approximation Theory, McGraw-Hill, New York.
35. Cheney, Ward, and David Kincaid (1985). Numerical Mathematics and Compuring, 2nd ed. Brooks/Cole, Monterey, Calif
36. Christensen, Mark J. (1981). Computing for Calculus, Academic Press, New York.
37. Chvatal, Vasek (1980). Linear Programming, W. H. Freeman, New York.
38. Coddington, Earl A., and Norman Levinson (1955). Theory of Ordinary Differential Equations, McGraw-Hill, New York.
39. Constantinides, Alkis (1987). Applied Numerical Methods with Personal Computers, McGraw-Hill, New York.
40. Conte, S. D., and Carl de Boor (1980). Elementary Numerical Analysis: An Algorithmic Approach, McGraw-Hill, New York.
41. Dahlquist, Germund, and Ake Bjorck (1974). Numerical Methods, Prentice Hall, Englewood Cliffs, N.J.
42. Danby, J. M. A. (1985). Computing Applications to Differential Equations: Modelling in the Physical and Social Sciences, Reston, Reston, Va.
43. Daniels, Richard W. (1978). An Introduction to Numerical Methods and Optimization Techniques, North-Holland, New York.
44. Davis, Philip J. (1963). Interpolation and Approximarion, Blaisdell, New York.
45. Davis, Philip J., and Philip Rabinowitz (1984). Methods of Numerical Integration, 2nd ed., Academic Press, New York.
46. deBoor, Carl (1978). A Practical Guide to Splines, Springer-Verlag, New York.
7. Deif, Assem. 1986) Sensitiving Analysis in Linear Systems Springer-Verlas New York.
48. Devaney, Robert L. (1990). Chaos, Fractals, and Dynamics: Computer Experiments in Mathematics, Addison-Wesley, Reading, Mass.
39. So. Dixon, I. C. W. 1972) Nonlinear Optimisation, Crane. Russak &amp; Co.. New York.
49. Dew. P.M. and K. R. James (1983), introduction to Numerical Compulation in Pascal, Springer-Verlag, New York.

51. Dodes, Irving Allen (1978). Numerical Analysis for Computer Science, NorthHolland, New York.
52. Dongarra, J. J. (1979). LINPACK: Users' Guide, SIAM, Philadelphia.
53. Dorn, William S., and Daniel D. McCracken (1976). Introductory Finite Mathematics with Computing, John Wiley, New York.
54. Portra N Case Sumies, in Diley. New to 1972). Numerical Methods with Fortran IV Case Studies, John Wiley, New York.
55. Edwards, C. H. (1986). Calculus and the Personal Computer, Prentice Hall, Englewood Cliffs, N.J.
56. Fike, C. T. (1968). Computer Evaluation of Mathematical Functions, Prentice Hall, Englewood Cliffs, N.J.
57. Forsythe, George E., Michael A. Malcolm, and Cleve B. Moler (1977). Computer Methods for Mathematical Computations, Prentice Hall, Englewood Cliffs, N.J.
58. Forsythe, George E., and Cleve B. Moler (1967). Computer Solution of Linear Algebraic Systems, Prentice Hall, Englewood Cliffs, N.J.
59. Fox, L., and D. F. Mayers (1968). Computing Methods for Scientists and Engineers, Oxford University Press, New York.
60. Gear, C. William (1971). Numerical Inizial Value Problems in Ordinary Differ. ential Equations, Prentice Hall, Englewood Cliffs, N.J.
61. George, Alan, and Joseph W. H. Liu (1981). Computer Solurion of Large Sparse Positive Defnite Systems, Prentice Hall, Englewood Cliffs, N.J.
62. Gerald, Curtis F., and Patrick O. Wheatley (1984). Applied Numerical Analysis, 3rd ed., Addison-Wesley, Reading, Mass.
63. Gill, Philip E., Walter Murray, and Margaret H. Wright (1981). Practical Optimization, Academic Press, New York.
64. Giordano, Frank R., and Maurice D. Weir (1985). A First Course in Mathematical Modeling, Brooks/Cole, Monterey, Calif.
65. Goldstine, Herman H. (1977). A History of Numerical Analysis from the 16th through the 19th Century, Springer-Verlag, New York.
65. Golub, Gene H., and Charles F. VanLoan (1989). Matrix Computations, The John Hopkins University Press, Baltimore, Md.
67. Gordon, Sheldon P. (1986). Simpson's Rule for Double Integrals, UMAP Journal, Vol. 7, No. 4, pp. 319-328.
68. Gourlay, A. R., and G. A. Watson (1973). Computational Methods for Matrix Eigenproblems, John Wiley, New York.
69. Greenspan, Donald, and Vincenzo Casulli (1988). Numerical Analysis for Applied Mathematics, Science and Engineering, Addison-Wesley, Reading, Mass.
70. Grove, Wendell E. (1966). Brief Numerical Methods, Prentice Hall, Englewood Cliffs, N.J.
71. Guggenheimer, H. (1987). BASIC Mathematical Programs for Engineers and Scientists, Petrocelli Books, West Hempstead, N.Y.
72. Haberrnan, Richard (1977). Mathematical Models: Mechanical Vibrations, Population Dynamics, and Traffic Flow, Prentice Hall, Englewood Cliffs, N.J.
74. Hager, William W. (1988). Applied Numerical Linear Algebra. Prentice Hall, Englewood Cliffs, N.J.
73. Academic Pes, New No David M. Young (1981) Apied Heraive Mathods.
6. Hamming, Richard W. (1973). Numerical Methods for Scientists and Engineer. 2nd ed., McGraw-Hill, New Yori
78. Henrici, Peter (1964). Elements of Numerical Analysis, John Wiley, New York.
77. Henrici, Peter (1974). Applied and Computational Complex Analysis, Vol. 1, John Wiley, New York.
79. Henrici, Peter (1982). Essentials of Numerical Analysis with Pocket Calculator Demonstrations, John Wiley, New York.
80. Hildebrand, Francis B. (1976). Advanced Calculus for Applications, 2nd ed., Prentice Hall, Englewood Cliffs, N.J.
81. Hildebrand, Francis B. (1974). Introduction to Numerical Analysis, 2nd ed., McGraw-Hill, New York.
83. Hillier, Frederick S., and Gerald Lieberman (1974). Operations Research, 2nd ed., Holden-Day, San Francisco.
82. Hill, David R., and Cleve B. Moler (1989). Experiments in Computational Matrix Algebra, Randorn House, New York.
84. Hopkins, Tim, and Chris Philips (1988). Numerical Methods in Practice Using the NAG Library, Addison-Wesley, Reading, Mass.
85. Hornbeck, Robert W. (1975). Numerical Methods, Quantum, New York.
87. Householder, Alston S. (1953). Principles of Numerical Analysis, McGraw-Hill,
- i. Householder, Alston S. (1970). The Numerical Treatment of a Single Nonline quation, McGraw-Hill, New York
98. Hultauist, Paul F. (1988). Numerical Methods for Engineers and Computer Scientists, Benjamin/Cummings, Menlo Park, Calif.
89. Hundhausen, Joan R., and Robert A. Walsh (1985). Unconstrained Optimization, UMAP Journal, Vol. 6, No. 4, pp. 57-90.

90. Isaacson, Eugene, and Herbert Bishop Keller (1966). Analysis of Numerical Methods, John Wiley, New York.
91. Jacobs, D., ed. (1977). The State of the Art in Numerical Analysis, Academic Press, New York.
92. Jacques, Ian. and Colin Judd (1987). Numerical Analysis, Chapman and Hall, New York.
93. James, M. L., G. M. Smith, and J. C. Wolford (1985). Applied Numerical Methods for Digital Computation, 3rd ed., Harper &amp; Row, New York.
94. Jensen, Jens A., and John H. Rowland (1975). Methods of Computation: The Linear Space Approach to Numerical Analysis, Scott, Foresman, Glenview, III.
5. Jepsen, Charles H., and Eugene Herman (1988). The Matrix Algebra Calculato inear Algebra Problems for Computer Solution, Brooks/Cole, Pacific Grov Calif.
96. Johnson, Lee W., and R. Dean Riess (1982). Numerical Analysis, 2nd ed., Addison-Wesley, Reading, Mass.
97. Johnston, R. L. (1982). Numerical Methods: A Software Approach, John Wiley, New York.
98. Kahaner, David, Cleve Moler, and Stephen Nash (1989). Numerical Methods and Software, Prentice Hall, Englewood Cliffs, N.J.
99. Keller, Herbert Bishop (1976). Numerical Solution of Two Point Boundary Value Problems, SIAM, Philadelphia.
100. Kincaid, David, and Ward Cheney (1991). Numerical Analysis Mathematics of Scientific Computing, Brooks/Cole, Pacific Grove. Calif.
101. King, J. Thomas (1984). Introduction to Numerical Computation, McGraw Hill, New York.
102. Klamkin, Murray S. (1987). Mathematical Modeling: Classroom Notes in Applied Mathematics, SIAM, Philadelphia.
103. Knuth, Donald E. (1981). The Art of Computer Programming, Vol. 2, Seminumerical Algorithms, 2nd ed., Addison-Wesley, Reading, Mass.
104. Kreyszig, Erwin (1983). Advanced Engineering Mathematics, 5th ed., John Wiley, New York.
105. Kunz, Kaiser S. (1957). Numerical Analysis, McGraw-Hill, New York.
106. Lambert, I. D. (1973). Computational Methods in Ordinary Differential Equa tions, John Wiley, New York.
107. Lancaster, Peter (1976). Mathematics: Models of the Real World, Prentice Hall. Englewood Cliffs, N.J.
108. Lapidus, L., and J. H. Seinfeld (1971). Numerical Solution of Ordinary Differential Equations. Academic Press, New York.
109. Lawson, C. L., and R. J. Hanson (1974). Solving Least-Squares Problems, Prentice Hall, Englewood Cliffs, N.J.
110. Lax, Peter, Samuel Burstein, and Anneli Lax (1976). Calculus with Applications and Computing, Springer-Verlag, New York.
22. I1l. Leinbach, L. Carl (1991). Calculus Laboratories Using DERIVE, Wadsworth, Belmont, Calif.
112. Lindfield, G. R., and J. E. T. Penny (1989). Microcomputers in Numerical Analysis, Halsted Press, New York
113. Lucas, William F., Fred S. Roberts, and Robert M. Thrall, eds. (1983). Discrete and System Models, Springer-Verlag, New York.
114. Luke, Yudell L. (1975). Mathematical Functions and Their Applications, Academic Press, New York.
115. Maki, Daniel P., and Maynard Thompson (1973). Mathematical Models and Applications, Prentice Hall, Englewood Cliffs, N.J.
116. Marcus-Roberts, Helen, and Maynard Thompson, eds. (1983). Life Science Models, Springer-Verlag, New York.
117. Maron, Melvin J., and Robert J. Lopez (1991). Numerical Analysis: A Practical Approach, 3rd ed., Wadsworth, Belmont, Calif.
118. Mathews, John H. (1988). Complex Variables for Mathematics and Engineering. Wm. C. Brown, Dubuque, la.
119. McCalla, Thomas Richard (1967). Introduction to Numerical Methods and FORTRAN Programming, John Wiley, New York.
120. McCarty, George (1975). Calculator Calculus, Page-Ficklin Publications, Palo Alto, Calif.
121. McCormick, John M., and Mario G. Salvadori (1964). Numerical Methods in FORTRAN, Prentice Hall, Englewood Cliffs, N.J.
122. McNeary, Samuel S. (1973). Introduction to Computational Methods for Students of Calculus, Prentice Hall, Englewood Cliffs, N.J.
123. Miel, George J. (1981). Calculator Demonstrations of Numerical Stability, UMAP Journal, Vol. 2, No. 2, pp. 3-7.
124. Miller, Webb (1984). The Engineering of Numerical Software, Prentice Hall, Englewood Cliffs, N.J.
125. Miller, Webb (1987). A Sofiware Tools Sampler, Prentice Hall, Englewood Cliffs. N.J.
126. Milne, William Edmund (1949). Numerical Calculus, Princeton University Press, Princeton, N.J.
127. Moore, Ramon E. (1966). Interval Analysis, Prentice Hall, Englewood Cliffs,

128. Morris, John L. (1983). Computational Methods in Elementary Numerical Analysis. John Wiley. New York.
129. Moursund, David C., and Charles S. Duris (1967). Elementary Theory and Application of Numerical Analysis, McGraw-Hill, New York.
130. Murphy, J., D. Ridout, and Brigid McShane (1988). Numerical Analysis, Algorithms and Computation. Halsted Press, New York.
4. Macmillan, New York.
5. 132, Noble, Ben, and James W. Daniel (1977). Applied Linear Algebra, 2nd ed., Prentice Hall. Englewood Cliffs, N.J.
133. Nonweiler, T. R. E. (1984). Computational Mathematics: An Introduction to Numerical Approximation, Halsted Press, New York.
134. Oldknow, Adrian, and Derek Smith (1983). Learning Mathematics with Micros, Halsted Press. New York.
135. Olinick, Michael (1978). An Iniroduction to Mathematical Models in the Social and life Sciences. Addison Wesley. Reading, Mass.
136. O'Neil. Peter V. (1991). Advanced Engineering Mathematics. 3rd ed., Wadsworth. Belmont. Calif
137. Orega, James M. (1972) Numerical Analysis. Academic Press. New York.
138. Ortega, James M., and William G. Poole (1981). An Introduction to Numerical Methods for Differential Equations, Pitman, Marshfield, Mass.
139. Ortega, James M., and W. C. Rheinboldt 1970). Herative Solurion of Nonlinear Equations in Sereral Variables, Academic Press, New York.
140. Parlett, Beresford N. (1980). The Symmetric Eigenvalue Problem, Prentice Hall, Englewood Cliffs, N.J.
141. Pearson, Carl E. (1986i. Numerical Melhuds in Engineering and Science, Van Nostrand Reinhold. New York.
142. Pennington. Ralph H. (1970). Introductory Computer Methods and Numerical Analysis, 2nd ed., Macmillan, New York.
143. Pettofrezzo, Anthony J. (1984). Introductory Numerical Analysis. Orange Publishers, Winter Park, Fla.
144. Phillips. G. M., and P. J. Taylor (1974). Theory and Applications of Numerical Analysis. Academic Press. New York.
145. Pizer, Stephen M. (1975). Numerical Compuzing and Mathematical Anulysis, Science Research Associates, Chicago.
146. Pizer, Stephen M., with Victor L. Wallace (1983). To Compute Numerically: Concepts and Strategies, Little, Brown, Boston.
147. Principle Cortin in at and science tankin Bele du As craper trine.
148. Potts, J. Frank, and J. Walter Oler (1989). Finite Element Applications with Microcomputers, Prentice Hall. Englewood Cliffs, N.J.
149. Powell, Michael James David (1981). Approximution Theory and Methods C'ambridge University Press, New York
150. Press, William H., Brian P. Flannery, Saul A. Teukolsky, and William T. Vetterling (1988). Numerical Recipes in C: The Art of Scientific Computing, Cambridge University Press, New York.
151. Press, William H., Brian P. Flannery, Saul A. Teukolsky, and William T. Vetterling (1989). Numerical Recipes in Pascul: The Art of Scientific Computing. Cambridge University Press, New York.
152. Press, William H., Brian P. Flannery, Saul A. Teukolsky, and William T. Vetter ling (1986). Numerical Recipes: The Art of Scientific Computing. Cambridge University Press, New York.
153. Ralston, Anthony, and Philip Rabinowitz (1978). A First Course in Numerica Analysis, 2nd ed., McGraw-Hill, New Yorl
154. Ralsion. Anthony, and Herbert S. Wilf (1960). Mathematical Merhods for Digi. tal Computers, John Wiley, New York.
155. Ramirez, Robert W. (1985). The FFT, Fundamentals and Concepts, Prentice Hail, Englewood Cliffs, N.J.
156. Rheinbuldi, Werner C. (1981). Algorithms for Finding Zeros of Functions, The UMAP Journal, Vol. 2. No. 1. pp. 43-72.
157. Rice, John R. (1969). The Approximation of Functions, Addison-Wesley, Reading, Mass.
158. Rice, John R. (1980). Mathematical Aspects of Scientific Software, SpringerVerlag, New York.
59. Rice, John R. (1981) Matrix Compulations and Mathematical Software, McGraw-Hill, New York
160. Rice, John Rischard (1983). Numericul Methods, Software and Analysis: IMSI Reference Edition. McGraw-Hill, New York.
161. Rivlin, Theodore J. (1969). An Introduction to the Approximation of Functions, Blaisdell, Waltham, Mass.
162. Rosser. J. Barkley, and Carl de Boor (1979). Pocket Calculator Supplement for Calculus, Addison-Wesley, Reading, Mass.
163. Salvadori, Mario G., and Melvin L. Baron (1961). Numerical Methods in Engineering, 2nd ed., Prentice Hall, Englewood Cliffs, N.J.
164. Sandefur, James I. (1990). Discrete Dynamical Systems: Theory and Applications, Oxford University Press, New York.
165. Scaizo, Frank, and Rowland Hughes (1977). A Compuler Approach in Introductory College Mathematics, Mason/Charter, New York.

166. Scarborough, James B. (1966). Numerical Mathematical Analysis, The Johns Hopkins University Pross, Baltimore, Md.
167. Scheid, Francis (1968). Theory and Problems of Numerical Analysis, McGrawHill, New York.
168. Schultz, M. H. (1966). Spline Analysis, Prentice Hall, Englewood Clifts, N.J.
169. Schwarz, Hans Rudolf, and J. Waldvogel (1989). Numerical Analysis: A Comprehensive Introduction, John Wiley. New York.
170. Scraton, R. E. (1984). Basic Numerical Methods: An Introduction to Numerical Mathematics on a Microcomputer. Edward Amold, Baltimore, Md.
171. Sewell, Granville (1988). The Numerical Solution to Ordinary and Partial Differential Equations, Harcourt Brace Jovanovich, New York.
172. Shamipine, Lawrence F., and Richard C. Allen (1973). Numerical Compuring: An Introduction, Saunders, Philadelphia.
173. Shampine, Lawrence F. and M. K. Gordon (1975). Computer Solution of Ordinary Differential Equations: The Initial Value Problem, W. H. Freeman, San
9. 17a, Shop. 174. Shoup. Terry E. (1979). A Practical Guide to Computer Methods for Engineers, Prentice Hail, Englewood Cliffs, N.T.
175. Shoup, Terry F. (1983). Numerical Methods for the Personal Computer, Prentice Hall, Englewood Cliffs. N.J.
176. Sicks. Jon L. (1985). Investigating Secondary Mathematics with Computers, Prentice Hall. Englewood Cliffs, N.J.
177. Simmons, George F. (1972). Differential Equations: With Applications and Historical Notes, McGraw-Hill, New York.
178. Smith, B. T., J. M. Boyle, J. Dongarra, B. Garbow, Y. Ikebe, V. C. Klema, and C. B. Moler (1976). Matrix Eigensystem Rourines: EISPACK Guide, 2nd ed., Vol. 6 of Lecture Notes in Computer Science, Springer-Verlag. New York.
179. Smith, David A. (1976). INTERFACE: Calculus and the Computer. Houghton Mifflin, Boston.
180. Smith, G. D. (1978) The Numerical Solution of Purtial Differential Equations, 2nd ed., Oxford University Press, New York.
181. Smith, W. Allen (1986). Elementary Numerical Analysis, Prentice Hall, Englewood Cliffs. N.J.
182. Snyder. Martin Avery (1966). Chebyshev Methods in Numerical Approximation. Prentice Hall. Englewood Cliffs, N.J.|
183. Stanton, Ralph G. (1961). Numerical Merhods for Science and Engineering, Prentice Hall, Englewood Cliffs, N.J.
184. Stark, Peter A. (1970). Introduction to Numerical Methods. Macmillan, Toronto. Ontario.
185. Strang. G., and G. Fix (1973). An Analysis of the Finite Element Method, Prenlice Hall, Englewood Cliffs, N.J.
186. Strecker. George E. (1982). Round Numbers: An Introduction to Numerical Expression, UMAP Journal, Vol. 3, No. 4, pp. 425-454.
187. Stroud, A. H. (1971). Approximate Calculation of Multiple Inegrals, Prentice Hall. Englewood Cliffs. N.J.
188. Stroud, A. H., and Don Secrest (1966). Gaussian Quadrature Formulas. Prentice Hall, Englewood Cliffs. N.J.
89. Szidarovszky, Ferenec, and Sidney Yakowitz (1978). Principles and Procedure of Numerical Analysis, Plenum Press, New York
190. Thompson. William 1. (1984). Computing in Applied Science. John Wiley. Ver
191. Todd, John (1979). Baste Numerical Mathematics, Vol. I: Numerical Analysis, Academic Press, New York.
27. 192 Todd, John (1977). Basic Numerical Mathematics. Vol. 2: Numerical Algebra. Academic Press, New York.
193. Tompkins, Charles B., and Walter L. Wilson (1969). Elementary Numerical Analysis, Prentice Hall, Englewood Cliffs, N.J.
194. Traub, J. F. (1964). Herative Methods for the Solution of Equations, Prentice Hall, Englewood Cliffs. N.J.
195. Tuma, Jan J. (1989). Handbook of Numerical Calculations in Engineering. McGraw-Hill, New York.
196. Turner, Peter R. (1989). Guide to Numerical Analysis, CRC Press, Boca Raton, Fla.
197. Vandergraft, James S. (1983). Introduction to Numerical Computations, Academic Press, New York.
198. VanIwaarden, John L. (1985). Ordinary Differential Equations with Numerical Techniques, Harcourt Brace Jovanovich, New York.
199. Varga, Richard S. (1962). Matris Iterative Analysis, Prentice Hall. Englewond Cliffs, N.J.
200. Wachspress, Eugene L. (1966). Iterative Solution of Elliptic Systems, Prentice Hall, Englewood Cliffs, N.J.
201. Wendroff, Burton (1966). Theoretical Numerical Analysis, Academic Press, New York.
202. Wilkes. Maurice Vincent (1966). A Shors Introduction to Numerical Analysis, Cambridge University Press, New York.
203. Wilkinson. J. H. (1965). The Algebraic Eigenvalue Problem, Oxford University Press, New York.

204. Wilkinson, J. H. (1963). Rounding Errors in Algebraic Processes, Prentice Hall, Englewood Cliffs, N.J.
205. Wilkinson, J. H., and C. Reinsch (1971). Handbook for Automatic Computation, Vols. 1 and 2, Springer-Verlag, New York.
206. Yakowitz, Sidney, and Ferenec Szidarovszky (1989). An Introduction to Nurerical Computations, 2nd ed., Macmillan, New York.
207. Young, David M. (1971). Ierasive Solusion of Large Linear Systems, Academic Press, New York
208. Young, David M., and Robert Todd Gregory (1972). A Survey of Numerical Mashematics, Vols. 1 and 2, Addison-Wesley, Reading, Mass.
209. Zienkiewicz, O. C., and R. L. Taylor (1989). The Finite Element Method, 4th ed., McGraw-Hill, New York.
210. Zohar, Shalhav (1979). Faster Fourier Transformation: The Algorithm of S. Winograd, Jet Propulsion Laboratory, Pasadena, Calif.

## Answers to Selected Exercises

## Section 1.1 Review of Calculus

<!-- formula-not-decoded -->

3. (я) с = 1 - ГЕ

4. (a) MI= -5/4, M2 = 5

5. (8) c = 0

6. (а) с = 1

7. c = 4/3

9. (8) *' cois(x)

<!-- formula-not-decoded -->

11. (a) 2 (b) 1

15. 13л/3, apply the Mean Value Theorem for Integrals

16. Let the n roots of P(x) be x0, xl,..., in-y. Venify that the hypotheses of the Generalized Rolle's Theorem are satisfied. Therefore, there exists c € (a, b) such that pin-l' (c) = 0.

## Section 1.2 Binary Numbers

1. (a) The computer's answer is not 0 because 0.1 is not an exact binary fraction. (b) 0 (exactly)

2. (a) 21
2. (c) 254
3. (a) 0.84375
4. (c) 0.6640625
4. (a) 1.4140625
5. (a) V2 - 1.4140625 = 0.000151062...
6. (a) 10111(w
8. (c) 101111010w0
7. (a) 0.011lewo (c) 0.10111 wo
10. 8(a) 0.00011 we (c) 0.00 lema
9. (a) 0.006250000...

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

16. (a) 10 = 20five (c) 721 = i0341jve
17. (b) $ = 0.Ztive

## Section 1.3 Error Analysis

1. (a) x = 2.71828182, F = 2.7182, ix - T) = 0.00008182, (r- f)/x = 0.00003010, four significant digits

<!-- formula-not-decoded -->

3. (a) Pl - pa = 1.414 + 0.09125 = 1.505, p1p2 = (1.414)(0.09125) = 0.1290
4. The error involves loss of significance.

<!-- formula-not-decoded -->

5. (a) In(1x + 2)/x) or In(1 + !/x) (c) cos(2x)

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Section 2.1 Iteration for Solving * = g(x)

1. (a) 8 € C[O, 1], g maps [0, 1] onto [3/4, 1| S [0, 1], and |g' (x)' = 1 - x/21 = x/2 ≤ 1/2 = 1 on |0, 11. Therefore, the hypotheses of Theorem 2.2 are satisfied and g has a unique fixed point on [0, 1].

<!-- formula-not-decoded -->

- (e) The sequence in part (t) does not converge to P = 2. The sequence in part (c)
- converges to P = 4.
1. P = 2. g'(2) = S, iteration will no: converge to P = 2.
- S. P = 2u7 where n is any integer, g'(P) = 1: Theorem 2.3 gives no information regarding convergence.
9. (a) g(3) = 05(3) + 1.5 = 3
- (c) Proof by mathematical induction. If n = 1, then |P - pıl = iP pol/2. by part (b). Induction hypothesis: Assume chat |P- px| = !P - po:/2* . Show statement is true for n = k + 1:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Section 2.2 Bracketing Methods for Locating a Root

1. 1o = (0.11 + 0.12)/2 = 0.115

A (0.115) = 254,403

11 = (0.11 + 0.115)/2 = 0.1125

A(0.1125) = 246.072

12 = (0.1125 + 0.115) /2 = 0.11375

A(O.11375) = 250,198

3. There are many choices for intervals a, b] on which f (a) and f (b) have opposite sign. The following answers are one such choice.
2. (a) f(1) &lt; 0 and f(2) &gt; O, so there is a root in [1, 2]; also fi-1) &lt; 0 and f(-2) &gt; 0, so there is a root in [-2, - 1].

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

6. co = 3.6979549, c| = 3.6935108, c2 = 3.6934424, cз = 3.6934414
2. 7 - 2 11. Find N such that N+1 &lt; 5×10-9.
14. The bisection method will never converge (assuming that Cn # 2) tox = 2.

## Section 2.3 Initial Approximation and Convergence Criteria

1. There is a root near x = -0.7. The interval [-1, 0] could be used.
3. There is a root near x = 1. The interval [-2, 2} could be used.
5. There is one root near x = 1.4. The interval [1, 2] could be used. There is a second root near x = 3. The interval 12, 41 could be used.

## Section 2.4 Newton-Raphson and Secant Methods

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

14. No, because f'(x) is not continuous at the root p = O. You could also try computing terms with 8(Px-1) = - 2pk-, and see that the sequence diverges.

<!-- formula-not-decoded -->

## Section 2.5 Aitken's, Steffensen's, and Muller's Methods

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

| Pn                               | In Aitken's                                                |
|----------------------------------|------------------------------------------------------------|
| 0.06225681 0.00390619 0.00097656 | -0.26437542 -0.00158492 -0.00002391 0.01562119 -0.0000003" |

## 7. 8(x) = (6 + x)1/2

|                                         | Pr an Aitken's ....                         |
|-----------------------------------------|---------------------------------------------|
| 2.91547595 2.99960758 &#124; 2.99993460 | 3.00024351 3.00000667 3.00000018 3.00000001 |

9. Solution of cas(x) - 1 = 0.

Pr Steffensen's

0.5

| 0.12171517

0.24465808

- 1 0.05318 / 0.00377648

0.00000003

- 0.00188824
11. The sum of the infinite series is S = 99.
13. The sum of the infinite series is S = 4.
15. Muller's method for f(x) = x3-x - 2.

| Sn                | Tr                                          |
|-------------------|---------------------------------------------|
| 30090L 5.79346521 | 98.9999988 99.0000017 98.9999988 98.9999992 |

| Pr         |      S(pn) |
|------------|------------|
|            | -2         |
|            | -1.472     |
|            | -0.656     |
| 1.52495614 |  0.021316  |
| 1.52135609 | -0.0001404 |
| 1.52137971 | -1e-08     |

## Section 3.1 Introduction to Vectors and Matrices

<!-- formula-not-decoded -->

2. A = arecos(-16/21) &amp; 2.437045 radians
3. (a) Assume that X, Y # O. X. Y = 0 iff cos(0) = 0 iff 0 = (2n + 1)] if X and Y are orthogonal.

<!-- formula-not-decoded -->

## Section 3.2 Properties of Vectors and Matrices

<!-- formula-not-decoded -->

5. (a) 33 (c) The determinant does not exist because the matrix is not square.

8. (AB)(B-'A"') = A(BB-')A ' = (AI)A-' = AA-' = 1. Similarly, (B-' A-'XAB) = I. Therefore, (AB) -' = B-'A-'
10. (a) MN (b) M(N - 1)

<!-- formula-not-decoded -->

## Section 3.3 Upper-triangular Linear Systems

<!-- formula-not-decoded -->

## Section 3.4 Gaussian Elimination and Pivoting

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Section 3.5 Triangular Factorization

<!-- formula-not-decoded -->

6. The triangular factorization A = LU is

<!-- formula-not-decoded -->

## Section 3.6 Iterative Methods for Linear Systems

1. (a) Jacobi iteration
2. (b) Gauss-Seidel Iteration

P1 = (3.75, 1.05)

P: = (3.75, 1.8)

P2 = (4.2, 1.05)

P3 = (4.0125, 0.96)

Iteration will converge to (4, 1).

3. (a) Jacobi iteration

PI = (-1, - 1)

P2 = (-4,-4)

P3 = (-13, - 13)

The iteration diverges away from the solution P = (0.5, 0.5).

5. (a) Jacobi iteration

PI = (2, 1.375, 0.75)

P2 = (2.125, 0.96875, 0.90625)

Рз = (2.0125, 0.95703125, 1.0390625)

Iteration will converge to P = (2, 1, 1).

- (b) Gauss-Seidel iteration

P1 = (2, 0.875, 1.03125)

P2 = (1.96875, 1.01171875, 0.989257813)

Рз = (2.00449219, 0.99753418, 1.0017395)

Iteration will converge to P = (2, 1, 1).

<!-- formula-not-decoded -->

## Section 3.7 Iteration for Nonlinear Systems

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

P2 = (4.0125, 0.9975)

Pз = (3.999375, 1.000125)

Iteration will converge to (4, I).

- (b) Gauss-Seidel iteration

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

P3 = (-121, -361)

The iteration diverges away from the solution P = (0.5, 0.5).

<!-- formula-not-decoded -->

| Fixed point iteration   | Fixed point iteration   | Seidel iteration             | Seidel iteration     |
|-------------------------|-------------------------|------------------------------|----------------------|
| Pk                      |                         | PK                           | 9k                   |
| 0-N8                    | 2.0 1.9975              | 1.1 1.12 1.1160016 1.1165151 | 2.0 1.9964 1.9966327 |
| 1.1165508               | 1.9963984               |                              |                      |
| 1.1165151               | 1.9966032               |                              | 1.9966032            |

<!-- formula-not-decoded -->

|               | Solution of the linear system: J (Px)dP = - F(Pk)          | Px+dP             |
|---------------|------------------------------------------------------------|-------------------|
|               | 221[0056307-1-006]                                         | 1.192437 1.221849 |
| 19243 1.22184 | 523848.0 -8.0 2.43697 -0.00022787 -0.000476] - - 0.00074)) | 1.192309 1.221601 |

- (a) Therefore, (p1, 91) = (1.192437, 1.221849) and (p2, 92) = (1.192309, 1.221601).
- (b) Therefore, (P1, 41) = (-0.2904762, - 0.1238095) anc (p2, 92) = (-0.2860634, -0.1181872)
8. (b) The values of the Jacobian determinant at the solution points are |J (1, 1)| = 0 and |J (-1, - 1)| = 0. Newton's method depends on being able to solve a linear system where the matrix is J(Pn, 9n) and (Pn, 9n) is near a solution. For his example, the system equations are ill conditioned and thus hard to solve wirl precision. In fact, for some values near a solution we have J (so. yo = 0, fo
12. (a) Note: As with derivatives, we have - f(x, y). F(X) was defined as F(X) = [fI (x],..,xn) ... fm (x],..., Xn)]; thus, by scalar multipliwhere jik = (cfi(x1,.... xin)) = ca - fi(x),....Xn). Therefore, by the detinition of scalar multiplication, we have (cF(X)) = c/(F(X).

| PK.        | Solution of the linear system: J (Px) dP = -F(Px) P,tdP                                              |
|------------|------------------------------------------------------------------------------------------------------|
|            | -0.4 - 1.0 00000905=- 004 -0.4 0.0761905 000] -0.290476: -0.123809:                                  |
| L-0.280%5) | [-0.5809524 -1.07 [0.00441287 Г0.00818597 1-0.286063‹ -1.0-0.2476190&#124;&#124;0.0056223 0.0058050] |

## Section 4.1 Taylor Series and Calculation of Functions

<!-- formula-not-decoded -->

3. At Xo = 0 the derivatives of f(x) are undefined. But at xo = 1 the derivatives are defined.
13. (d)

<!-- formula-not-decoded -->

## Section 4.2 Introduction to Interpolation

1. (a) Use x = 4 and get b3 == —0.02, bz = 0.02, b, = -0.12, bo = 1.18. Hence P(4) = 1.18.
2. (b) Use x = 4 and get dz = -0.06, d1 = -0.04, do = -0.36. Hence P'(4) = —0.36.
3. (c) Use x = 4 and get i4 = —0.005, i = 0.01333333, iz = -0.04666667, in = 1.47333333, io = 5.89333333. Hence I (4) = 5.89333333. Similarly, use * = 1 and get 7(1) = 1.58833333.

<!-- formula-not-decoded -->

- (d) Use x = 5.5 and get b3 = -0.02, bz = -0.01, b1 = -0.255, bo = 0.2575. Hence P(5.5) = 0.2575.

## Section 4.3 Lagrange Approximation

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Section 4.4 Newton Polynomials

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Section 4.5 Chebyshey Polynomials

9. (a) In(x + 2) = 0.69549038 + 0.49905042x - 0.14334605x2 + 0.04909073x3 (b) |/(4)(x)1/ (23(41)) ≤1-61/123(41)) = 0.03125000
11. (a) cos(x) ≤ 1-0.46952087×2
3. (b) |/ (3) (x)1/(22(3!)) ≤ | sin(1)1/ (22(3!) = 0.03506129

## 13. The error bound for Taylor's polynomial is

<!-- formula-not-decoded -->

The error bound for the minimax approximation is

<!-- formula-not-decoded -->

## Section 4.6 Padé Approximations

<!-- formula-not-decoded -->

## Section 5.1 Least-squares Line

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Section 5.2 Curve Fitting

<!-- formula-not-decoded -->

6.

|     | Using linearization    | Minimizing least squares   |
|-----|------------------------|----------------------------|
| (a) | 1000 1+4.3018e-1.08021 | 1000 I+4.2131e-1.04551     |
|     |                        | 5000 1 + 8.9987e-0.81157   |

<!-- formula-not-decoded -->

## Section 5.3 Interpolation by Spline Functions

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Section 5.4 Fourier Series and Trigonometric Polynomials

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Section 6.1 Approximating The Derivative

1. f(x) = sin(x)
3. f(x) = sin(x)

|       |   Approximate f'(x). formula (3) |   Error in the approximation |   Bound for the truncation enor |
|-------|----------------------------------|------------------------------|---------------------------------|
| 0.1   |                         0.695546 |                   0.0011606  |                      0.00127474 |
| 0.01  |                         0.696695 |                   1.1609e-05 |                      1.2747e-05 |
| 0.001 |                         0.696707 |                   1.09e-07   |                      1.27e-07   |

|          | proximate f'l rmula (1   | Estor in the approximation   | Bound for the truncation error   |
|----------|--------------------------|------------------------------|----------------------------------|
| 0.1 0.01 | 0.696704390 0.696706710  | 0.000002320 -0.000000001     | 0.000002322 0.000000000          |

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

|            | ApProximation to                      | Error in the approximation             |
|------------|---------------------------------------|----------------------------------------|
| 0.01 0.001 | 0. 360144060 0. 360001400 0.360000000 | -0.000144060 - 0.000001400 0.000000000 |

<!-- formula-not-decoded -->

|                | Approximation to fy (2,3)           | Error in the approximation            |
|----------------|-------------------------------------|---------------------------------------|
| 0.1 0.01 0.001 | 0.160064030 0.160000600 0.160000000 | -0.000064030 -0.000000600 0.000000000 |

10. (a) Formula (3) gives l'(1.2) = - 13.5840 and E(1.2) = 11.3024. Formula (10) gives I'(1.2) 5 - 13.6824 and E (1.2) = 11.2975.
2. (b) Using differentiation rules from calculus, we obrain I'(1.2) = -13.6793 and E(1.2) ~ 11.2976.

12.

|       | App. f'(x), equation (17)   | Error in the approximation   | Equation (19), total error bound round-offl (truc.l                         |
|-------|-----------------------------|------------------------------|-----------------------------------------------------------------------------|
| 0.001 | -0.93050 -0.93200 -0.93000  | -0.00154 -0.00004 -0.00204   | 0.00005 + 0.00161=0.00166 0.00050 + 0.00002=0.00052 0.00500+0.00000=0.00500 |

<!-- formula-not-decoded -->

|                | App. f'(x). equation (22)   | Error in the approximation   | Equation (24), total error bound round-offl + (trunc.&#124;             |
|----------------|-----------------------------|------------------------------|-------------------------------------------------------------------------|
| 0.1 0.01 0.001 | -0.93206 - 0.93208 -0.92917 | 0.00002 0.00004 -0.00287     | 0.00008+0.00000=0.00008 0.00075+0.00000=0.00075 0.00750+0.00000=0.00750 |

## Section 6.2 Nurnerical Differentiation Formulas

1. f(x) = In(x)
2. (a) f"(5) = -0.040001600 (b) f"(5) = -0.040007900
3. (c) f"(5) = -0.039999833

The answer in part (b) is most accurate.

<!-- formula-not-decoded -->

3. f(x) = In(x)
2. (a) f"(5) = 0.0000 (b) f"(5)=-0.0400

The answer in part (b) is most accurate

- (c) f"(5) = 0.0133 (d) f"(5) =-0.0400 =-1/52

<!-- formula-not-decoded -->

<!-- image -->

## Section 7.1 Introduction to Quadrature

| 1. (a) f(x) = sin(xx)   | trapezoidal rule           |      0.0 |
|-------------------------|----------------------------|----------|
|                         | Simpson's rule             | 0.666667 |
|                         | Simpson's § rule           | 0.649519 |
|                         | Boole's rute               | 0.636165 |
| (c) f(x) = sin(Nx)      | trapezoidal rule           | 0.420735 |
|                         | Simpson's rule             | 0.573336 |
|                         | Simpson's 3 rule           | 0.583143 |
|                         | Boole's rule               | 0.593376 |
| 2. (a) f(x) = sin(Tx)   | Composite trapezoidal rule | 0.603553 |
|                         | Composite Simpson rule     | 0.638071 |
|                         | Boole's rule               | 0.636165 |
| (b) f(x) = sin((x)      | Composite trapezoidal rule | 0.577889 |
|                         | Composite Simpson rule     | 0.592124 |
|                         | Boole's rule               | 0.593376 |

## Section 7.2 Composite Trapezoidal and. Simpson's Rule

1. (a) F(x) = arctan(x), F(1) - F(-1) = 7/2 ~ 1.57079632679
2. (i): M = 10, h = 0.2, T(f, h) = 1.5674630569L, ET(f, h) = 0.00333326989
3. (ii): M = 5, h = 0.2, S(f, h) = 1.57079538809, Es(f, h) = 0.00000093870
4. (i): M = 10, h = 0.375, T(f, h) = 3.04191993765,
5. ()(x)=2/x, F(4)- F(j) = 3

<!-- formula-not-decoded -->

- (ii): M = 5, h = 0.375, S(f, h) = 3.00762208163, Es(f, h) = -0.00762208163
2. (a) Só VI + 9x*dx = 1.54786565469019
- (i): M = 10, T (f, 1/10) = 1.55260945
- (ü): M = 5, S(f, 1/10) = 1.54786419
3. (a) 27J0x3V1+9x4dx = 3.5631218520124
- (i): M = 10, T (f, 1/10) = 3.64244664
- (ii): M = 5, S(f, 1/10) = 3.56372816
- (т/3 - 0)h~)/12 &lt; 5 x 10 108 &lt; M?. Solve and get 4374.89 ≤ M; since M must be an integer, M = 4375 and h = 0.000239359.
9. (a) Use the bound |f (x)| = |cos(x)| ≤ | cos(0)) = 1, and obtain ((т/3-0)44) /180 &lt; 5×10-9; then substitute h = 7/ (6M) and get 75 /34,992 x 10° ≤ M4: since M must be an integer, M = 18 and h = 0.029088821.

| 10.        | h                         | T(J.h)                                               | ET (J, 4) = 0(h2)                                 |
|------------|---------------------------|------------------------------------------------------|---------------------------------------------------|
| - N 4 8 16 | 0.2 0.1 0.05 0.025 0.0125 | 0.1990008 0.1995004 0. 1996252 1. 1996564 0. 1996642 | 0.0006660 0.0001664 0.0000416 0.0000104 0.0000026 |

## Section 7.3 Recursive Rules and Romberg Integration

<!-- image -->

|       | R(J.0)                      | R(J.1)                | R(J. 2)    |
|-------|-----------------------------|-----------------------|------------|
| • - 2 | 2.88 2.10564024 L :78167637 | 1.84752031 1.67368841 | 1.6620996? |

10. (i) For SUx dx, Romberg integration converges slowly because the higher derivatives of the integrand f(x) = Vt are not bounded near x = 0.

## Section 7.5 Gauss-Legendre Integration (Optional)

1. Ja 61° d1 = 64 (b) G(S.2) = 58.6666667 3. l' sin(r)/t dr = 0.9460831 (b) G(j, 2) = 0.9460411 6.(a) N=4 (b) N = 6
8. If the fourth derivative does not change too much, then The truncation error term for the Gauss-Legendre rule will be less than the truncation error term for Simpson's rule.

## Section 8.1 Minimization of a Function

- 3(a)/(x)=483- 8x'-11x +5; f(x) = 12x° - 16x - 11;

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

- I1. "Reflecting" the triangie through the side BG implies that the terminal points of of the vectors W. M. and R all lie on the same line segment. Thus, by the definition of scalar multiplication and vector addition, we have R - W = 2(M W) or R = 2M - W.

## Section 9.1 Introduction to Differential Equations

<!-- formula-not-decoded -->

## Section 9.2 Euler's Method

| * (h = 0.1)   |   1k (h = 0.2) |
|---------------|----------------|
|               |          1     |
|               |          0.8   |
|               |          0.648 |

<!-- image -->

## 650 ANSWERS TO SELECTED EXERCISES

6. Pk+1 = Pk + (0.02Px- 0.00004P2) 10 fork = 1,2,....8.
9. No. For any M, Euler's method produces 0 &lt; y1 &lt; y2 &lt; ... &lt; yM. The mathematical solution is y(t) = tan(1) and y(3) &lt; 0.

|      |             |                                | PK                         | PK                             |
|------|-------------|--------------------------------|----------------------------|--------------------------------|
| Year |             | Actual population at ik, P(1k) | Euler rounded at each step | Euler with more digits carried |
| 1900 | 0.0         | 76.1                           | 76.1                       | 76.1                           |
| 1910 | 10.0        | 92.4                           | 89.0                       | 89.0035                        |
| 1920 | &#124; 20.0 | 106.5                          | 103.6                      | 103.6356                       |
| 1930 | &#124; 30.0 | 123.1                          | 120.0                      | 120.0666                       |
| 1940 | 40.0        | 132.6                          | 138.2                      | 138.3135                       |
| 1950 | 50.0        | 152.3                          | 158.2                      | 158.3239                       |
| 1960 | 60.0        | 180.7                          | 179.8                      | 179.9621                       |
| 1970 | 70.0        | 204.9                          | 202.8                      | 203.0000                       |
| 1980 | 80.0        | 226.5                          | 226.9                      | 227.1164                       |

## Section 9.3 Heun's Method

1. (a)

|         | jk (h = 0.1)    | jk (h = 0.2)   |
|---------|-----------------|----------------|
| 0       | 0.90550 0.82193 |                |
| 0.1 0.2 |                 | 0.82400        |
| 0.3 0,4 | 0.75014 0.69093 | 0.69488        |

| 3. (2)   |     | ** (h = 0.1)      | 3k (h =0.2)   |
|----------|-----|-------------------|---------------|
|          |     | 1 0.99500 0.98107 | 1             |
|          |     |                   | 0.98000       |
|          | 0.3 | 0.95596           |               |
|          |     | 0.92308           | 0.92277       |

7. Richardson improvement for solving y' = (t - y) /2 over [0, 3] with y (0) = 1. The table entries are approximations to y (3).

## ANSWERS TO SELECTED EXERCISES

|      |      Ук | (4yk-y2x)/3   |
|------|---------|---------------|
| 1    | 1.73242 |               |
| 1/2  | 1.68212 | 1.665354      |
| 1/4  | 1.67227 | 1.668985      |
| 1/8  | 1.67008 | 1.669345      |
| 1/16 | 1.66956 | 1.669385      |
| 1/32 | 1.66943 | 1.669390      |
| 1/64 | 1.6694  | 1.669391      |

- 8.y'= f(r.y) = 1.5yl/3, fy(t.1) = 0.5y=2/3. fy (0, 0) does not exist. The I.V.P. is not well-posed on any rectangle that contains (0, O).

## Section 9.4 Taylor Series Method

1. (a)

|        |             | 1k (h = 0.1) &#124;             | yk (h = 0.2)   |
|--------|-------------|---------------------------------|----------------|
|        | 01          | 1 0.90516                       | -              |
|        | 0.2         | 0.82127                         | 0.82127        |
|        | 0.3 0.4     | 0.74918 0.68968                 | 0.68968        |
| 3. (а) |             | Ук (h = 0.1)                    | 1* (h = 0.2)   |
|        | 0.1 0.2 0.3 | 0.99501 0.98020 0.96000 0.92312 | 0.98020        |
|        | 0.4         |                                 | 0.92313        |

- . Richardson improverent for the Taylor solution y' = (t - y) /2 over [0, 3] wi (0) = 1. The table entries are approximations to y (3

|     |      Ук | (1634-124)/15   |
|-----|---------|-----------------|
|     | 1.67019 |                 |
| 1/2 | 1.66943 | 1.6693805       |
| 1/4 | 1.66939 | 1.6693903       |
| 1/8 | 1.66939 | 16693905        |

## Section 9.5 Runge Kutta Methods

|   0.90516 |         |
|-----------|---------|
|   0.82127 | 0.82127 |
|   0.74918 |         |
|   0.68968 | 0.68969 |

## 1. (a)

## 3. (а)

|     |   Ук (h = 0.1) | ** = (h = 0.2)   |
|-----|----------------|------------------|
|     |    99501       |                  |
| 0.2 |        0.9802  | 0.98020          |
| 0.3 |        0.956   |                  |
| 0.4 |        0.92312 | 0.92312          |

## Section 9.6 Predictor-Corrector Methods

1. Y4 = 0.82126825, y5 = 0.78369923

3. y4 = 0.74832050, y5 = 0.66139979

4. Y4 = 0.98247692, y5 = 0.97350099

7. y4 = 1.1542232, y5 = 1.2225213

## Section 9.7 Systems of Differential Equations

<!-- formula-not-decoded -->

## Section 9.8 Boundary Value Problems

2. No; 4(1) = - 1/12 &lt; 0 for all ‹ € [0.5, 4.5].

## Section 9.9 Finite-difference Method

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

## Section 10.1 Hyperbolic Equations

|     | x2       |                   |                   |          |
|-----|----------|-------------------|-------------------|----------|
| 0   |          | 0.587785 0.951057 | 0.951057          | 0.587785 |
| 0.1 | 0.475528 | 0.769421          | 0.769421          | 0.475528 |
| 0.2 | 0.181636 | 0.293893          | 0.293893 0.181636 |          |

|   5. |                   |       |         |       |
|------|-------------------|-------|---------|-------|
|  0   | 0.500             | 1.000 | 1.500   | 0.75  |
|  0.1 | 0.500 1.000 0.875 |       |         | 0.8   |
|  0.2 | 0.500             | 0.375 | / 0.300 | 0.125 |

## Section 10.2 Parabolic Equations

|    | x1 = 0.0 x2 = 0.2   | x3 = 0.4   | x4 = 0.6                               | *5 = 0.8            | x6=1.0   |
|----|---------------------|------------|----------------------------------------|---------------------|----------|
|  0 | 0.587785            | 0.951057   | 0.951057                               | / 0.587785          |          |
|  0 | 0.475528            | 0.769421   | 0.769421                               | 0.475528            |          |
|  0 |                     |            | 0.384710&#124; 0.622475&#124; 0.622475 | 0.384710 &#124; 0.0 |          |

## Section 10.3 Elliptic Equations

<!-- formula-not-decoded -->

6. Determine if u (x, y) = cos(2x) + sin(2y) is a solution, since it is also defined on the interior of R; that is, 4xx + Uyy = -4cos(2x) - 4 sin(2y) =-4(cos(2x) + sin(2y)) = -Au.

## Section 11.1 Homogeneous Systems: The Eigenvalue Problem

1. (a) |A - X/| = 22- 32-4=0 implies that 2, = -1 and 12 = 4. Substituting each eigenvalue into |A - XI| = 0 and solving gives V1 = [-1 1]' and Vz = 12/3 IT, respectively.

10. remulips bodi gies by 4c spondia 0 the very 224V mus A-(2V) or V = 2A-'V. Thus AV = ½V.

## Section 11.2 Power Method

- I. (A-aI)V = AY - a IV = AV -«Y = XV - aV = (2 - a) V. Thus (2 -«), V is an eigenpair of A - al.

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

- (c) The eigenvector from part (b) implies that in the long run the 50,000 members of the population will be divided 3 to 2 in their preference for brands X and Y, respectively; that is, (30,000 20,000].

## Section 11.3 Jacobi's Method

3. ia) The signpain of A = I Flares. 12 if, and -2, 1-1/3 1] Thusthe general solution is X(1) = cie"[2 1] + cze-" -1/3 1]. Set t = 0 to solve for cy and c2; that is, [1 2] = c|[2 1] + c2-1/3 1]'. Thus c1 = 0.7143 and c2 = 1.2857.

## Section 11.4 Eigenvalues of Symmetric Matrices

1. From (3) we have W = 1*-Yz and, from Figure 114, 7 = 4(* + X). Taking the dot product,

<!-- formula-not-decoded -->

since X and Y have the same norm.

<!-- formula-not-decoded -->

## Index

Accelerating Convergence

Newton-Raphson, 71, 82, 88 (#23),

Aitken's process, 90, 99 (#10 #14)

Steffensen's method, 90, 95 Adam-Bashforth-Moulton method, 474, pproximate significant digits, i

proximation of da

Lagrange polynomial, 207, 211, 213, 217,238

Newton polynomial, 220, 224, 227

## Augmented matrix 126, 129

Back substitution, 121, 123, 136

Backward difference, 334

Basis, 557

Binary numbers, 13, 17, 19

Binomial series, 197 (#14)

Bisection method, 53, 54, 59

Bolzano's method, 53

Boole's rule, 344, 372, 375, 380 (#3. #4),

Bracketing methods, 51, 53

Central difference, 313, 314, 329, 340 (#7.

Characteristic polynomial, 559

Chebyshev nodes, 232

Chebyshev polynomial

interpolation, 230, 233, 238, 240

Chopped number, 27

least squares, 255, 257, 271

Note: Numbers in parentheses refer to problem numbers in exercises.

| C"[a, bi, 3                                            | Adams a8/arth- Moulion method,                                 | inverse power method, 573, 575, 576                            | Finite difference method, 505, 510, 514                                     |
|--------------------------------------------------------|----------------------------------------------------------------|----------------------------------------------------------------|-----------------------------------------------------------------------------|
| Composite Simpson's rule, 350, 354, 359,               |                                                                | Jacobi's method, 581                                           | 517, 527, 539                                                               |
|                                                        |                                                                | power method, 568, 570, 573, 576                               | Fixed poin nation, 42, 19, 173                                              |
| Composite trapezaidal rule, 350, 354, 358,             |                                                                | QR method, 601, 606                                            | loating-point number, 21, 2                                                 |
|                                                        |                                                                | Eigenvectors                                                   |                                                                             |
| Continuous Crucia, 1                                   | Hon cho 13, 27, 40                                             | definition, 559                                                | conracy, 2.                                                                 |
|                                                        |                                                                | dominant, 568                                                  | Forward difference, 334, 341 (#13) Forward difference method, 527, 528, 533 |
| acceleration, 82, 87 (#21#23), 90,                     |                                                                | Elementary row operations, 126 Elementary transformations, 125 | Forward substitution, 125 (#2)                                              |
|                                                        |                                                                | Elliptic equations, 538                                        |                                                                             |
|                                                        |                                                                | Endpoint constraints for splines, 284                          |                                                                             |
|                                                        |                                                                | Epidemic model, 442 (#9)                                       | actions, binary, 1                                                          |
|                                                        | flamming's method, 484                                         | Equivalent linear systems, 125                                 | andamental theorem of calcutus.                                             |
| Newton-Raphson, 77, 82, 87 (#21,                       |                                                                | Error                                                          |                                                                             |
| #23)                                                   |                                                                |                                                                | G                                                                           |
| order of, 32, 75                                       |                                                                | absolute, 24                                                   | Gauss-Legendre integration, 389, 392, 394                                   |
| quadratic, 76, 77, 82, 87 (#21, #23)                   |                                                                | bound, 189, 194, 213                                           | Gauss-Seidel iteration, 159, 161, 164                                       |
| sequence, 3                                            |                                                                | computer, 21, 27, 135 data, 36, 203, 316                       | Gaussian elimination, 125, 128, 143, 150                                    |
| series, 8, 99 (#10-#14)                                |                                                                |                                                                | back substitution, 121, 123                                                 |
| speed, 75                                              |                                                                | differential equations, 437, 445, 452, 462, 475, 477, 519      | computational complexity, 147 LU factorization, 141, 143, 156               |
| Crank Nichoon method, 531,535                          | predictor, 474, 477                                            | differentiation, 313, 314, 316, 318                            |                                                                             |
| Cube-root algorithm, 86 (#11)                          | Runge-Kutta method, 458, 461, 466,                             | integration, 344, 358, 359, 377                                | Piete. 1271129                                                              |
| Cubic spline                                           | 468, 488, 502                                                  | interpolating polynomial, 189, 213.                            | idiagonal systems, 140 (#1), 1€                                             |
| clamped, 284, 285, 293                                 | Runge Kura-Fichilberg method, 466,                             |                                                                | #3), 284, 506, 59                                                           |
| natural, 284, 285                                      |                                                                | loss of significance, 28 propagation, 32                       | Generalized Rolle's theorem, 6, 198 (#20)                                   |
|                                                        | shooting method, 498, 503                                      | relative, 24, 66                                               | Jerschgorin's circle theorem, 560                                           |
| D D'Alembert's solution, 519                           | stability of solutions, 478, 481 Taylor methods, 451, 452, 455 |                                                                | Folden ratio search, 401, 412                                               |
| Deflation of eigenvalues, 578                          | Digit                                                          |                                                                |                                                                             |
| Derivative                                             |                                                                |                                                                |                                                                             |
| definition, 5, 311                                     | binary, 14, 17, 19 decimal, 14, 19,22                          | stable (unstable), 33                                          |                                                                             |
| formulas, 204, 313, 322, 329, 333, 505, 517, 527, 538  | Dirichiet method for Laplace's equation,                       | subtractive cancellation, 28 truncation, 26, 313, 314          |                                                                             |
| higher, 329, 333, 505                                  | Distance berween points, 103, 162                              | Euclidean norm, 103, 162, 163                                  |                                                                             |
| partial, 325 (#7), 517, 527, 538                       | Divided differences, 223                                       | uler formulas, 29                                              |                                                                             |
| polynomials, 204, 334, 336                             | Division                                                       | uler's method, 433, 437, 441                                   |                                                                             |
| Determinant, 113, 114, 123, 151                        | by zero, 74, 77                                                | global error, 437                                              |                                                                             |
| Difference                                             |                                                                |                                                                |                                                                             |
|                                                        | synthetic, 10,200                                              | nodified, 46                                                   |                                                                             |
| backward, 334 centrai, 313, 314, 329, 340 (#7, #8)     | Jot product, 103 Double precision, 22                          | systems, 488 Even function, 300                                |                                                                             |
| divided. 223                                           | Double root, 75, 77, 87 (#21)                                  | ‹ponential fit, 2                                              | igher derivatives, 329, 33 ilbert matrix, 139 (#15                          |
| finite-difference method, 505, 510, 514, 517, 527, 539 |                                                                | ktrapolated value, 1                                           |                                                                             |
|                                                        | E                                                              | Extrema, 400, 404                                              |                                                                             |
| forward, 334. 341 (#13)                                | Eigenvalues                                                    | Extreme Value Theorem, 4                                       |                                                                             |
| table, 224                                             | characteristic polynomial, 559                                 |                                                                |                                                                             |
|                                                        | definition, 559                                                |                                                                |                                                                             |
| Difference equation, 505, 517, 527, 531,               | dominant, 568                                                  |                                                                | I                                                                           |
| Differential equation                                  | Householder's method, 594                                      | Fate posit ero, 31, 45, 452, 462                               |                                                                             |
|                                                        |                                                                |                                                                | Ill conditioning                                                            |

| least-squares data fitting, 134                                  | Newton, 70, 82, 84, 88 (#23), 176,                                    | Linear systems, theory                  | weighted integral, 7                                         |
|------------------------------------------------------------------|-----------------------------------------------------------------------|-----------------------------------------|--------------------------------------------------------------|
| matrices, 133, 139 (#15)                                         |                                                                       | matrix form, 111, 114, 127, 141         | Midpoint rule, 366 (#12), 381 (#11)                          |
| Initial value problern, 428, 430, 487, 498                       | partial diferential equations, 546                                    |                                         | Milne-Simpson method, 477, 483                               |
| Integration                                                      | regula falsi, 56, 60                                                  | Lipschitz condition, 430                | Minimax approximation, Chebyshev, 231,                       |
| adaptive quadrature, 382, 387                                    | secant, 80, 84, 87 (#20)                                              | Location of roots, 68                   |                                                              |
|                                                                  | Steffensen, 92, 95                                                    | Logistic rule of population growth, 276 | Minimum                                                      |
| Boole's rule, 344, 372, 375, 380 (#3, #4), 389 (#3)              |                                                                       |                                         | golden ratio search, 401, 412 gradient method, 412, 420      |
| composite rules, 350, 354, 358, 363                              | Jacobi iteration for linear systems, 156,                             |                                         | Nelder-Mead, 405, 414                                        |
| cubic splines, 296 (#12) Gauss-Legendre integration, 389,        | 161, 163                                                              |                                         | Modified Euler method, 465                                   |
| 392, 394 midpoint rule, 366 (#12), 381 (#11)                     | Jacobi's method for eigenvalues, 581, 590                             | M                                       | Muller's method, 92, 97 Multiple root, 75, 82, 87 (#21, #23) |
|                                                                  | Jacobian matrix, 170, 176                                             | lachine numbers, 2                      | Multistep methods                                            |
| Newton-Cotes, 344                                                | L                                                                     | taclaurin series, 24                    | Adams-Bashforth-Moulton method, 474,482                      |
| Romberg integration, 373, 375, 377, 378, 381 (#11)               |                                                                       | Mantissa, 20,22                         |                                                              |
|                                                                  | Lagrange polynomials, 207, 211, 213, 236 Laplace's equation, 538, 549 |                                         | Hamming's method, 484                                        |
| Simpson's rule, 344, 353 (#9), 354, 359, 363, 370, 380 (#6), 387 |                                                                       | Markov process, 579 (#5)                | Milne-Simpson method, 477, 483                               |
| 368, 377                                                         | east-squares data fitting lata linearization, 26                      | augmented, 126, 129                     |                                                              |
| Trapezoidal rule, 344, 354, 358, 363,                            |                                                                       | Matrix addition, 107                    |                                                              |
|                                                                  | linear fit, 255, 258, 260 (#7), 277                                   |                                         |                                                              |
| Intermediate Value Theorem, 3                                    | (#17)                                                                 | determinant, 113, 114, 123, 151         | Natural cubic splines, 284, 285                              |
| Interpolation                                                    | nonlinear it, 257, 266, 271                                           | diagonalization, 563                    | Near-minimax approximation, 231, 233.                        |
| Chebyshev polynomials, 230, 233,                                 | plane, 277 (#17, #18)                                                 | eigenvalue, 559                         |                                                              |
|                                                                  | polynomial fit, 271, 274                                              | eigenvector, 559                        | Nelder-Mead, 405, 414                                        |
| cubic splines, 281, 285--287, 293                                | root-mean-square error, 253                                           | equality, 106                           | Nested Multiplication, 10, 221                               |
| error, polynomials, 8, 31, 189, 211,                             | trigonometric polynomials, 297, 303,                                  | Hilbert, 139 (#15)                      | Neumann boundary conditions, 541, 545                        |
|                                                                  | 306                                                                   | identity, 112                           |                                                              |
| extrapolation, 199                                               | Length of a curve, 364 (#2)                                           | ill-conditioned, 133, 139 (#15)         |                                                              |
| integration, 296 (#12), 344                                      | Length of a vector, 103, 162, 163                                     | inverse, 112, 114                       |                                                              |
| Lagrange polynomials, 207, 211, 213,                             | Limit                                                                 | lower triangular, 120, 125 (#2), 143    | multiple roots, 75, 82, 87 (#21, #23)                        |
| 217,238                                                          | function, 2                                                           | LU factorization, 141, 143, 150         |                                                              |
| least squares, 255, 271                                          | sequence. 3                                                           | multiplication, 110, 112, 143, 150      | order of convergence, 77 lewton-Cotes formulas, 34           |
| linear, 207, 219 (#12), 255, 277 (#17), 280                      | series. 8 Linear approximation, 219 (#12), 255, 258.                  | nonsingular, 112 nor, 566               | Tewton-Raphson formula 82, 84, 88                            |
| Newton polynomials, 220, 224, 227                                | 277 (#17), 280                                                        | orthogonal, 565, 594                    | (#23), 176, 179                                              |
| Padé approximations, 243, 246                                    | Linear combination, 103, 499                                          | permutation, 148, 150                   | Nodes, 203, 207, 211, 213, 234, 344, 389                     |
|                                                                  | Linear convergence, 76, 77, 90                                        | singular, 113                           | Norm                                                         |
| piecewise linear, 280 polynomial wiggle, 273                     | Linear independence, 557                                              | strictly diagonally dominant, 160,      | Euclidean, 103, 162, 163                                     |
| rational functions, 243                                          | Linear least-squares fit, 255, 258, 260 (#7),                         | 162, 163                                | matrix, 566                                                  |
| Runge phenomenon, 236                                            | 277 (#17)                                                             | symmetric, 109 (#6), 565, 581, 590,     | ormal equations, 2                                           |
|                                                                  | Linear system, 114, 121, 128. 143, 152,                               | 594                                     | merical differentiation, 313, 314, 3                         |
| Taylor polynomials, 8, 26, 31, 189, 313,329                      | 156, 163                                                              | transpose, 104, 108 (#5), 270           |                                                              |
| trigonometric polynomials, 297, 303,                             | Linear systems of equations                                           | triangular, 120, 125 (#2)               | central direnes, 313, 314, 329.                              |
| 306                                                              | back substitution, 121, 123, 136                                      | tridiagonal, 140 (#1), 166 (#3), 284,   | 340 (#7, #8                                                  |
| Iteration methods                                                | forward substitution, 125 (#2)                                        | 506. 599                                | error formula, 313, 314, 316, 318                            |
| bisection, 53, 54, 59                                            | Gaussian elimination, 125, 128, 143,                                  | Mean of data, 260 (#4, #5, #6)          |                                                              |
| fixed point, 42, 49, 173, 544                                    |                                                                       | Mean value theorems                     |                                                              |
| Gauss-Seidel, 159, 161, 164                                      | LU factorization, 141, 143, 150                                       | derivative, 5, 45                       |                                                              |
| Jacobi iteration, 156, 161, 163                                  | tridiagonal systems (#1), 166                                         | integrals, 6                            |                                                              |
|                                                                  | (#3). 284. 506. 599                                                   | intermediate, 3                         |                                                              |
| Muller, 92, 97                                                   |                                                                       |                                         |                                                              |

## INDEX

| adaptive quadrature, 382, 387                             | cubic, 281                               |                                       | Sequence, 3, 41                                  |
|-----------------------------------------------------------|------------------------------------------|---------------------------------------|--------------------------------------------------|
|                                                           |                                          |                                       | convergent,                                      |
| Boole's rule, 344, 372, 375, 380 (#3,                     | linear, 280                              |                                       | тог, 3                                           |
| #4), 389 (#3)                                             | Pivoting                                 |                                       | geometric, 16, 51                                |
| composite rules, 350, 354, 358, 363                       | element, 127                             |                                       | Sequential integration                           |
| cubic splines, 296 (#12)                                  | row, 127                                 |                                       | Boole, 372, 375                                  |
| Gauss-Legendre integration, 389,                          | strategies, 131.133                      |                                       |                                                  |
| 392, 394                                                  | lane rotations, 115, 58                  |                                       |                                                  |
| midpoint rule, 366 (#12), 381 (#11)                       | oisson's equation, 538, 54               |                                       |                                                  |
| Newton-Cotes, 344                                         | Polynomials                              | numerical differentiation, 320, 322   | binomial, 196 (#10)                              |
| Romberg integration, 373, 375, 377,                       | calculus, 204                            |                                       | convergence, 8, 99(710-#14, 189.                 |
| 378, 381 (#1I)                                            |                                          |                                       |                                                  |
| Simpson's rule, 344, 353 (#9), 354,                       | Chebyshev, 230, 233, 238, 240            |                                       | geometric, 16, 51                                |
| 359, 363, 370, 380 (#6), 387                              | lerivative, 204, 334, 336                |                                       | Maclaurin, 243                                   |
| Trapezoidal rule, 344, 354, 358, 363, 368.377             |                                          |                                       | Taylor, 8, 26, 31, 189, 313, 329                 |
|                                                           | Lagrange, 207, 211, 213, 236             |                                       | Shooting method, 498, 50: Significant digits, 25 |
|                                                           |                                          | multiple, 75, 82, 87 (#21, #23)       | Similarity transformation, 582                   |
| О (h"), 29, 32. 214, 313, 314, 329, 333,                  | Taylor, 8, 26, 31, 189, 313, 329         | of equation, 53, 75                   | Simple root, 75, 77, 87 (#22)                    |
| 373, 377, 437, 445, 452, 461, 475.477, 505, 517, 527, 538 | trigonometric, 297, 303, 306             | simple, 75, 77, 87 (#22)              | Simpson's rule, 344, 353 (#9), 354, 359,         |
|                                                           | wiggle, 273                              | synthetic division, 10, 200           | 363, 370, 387                                    |
| Odd function, 301 Optimization                            | Power method, 568, 570, 573, 576         |                                       | three-eighths rule, 344, 353 (#9), 380           |
| golden ratio search, 401, 412                             | Predator-prey model, 495 (#13)           |                                       |                                                  |
| gradient method. 412, 420                                 | Predictor-corrector method, 47-          | Muller, 92, 97                        | Single precision, 22                             |
| Nelder-Mead. 405, 414                                     | Projectile motion, 73, 442 (#8), 450 (#6 | multiple roots, 75, 82, 87 (#21, #23) |                                                  |
|                                                           |                                          | Newton, 82, 84, 88 (#23), 176, 179    |                                                  |
| Optimum step size                                         |                                          | quadratic function, 39 (#12)          |                                                  |
| differential equations, 466, 476, 479                     |                                          | regula falsi, 56, 60                  |                                                  |
| differentiation. 316, 317                                 |                                          | secant, 80. 84, 87 (#20)              |                                                  |
| integration, 358, 382                                     | QR method, 606                           |                                       | clamped, 284, 285, 293                           |
| interpolation, 213, 234                                   | Quadratic convergence, 76. 71, 82, 87    |                                       | end constraints, 284                             |
| Order                                                     | (#21, #23)                               | Cotation, 115, 58                     | regrating, 296 (#12                              |
| f approximation, 29, 32, 214, 31: 29, 333, 373, 37        | Quadratic formula, 39 (#12)              |                                       |                                                  |
|                                                           | Quadrature                               |                                       |                                                  |
| f convergence, 32, 7                                      | adaptive quadrature, 382, 387            |                                       |                                                  |
| rthogonal polynomials, Chebyshev, 23                      | Boole's rule, 344, 372, 375, 380 (#3.    |                                       |                                                  |
| P                                                         | #4), 389 (#3)                            |                                       |                                                  |
| Padé approximation, 243, 246                              | composite rules, 350, 354, 358, 36       |                                       |                                                  |
|                                                           | rubic splines, 296 (#12)                 |                                       |                                                  |
|                                                           | Gauss-Legendre integration, 389,         | Richardson era, tim, 471(47)          | internation 316. 466.475. 479                    |
|                                                           | nidpoint rule, 366 (#12), 381 (#11       | systems, 488                          |                                                  |
|                                                           | Newton-Cotes, 344                        |                                       |                                                  |
|                                                           | Robe, 35 (0). 373.375, 377.              | Scaled partial pivoting, 133          |                                                  |
| Pend function, 298                                        |                                          |                                       |                                                  |
|                                                           |                                          | Scan method, 8o. 89,83 420)           |                                                  |
| Piecewise                                                 |                                          |                                       | differential, 487                                |
| continuous, 298                                           |                                          | Seidel iteration, 174, 179            |                                                  |