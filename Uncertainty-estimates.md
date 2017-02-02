# Uncertainty estimates

The uncertainties of model parameters are estimated from the rescaled diagonal elements of the covariance matrix that is calculated within the CMA evolution strategy. The rescaling is derived from the curvature of the cost function (at its minimum) along the line of least variance.
