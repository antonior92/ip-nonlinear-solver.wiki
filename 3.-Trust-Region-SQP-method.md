Along this week I intend to implement the Byrd-Omojokun Trust-Region SQP method (Algorithm 18.4 from \[1\]).

This SQP method (which is another substep of the more general interior point method)
solve the equality-constrained nonlinear programming problem:

```
min f(x)

subject to: c(x) = 0
```

for which ``f(x)`` and ``c(x)`` are nonlinear functions.

In order to do so, at each substep it solve the trust-region equality-constrained QP problem:

```
min 1/2 x.T H x + g.T x
subject to:   A x - b = 0
               ||x|| <= delta
                lb <= x <= ub
```

for which:
- ``H`` is the Hessian of the Lagrangian;
- ``g`` is the objective function gradient;
- ``A`` is the Jacobian matrix of the constraints;
- ``b`` is the constraint,
all evaluated at the given point.

The implementation will be based in \[1\], pp.547-549,  and in \[2\]:

- **Theoretical revision**
- [x] Read sections 18.1-18.5 from Nocedal and Wrigth book \[1\].
- [x] Read paper \[2\];
- [x] Write blog post about the method.
- **Implementation**
- [x] Implement variation of Byrd-Omojokun Trust-Region SQP (description in \[1\] p.549).
    - [x] Implement function for computing least-squares Lagrange multipliers (description in \[2\] p. 883);
    - [x] Solve QP subproblem using previously implemented functions;
    - [x] Implement scheme for choosing penalty parameter of merit function (description in \[2\] p. 891);
    - [x] Compute reduction ratio (description in  \[2\] p. 892);
    - [x] Implement trust-region logic (description in  \[2\] p. 892);
    - [x] Second order corrections schemes (description in \[2\] p. 892);
- **Debug**
- [x] Find why optimality is not so low as the reported result from KNITRO;
- **Testing**
- [x] Unittest;
    - [x] ``ELEC``;
    - [x] Example 15.4 from Nocedal/Wright book.
- [x] Test on problems from CUTEst.
    - [x] ``ELEC``.
    - [x] ``CHANNEL``.
    - [x] ``ORTHREGA``.
    - [x] ``ORTHREGC``.
    - [x] ``ORTHREGD``.
    - [x] ``HAGER2``.
    - [x] ``HAGER3``.
    - [x] ``DTOC1ND``.
    - [x] ``DTOC2``.
    - [x] ``DTOC3``.
    - [x] ``DTOC4``.
    - [x] ``DTOC5``.
    - [x] ``DTOC6``.
    - [x] ``EIGENA2``.
    - [x] ``EIGENC2``.
    - [x] ``ARTIF``.
    - [x] ``BRATU3D``.


References
----------

\[1\]&nbsp;&nbsp;&nbsp;[Nocedal, Jorge, and Stephen J. Wright. "Numerical optimization" Second Edition (2006).][1]

\[2\]&nbsp;&nbsp;&nbsp; [Byrd, Richard H., Mary E. Hribar, and Jorge Nocedal. "An interior point algorithm for large-scale nonlinear programming." SIAM Journal on Optimization 9.4 (1999): 877-900.][2]


[1]: http://www.bioinfo.org.cn/~wangchao/maa/Numerical_Optimization.pdf
[2]: http://ai2-s2-pdfs.s3.amazonaws.com/0c1c/4bbdd7467c5ba1818b2e7a360e768b067d2c.pdf