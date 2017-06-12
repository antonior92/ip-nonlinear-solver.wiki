Along the next week I will implement a solver to the following trust-region QP problem (which is a substep of the main solver):

```
min 1/2 x.T H x + g.T x
subject to:   A x - b = 0
               ||x|| <= delta
                lb <= x <= ub
```

Note that the above problem may not have a solution, since the solutions of ``A x - b = 0`` may not satisfy
the constraints ``||x|| <= delta`` and ``lb <= x <= ub``. And this need to be taken into account.

The approach that the algorithm will take when this happens is to solve the following problem instead:

```
min 1/2 x.T H x + g.T x
subject to:   A x - b = r
               ||x|| <= delta
                lb <= x <= ub
```

for which ``r`` is chosen such that the problem is feasible. This approach (due to Byrd and Omojokun) solve the problem in two steps: 1. First it choose a suitable ``r`` (*normal step*). 2. And then it solve the above problem for the given ``r`` (*tangential problem*).

A *variation* of the dogleg procedure will be used to find the *normal step* and the previously implemented projected CG will be used after a few modifications (in order to take into account the constraints 
``lb <= x <= ub``) in order to solve *tangential problem*.

The implementation will be based in \[1\] and \[2\].

- **Theoretical revision**
- [x] Read sections 19.1-19.6 from Nocedal and Wrigth book \[1\].
- [x] Read paper \[2\];
- [ ] Write blog post about the method.
- **Implementation**
- [x] **Normal step:** Implement dogleg variation described on \[2\] (this variation is significantly different from the dogleg implemented in Scipy).
- [ ] **Tangential problem:** Modify the conjugate gradient in order to take into account the constraints ``lb <= x <= ub``.
- [ ] Implement Trust-region QP solver using (normal step) + (tangential step).
- [ ] Compute least squares lagrange multipliers as described in \[2\].
- **Testing**
- [ ] Test normal step.
- [ ] Test tangential step.
- [ ] Test QP solver.

\[1\]&nbsp;&nbsp;&nbsp;[Nocedal, Jorge, and Stephen J. Wright. "Numerical optimization" Second Edition (2006).][1]

\[2\]&nbsp;&nbsp;&nbsp; [Byrd, Richard H., Mary E. Hribar, and Jorge Nocedal. "An interior point algorithm for large-scale nonlinear programming." SIAM Journal on Optimization 9.4 (1999): 877-900.][2]

[1]: http://www.bioinfo.org.cn/~wangchao/maa/Numerical_Optimization.pdf
[2]: http://ai2-s2-pdfs.s3.amazonaws.com/0c1c/4bbdd7467c5ba1818b2e7a360e768b067d2c.pdf

Daily Reports
=============
Day 1 (12/06/2017)
-----------------

### Intended Activities
Today I will be working with the normal step problem. The normal step can be reformulated as the problem:
```
min || A x + b ||^2
subject to: ||x|| < Delta
              lb <= x <= ub
```

For which ``A`` is a ``m x n`` matrix for which ``n > m``. I will implement the dogleg method variation described in \[2\] in order to solve this problem. 

**Question for Nikolay**: I believe you may have implemented similar subproblem solvers for you nonlinear least-squares solver. Do you think yours implementation can be used here? (Remember that ``A`` doesn't have a full column rank) Maybe we can compare the performance of the proposed dogleg with yours implementation latter.

**Reply**: I have to admit I'm still behind on the theory (I even decided to clear up some fundamentals). Am I correct that your main source is \[2\], what other references from there do you use? 

As for your question: as far as I understand you are solving a linear least squares problem approximately, i.e. its accurate solution will require several iterations of the proposed dogleg steps (and it's not particular clear whether it will converge at all). What I did was 2 things 1) dogleg iterations in the non-linear solver, but a trust-region was chosen rectangular as well to make the geometry simple 2) accurate solver for linear problems, using different algorithms (one of them is not really suitable for large scale). So I don't see that the two approaches are directly comparable.

What concerns me: implementing dogleg in an intersection of rectangular and spherical regions looks a bit questionable. Have you figured our a robust algorithm to achieve minimization along the dogleg path in this case?

### Progress Report
I just finished implementing the modified dogleg. Tomorrow I will start by cleaning up my code and performing further tests. After that I will move on to the tangential problem.