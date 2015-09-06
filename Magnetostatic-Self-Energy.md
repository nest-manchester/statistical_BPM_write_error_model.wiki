<head>
...
    <script type="text/javascript"
            src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML">
    </script>
...
</head>

# Magnetostatic Self Energy#

The integral equations used to calculate demagnetising factors were
determined using Fourier transform approach proposed by Beleggia et al.
[2]. The thorough derivation of the magnetometric demagnetising factors
is given by Kalezhi et al. [1]. For a truncated elliptic cone the
demagnetisation factors are given by:

\\( 1/x^{2} \\)
 
\\(N_{xx}= \frac{ab}{2\pi V} \int\limits_{x=0}^{\pi}\cos x dx  \int\limits_{\phi_k = 0}^{2\pi} \frac{\cos^2\phi_k} {\sqrt{\cos^2\phi_k + \beta^{-2}\sin^2\phi_k}} d\phi_k \times\int\limits^{t}_{z=0} int\limits_{z'=0}^{t} \frac{(1-\frac{z}{z_0})(1-\frac{z'}{z_0} )}{\sqrt{F(z,z',\phi_k,x)}}dzdz'//)

where 

$$ F(z,z',\phi_k,x) = (z' - z)^2(\cos^2\phi_k + \beta^{-2}\sin^2\phi_k) + a^2((1 - z/z_0)^2+(1 - z'/z_0)^2)
                       - 2a^2(1 - z/z_0)(1 - z'/z_0)\cos x $$

$$N_{yy}= \frac{ab}{2\pi V \beta^2} \int\limits_{x=0}^{\pi}\cos x dx  \int\limits_{\phi_k = 0}^{2\pi} \frac{\sin^2\phi_k} {\sqrt{\cos^2\phi_k + \beta^{-2}\sin^2\phi_k}} d\phi_k \times\int\limits^{t}_{z=0} \int\limits_{z'=0}^{t} \frac{(1-\frac{z}{z_0})(1-\frac{z'}{z_0} )}{\sqrt{F(z,z',\phi_k,x)}}dzdz'$$

$$N_{zz} = 1 - N_{xx} - N_{yy}$$

Where the surface of the truncated elliptic cone is described by

$$ \frac{x^2}{a^2} + \frac{y^2}{b^2} = (1 - z/z_0)^2 $$

Where $$z_o = \frac{t}{1 - a_t/a}$, $$0 <= z <= t, t<= z_0$,
$$-a<=x<=a$, $$-b<=y<=b$ and $$\beta = b/a$. $$t$ is the height of the truncated cone, $$a_t$ is the
semi-major axis at the top of the cone, $$a$ is the semi-major axis at the
bottom, $$b$ is the semi-minor axis, and $$x$, $$y$, $$z$ are the axes.
