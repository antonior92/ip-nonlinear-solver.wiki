During my first week I intend to work on an iterative solver for equality constrained quadratic programming (EQP) problems, of the form:
```
min 1/2 x.T H x + g.T x
subject to A x = b
```

I intend to implement a solver known as projected conjugate gradient (CG). This method is very similar to
the conjugate gradient method with a few modifications to take into account the equality constraints.
The implementation will be based on Section 16.3 from Nocedal and Wrigth book \[1\]. The following
activities are going to be done during this first week (from 30 of May to 03 of June)

- **Theoretical revision**
- [x] Read sections 16.1-16.4 from Nocedal and Wrigth book \[1\].
- [ ] Read paper about EQP problems \[2\];
- [ ] Write blog post about the method;
- **Implementation**
- [x] Implement EQP based on direct factorization of KKT equation (for comparison purpose);
- [x] Implement *normal equation approach* to find projection matrix (described on \[1\] p.462);
- [ ] Implement *augmented system approach* to find projection matrix (described on \[1\] p.463);
- [x] Implement algorithm 16.2 from \[1\];
- [ ] Add capability to deal with trust-region constraints (Using Steihaug approach described on p.171-172 from \[1\]);
- **Testing**
- [ ] Test solver on EQP problems from CUTE in the same problems used in \[2\].




\[1\]&nbsp;&nbsp;&nbsp;[Nocedal, Jorge, and Stephen J. Wright. "Numerical optimization" Second Edition (2006).][1]
\[2\]&nbsp;&nbsp;&nbsp; [Gould, Nicholas IM, Mary E. Hribar, and Jorge Nocedal. "On the solution of equality constrained quadratic programming problems arising in optimization." SIAM Journal on Scientific Computing 23.4 (2001): 1376-1395.][2]

[1]: http://www.bioinfo.org.cn/~wangchao/maa/Numerical_Optimization.pdf
[2]: https://pdfs.semanticscholar.org/d959/8c935921efb5c4459fd6c55cf501cd578b45.pdf

------------------

Questions from Nikolay
---------------------

At the moment it is not very clear to me which methods are going to be used in the final solver.

1. For problems with dense G. Do you plan to use Null Space with QR factorization to find matrices Y and Z? What about direct solution of KKT system using a general linear solver `scipy.linalg.solve`? I figured it doesn't make much sense to use a sparse solver when G is dense, am I right? I guess Null Space method is preferable because it accounts for the special structure of the problem, whereas the general solver will ignore this block of zeros in the matrix, it should have lower computational complexity.
2. For problems with sparse G. Here I'm confused from both theoretical and practical points of view. As far as I figured savings of using projected CG (compared to solving the KKT system) depend on the methods used:
    1. When using normal equation approach: because you need to factor only A A^T as opposed to the full system.
    2. When using augmented system approach: because the resulting matrix is simpler compared to KKT matrix, as 
       the matrix G is replaced by some preconditioner matrix (identity in the simplest case). Do you know how 
       to measure savings in this case? It doesn't look obvious to me as it will depend on how the sparse 
       factorization procedure works inside. Am I correct here?
3. Now to the practical issues of sparse problems: your implementation currently depends on `cholesky_AAt`, but what are possible replacements from scipy? I'm aware only for LSMR/LSQR which is an iterative procedure by itself, so stacking two iterative procedures at this stage is a bit too much in my opinion (and again it requires its own accuracy settings and it's not particularly fast). 
4. What if we use "augmented system approach" with SuperLU implementation instead? Again I don't fully understand how to measure time savings in this case (or maybe I'm missing something). In any case it can be measured by run time directly.
5. Another alternative is to simply use direct KKT factorization using LU as it is already implemented. Can it be a good simple and reliable approach (perhaps not the most efficient)?