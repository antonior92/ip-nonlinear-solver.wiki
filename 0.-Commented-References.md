\[1\]&nbsp;&nbsp;&nbsp; [Byrd, Richard H., Mary E. Hribar, and Jorge Nocedal. "An interior point algorithm for large-scale nonlinear programming." SIAM Journal on Optimization 9.4 (1999): 877-900.][1]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Main paper describing the method.*

\[2\]&nbsp;&nbsp;&nbsp;[Nocedal, Jorge, and Stephen J. Wright. "Numerical optimization" Second Edition (2006).][2]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Excellent book on optimization that contains most of the theory needed to understand what is being implemented.*

\[3\]&nbsp;&nbsp;&nbsp; [Byrd, Richard H., Jean Charles Gilbert, and Jorge Nocedal. "A trust region method based on interior point techniques for nonlinear programming." Mathematical Programming 89.1 (2000): 149-185.][3]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Preliminary paper describing the method and its framework. Contains a global analysis of the algorithm.*

\[4\] &nbsp;&nbsp;&nbsp; [Byrd, Richard H., Guanghui Liu, and Jorge Nocedal. "On the local behavior of an interior point method for nonlinear programming." Numerical analysis 1997 (1997): 37-56.][4]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Describe the local behaviour of the algorithm and gives sufficient conditions to obtain superlinear convergence.*



\[5\]&nbsp;&nbsp;&nbsp; [Gould, Nicholas IM, Mary E. Hribar, and Jorge Nocedal. "On the solution of equality constrained quadratic programming problems arising in optimization." SIAM Journal on Scientific Computing 23.4 (2001): 1376-1395.][5]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Paper describing techniques to cope with roundoff errors that results from solving equality-constrained programming (EQP) problems using the projected CG method. The projected CG method is an important substep of the method being implemented and this corrections are important to the behaviour of the interior-point method as a hole. I have written a blog post about this ([link](https://antonior92.github.io/posts/2017/05/projected-CG/)).*


\[6\]&nbsp;&nbsp;&nbsp; [Byrd, Richard, Jorge Nocedal, and Richard Waltz. "Knitro: An Integrated Package for Nonlinear Optimization." Large-scale nonlinear optimization (2006): 35-59.][6]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Paper describing the Knitro package that, among other methods, implements the method we intend to implement in Python, internally referred as KNITRO/CG solver.*

\[7\]&nbsp;&nbsp;&nbsp; [Nocedal, Jorge, Figen Öztoprak, and Richard A. Waltz. "An interior point method for nonlinear programming with infeasibility detection capabilities." Optimization Methods and Software 29.4 (2014): 837-854.][7]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Paper describing improvements in order to cope with infeasibility.*

\[8\]&nbsp;&nbsp;&nbsp; [Waltz, R. A., J. L. Morales, J. Nocedal, and D. Orban. "An interior algorithm for nonlinear optimization that combines line search and trust region steps." Mathematical Programming, Vol 107, No. 3, 2006, pp. 391–408.][8]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*This paper describe another interior point implementation from Nocedal. This implementation is the one used in KNITRO/DIRECT and also in Matlab interior point method
([link](https://www.mathworks.com/help/optim/ug/constrained-nonlinear-optimization-algorithms.html#brnpd5f)). 
This implementation employs line search method, except when the KKT matrix is singular, and in this case it switches to a trust-region step (similar to the one described on previous papers).*


\[9\]&nbsp;&nbsp;&nbsp;  [Plantenga, Todd. "A trust region method for nonlinear programming based on primal interior-point techniques." SIAM journal on Scientific Computing 20.1 (1998): 282-305.][9]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*This paper describe a trust-region interior point that have lots of similarities with \[1\]. I believe this paper had a huge influence in \[1\].*

\[10\]&nbsp;&nbsp;&nbsp;   [Istvan Maros and Csaba Meszaros  "A repository of convex quadratic programming problems", Optimization Methods and Software (OMS) Volumes 11&12 (December, 1999), 671-681][10]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Some convex QP problems I used for test.*

\[11\]&nbsp;&nbsp;&nbsp;   [Dolan, Elizabeth D., Jorge J. Moré, and Todd S. Munson. "Benchmarking optimization software with COPS 3.0." Argonne National Laboratory Research Report (2004).][11]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Set of nonlinearly constrained optimization problems.*

\[12\]&nbsp;&nbsp;&nbsp; [Marucha Lalee, Jorge Nocedal, and Todd Plantenga. "On the implementation of an algorithm for large-scale equality constrained optimization." SIAM Journal on Optimization 8.3 (1998): 682-706.][12]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Preliminary paper describing Byrd-Omojokun SQP method.*

\[13\]&nbsp;&nbsp;&nbsp;  [Gould, Nicholas IM, Dominique Orban, and Philippe L. Toint. "CUTEst: a constrained and unconstrained testing environment with safe threads for mathematical optimization." Computational Optimization and Applications 60.3 (2015): 545-557.][13]

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*Large optimization problem collection.*

[1]: http://ai2-s2-pdfs.s3.amazonaws.com/0c1c/4bbdd7467c5ba1818b2e7a360e768b067d2c.pdf
[2]: http://www.bioinfo.org.cn/~wangchao/maa/Numerical_Optimization.pdf
[3]: https://hal.inria.fr/inria-00073794/document
[4]: https://pdfs.semanticscholar.org/94b2/29d7fff5c9b2ea6fa7bd217ebb4839e3f0ff.pdf
[5]: https://pdfs.semanticscholar.org/d959/8c935921efb5c4459fd6c55cf501cd578b45.pdf
[6]: http://www.optimization-online.org/DB_FILE/2005/07/1172.pdf
[7]: http://users.iems.northwestern.edu/~nocedal/PDFfiles/noztwaltz.pdf
[8]: https://pdfs.semanticscholar.org/5a80/871bd050485b65ae3ebb437998c6ef17000d.pdf
[9]: https://sci-hub.io/10.1137/S1064827595284403
[10]: http://www.doc.ic.ac.uk/rr2000/DTR97-6.pdf
[11]: ftp://140.221.6.23/pub/tech_reports/reports/TM-273.pdf
[12]: https://pdfs.semanticscholar.org/f60c/96056858acc5a582587d19b065fd72175daa.pdf
[13]: ftp://www.hsl.rl.ac.uk/pub/nimg/pubs/GoulOrbaToin15_coap.pdf