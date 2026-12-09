
# Modifications & Thresholds

The main parameter used was the *window size*, however there were additional parameters and options. The other parameters were:

1. The $\sigma_\text{blur}$ of the standard deviation
2. The eigenvalue value threshold
3. The $\sigma_\text{win}$ of the Gaussian kernel, when used with the Gaussian gradient product option

and the options were:

1. Whether to use smoothing using Gaussian blurring
2. Whether to use the the average gradient, instead of just $\nabla I_1$
3. What method to find the gradient products, with possible options being a Gaussian (weighted) filter, uniform filter, and standard summation

Smoothing was left on as it produced less noisy results and the value of $\sigma_\text{blur}$ was left at 1.0. The eigenvalue threshold was left at the suggested 0.01 as it did not seem to need any changes. Averaging of the gradient was left on as it produced more accurate data, using test data where the true $u$ and $v$ were known. The uniform filter method for calculating gradient products was used as it was stable and efficient.

---

# Algorithm Quality

The Lucas–Kanade algorithm seemed to work well for the first and second images of all the data provided, including the corridor. However, the whole image sequence was tested and not all frames fared as well. The last transition produced some aberrant results.

Figure: Selected Bad Frames of Lucas–Kanade Method

![[lk 9-10.png|300]]

# Experimentation with Window Sizes

Choosing a very large window size decreased the magnitude of the optical flow. Choosing a window size of 51, for example, produced no movement except on the left and right sides where it was strongest.

Figure: Window Size 51×51

![[lk window 51.png|300]]

Unsurprisingly, choosing a very small window size of 5 produced the opposite effect and exaggerated the magnitude.

Figure: Window Size 5×5

![[lk window 5.png|300]]

One of the tradeoffs of this algorithm, at least as it has been implemented, is that window size is fixed. This can be a problem when different areas of the image have different scales of movement. This is one reason why pyramid-based methods are popular, because they handle multi-scale movement.