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