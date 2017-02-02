# Uncertainty estimates

The uncertainty estimates of model parameters are obtained from the diagonal elements of the rescaled covariance matrix calculated within the CMA evolution strategy. The correct rescaling is derived from the curvature of the cost function (at its minimum) along the direction of least variance.