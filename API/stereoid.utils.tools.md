[API](API) / `stereoid.utils.tools`

Source: [`stereoid/utils/tools.py`](https://github.com/open-dramas/stereoid/blob/master/stereoid/utils/tools.py)

| Name | Summary | Workflows |
| --- | --- | --- |
| [`progress`](stereoid.utils.tools.progress) | Return an iterable over a range, with a progress bar if requested. | Forward model · Inversion |
| [`print_info_spec`](stereoid.utils.tools.print_info_spec) | Log which spectral components are used for a spectrum type. | Forward model |
| [`sort_dataset`](stereoid.utils.tools.sort_dataset) | Put the satellite and polarization dimensions in canonical order. | Inversion |
| [`fwhm_to_sigma`](stereoid.utils.tools.fwhm_to_sigma) | Standard deviation of a Gaussian with full width at half maximum `fwhm`. | Forward model · Inversion |
| [`nan_gaussian_filter`](stereoid.utils.tools.nan_gaussian_filter) | Apply Gaussian smoothing without treating missing values as zeros. | Forward model · Inversion |
| [`nan_gradient_filter`](stereoid.utils.tools.nan_gradient_filter) | Estimate the gradient of noisy data that may contain NaNs. | Inversion |
| [`nan_tv_gradient`](stereoid.utils.tools.nan_tv_gradient) | Estimate the gradient of noisy data after total-variation denoising. | Inversion |
