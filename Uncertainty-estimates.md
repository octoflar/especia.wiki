# Uncertainty estimates

The uncertainties of model parameters are derived from the rescaled diagonal elements of the covariance matrix that is calculated within the CMA evolution strategy.

The rescaling is derived from the curvature of the cost function (at its minimum) along the line of least variance: the smallest eigenvalue of the rescaled covariance matrix is equal to the radius of the osculating circle (or the radius of curvature) of the cost function (at its minimum) along the direction of least variance.

Let `x` denote the minimum of the cost function, `zx` be the value of the cost function at its minimum, `p` and `q` denote the vectors obtained from making steps of appropriate size `±c` from `x` along the direction of least variance, and `zp` and `zq` be the values of the cost function at `p` and `q`, respectively. Let `d` be the square root of the smallest eigenvalue of the covariance matrix. Then the rescaling factor `s` is computed by: 

    s = (c / d) / sqrt(abs((zp + zq) - (zx + zx)))

Even though the rescaling is computed accurately, the covariance matrix calculated within the CMA evolution strategy is an *approximation* of the inverse Hessian of the cost function (at its minimum). In consequence, Especias's uncertainty and covariance estimates are approximations, too.
