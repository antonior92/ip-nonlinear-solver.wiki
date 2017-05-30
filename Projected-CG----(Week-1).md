During my first week I intend to work on an iterative solver for equality constrained quadratic programming (EQP) problems, of the form:
```
min 1/2 x.T H x + g.T x
subject to A x = b
```

I intend to implement a solver known as projected conjugate gradient (CG). This method is very similar to
the conjugate gradient method with a few modifications to take into account the equality constraints.
The implementation will be based on Section 16.3 from Nocedal and Wrigth book \[1\]. The following
activities are going to be done during this first week (from 30 of May to 03 of June)

- [ ] Theoretical revision;
- [ ] Blog post about the method;
- [x] Implement EQP based on direct factorization of KKT equation (for comparison purpose);
- [ ] Implement null-space and other needed projection by the method
- [ ] Implement algorithm 16.2 from \[1\];
- [ ] Test solver on EQP problems from CUTE
- [ ] Add capability to deal with trust-region constraints (Using Steihaug approach described on p.171-172 from \[1\])



\[1\]&nbsp;&nbsp;&nbsp;[Nocedal, Jorge, and Stephen J. Wright. "Numerical optimization" Second Edition (2006).][1]

[1]: http://www.bioinfo.org.cn/~wangchao/maa/Numerical_Optimization.pdf