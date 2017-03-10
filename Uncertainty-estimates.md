# Uncertainty estimates

The uncertainties of model parameters are derived from the rescaled diagonal elements of the covariance matrix that is calculated within the CMA evolution strategy.

The rescaling is derived from the curvature of the cost function (at its minimum) along the line of least variance: the smallest eigenvalue of the rescaled covariance matrix is equal to the radius of the osculating circle of the cost function (at its minimum) along the direction of least variance.

Even though the rescaling is computed accurately, the covariance matrix calculated within the CMA evolution strategy is an approximation of the inverse Hessian of the cost function (at its minimum). In consequence, Especias's uncertainty and covariance estimates are approximations, too.

[![Covariance matrix adaption in evolution strategies](https://ndownloader.figshare.com/files/7779409/preview/7779409/preview.gif)](https://doi.org/10.6084/m9.figshare.994249)

The animation [Covariance matrix adaption in evolution strategies](https://doi.org/10.6084/m9.figshare.994249) illustrates how the CMA evolution strategy approaches the inverse Hessian of an objective function.