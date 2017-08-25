I intend to work on the solver integration to scipy library along the following week.

Scipy Integration
-----------------
1. Create an interface to our solver that could be independently integrated to scipy (``minimize_constrained``).
    - [x] Implementation of a ``constraint`` class.
        - [x] Nonlinear constraints.
        - [x] Linear constraints.
        - [x] Bound constraints.
    - [x] Options for converting from different constraints types.
        - [x] Bound -> Linear
        - [x] Linear -> Nonlinear
        - [x] Nonlinear -> Canonical
        - [x] Concatenate constraints
    - [x] Stop criteria.
    - [x] Change internal structure of my solver so I can use ``OptimizatonResults`` class instead of ``info`` dictionary.
        - [x] Change it superficially.
        - [x] Use object notation rather than dictionary notation;
            - [x] ``equality_constrained_sqp``
            - [x] ``tr_interior_point``
        - [x] Add number of function calls, gradient calls;
            - [x] ``equality_constrained_sqp``
            - [x] ``tr_interior_point``
        - [x] Add status
            - [x] ``equality_constrained_sqp``
            - [x] ``tr_interior_point``
        - [x] Add number of CG iterations
            - [x] ``equality_constrained_sqp``
            - [x] ``tr_interior_point``
        - [x] Add number of iterations
            - [x] ``equality_constrained_sqp``
            - [x] ``tr_interior_point``
        - [x] Add optimality measures
            - [x] ``equality_constrained_sqp``
            - [x] ``tr_interior_point``
        - [x] Add return all
            - [x] ``equality_constrained_sqp``
            - [x] ``tr_interior_point``
    - [x] Include sparse/dense Jacobian option.  
    - [x] Include ``honorbounds`` option.
        - [x] Include option
        - [x] Modify x0 accordino to box constraints when needed
        - [ ] Check input to see if ``x0`` complies with it
    - [x] Include Verbose option
    - [x] Deal with the case a singular factor appears.
    - [x] Write test functions for the new format.
        - [x] Adapt matlab-like problems to the new format.
        - [x] Adapt cutest Jupyter notebooks to the new format.
    - [ ] Write unittests.
    - [x] Documentation
        - [x] Write a comprehensive docstring.
        - [ ] Link internal references.
        - [ ] Compile and test
        - [ ] Add doctests.
    - [x] Write blog post with results.
2. Create an interface to our solver that can be integrated to minimize without thinking
too much about the other solvers. That is, it will probably have a lot of options that
are available only to our solver (even for features that could be reused for the
other solvers)
3. Start to unify the options. That is, make the implemented features available 
for other solvers and try to replace legacy structures by the ones we have implemented.