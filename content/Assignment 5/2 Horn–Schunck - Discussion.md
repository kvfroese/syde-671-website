
# Modifications

The Horn–Schunck method was constructed without any major modifications or thresholds beyond the given $\lambda$, however an alternate method of averaging was implemented using the uniform filter after the manual mode. This allowed for simpler code and slight performance increase, without impacting the results, at least for the images given.

# Algorithm Quality

This method appeared to produce inferior results compared to the Lucas–Kanade method. This was most evident in the corridor image set. Interestingly, the sphere and synthetic images had to have the flow scaled to be visible, and with the sphere it was noticeable how the optical flow was only visible in patches, focused on the lighter spots. However, some of this might be an artifact of the plotting code, which does not plot any values under a minimum magnitude of 0.05.

---

# Experimentation with $\lambda$

In order to producec better results with this method, the value of $\lambda$ had to be increased significantly. The starting value was 150, but ended up at 1000.

## Better Results

Figure: λ = 500

![[corridor l500.png|300]]

Figure: λ = 500

![[corridor l1000.png|300]]

---

## Extreme $\lambda$ Values

Similar to the window size, the value could be made too big. A value of 5000 was much to big. It can also be decreased beyond the 150, and unsurprisingly the result is worse.

Figure: λ = 5000

![[hs l5000.png|300]]

Figure λ = 10

![[hs l10.png|300]]