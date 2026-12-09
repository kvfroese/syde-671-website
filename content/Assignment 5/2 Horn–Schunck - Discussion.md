
# Modifications

The Horn–Schunck method was constructed without any major modifications or thresholds beyond the given $\lambda$, however an alternate method of averaging was implemented using the uniform filter after the manual mode. This allowed for simpler code and slight performance increase, without impacting the results, at least for the images given.

# Algorithm Quality

This method appeared to produce inferior results compared to the Lucas–Kanade method. This was most evident in the corridor image set. Interestingly, the sphere and synthetic images had to have the flow scaled to be visible, and with the sphere it was noticeable how the optical flow was only visible in patches, focused on the lighter spots. However, some of this might be an artifact of the plotting code, which does not plot any values under a minimum magnitude of 0.05.

The quality of some frames were particularly poor, such as the last one.

Figure: Selected Bad Frame of Horn–Schunck Method

![[hs last.png|300]]

---

# Experimentation with Parameters

In order to produce better results with this method, the value of $\lambda$ had to be increased significantly. The starting value was 150, but ended up at 1000.

## Number of Iterations

I stuck to 100 iterations, because it had great performance, and increasing the number of iterations did not seem to really improve anything.

Figure: 1000 Iterations

![[hs it1000.png|300]]

## $\lambda$

### Better Results

Figure: λ = 500

![[corridor l500.png|300]]

Figure: λ = 500

![[corridor l1000.png|300]]

---

### Additional Blurring

The results could be further improved with additional blurring, with a $\sigma_\text{blur}=5.0$.

Figure: Additional Blurring, σ = 5.0

![[hs blur.png|300]]

The final frame, that was so bad before, is now quite improved.

Figure: Selected Bad Frame, with Additional Blurring, of Horn–Schunck Method

![[hs blur bad.png|300]]

---

### Extreme $\lambda$ Values

Similar to the window size, the value could be made too big. A value of 5000 was much to big. It can also be decreased beyond the 150, and unsurprisingly the result is worse.

Figure: λ = 5000

![[hs l5000.png|300]]

Figure λ = 10

![[hs l10.png|300]]