# A finite alphabet with uncountably many ergodic equilibrium states

Use $d=120$, $q=242$, equal activities one, spins $u=(\cos\theta,\sin\theta)$ at the $q$ equally spaced angles $2\pi j/q$, and interaction
$$
 w(u,v)=1+t\,u\cdot v,\qquad t=\tfrac13.
$$
This is isotropic, symmetric and strictly positive. We prove that it has uncountably many fully translation-invariant, translation-ergodic Gibbs states of maximal pressure.

First use an auxiliary model on the continuous unit circle with uniform probability measure. Work on the torus $\mathbb T=(\mathbb Z/L\mathbb Z)^d$ with $L\ge4$ even. Write $\langle\cdot\rangle$ for expectation under the normalized product of the edge weights and $\bar u$ for the spatial mean. We establish
$$
 \liminf_{L\to\infty}\langle|\bar u|^2\rangle>0. \tag{1}
$$
The proof below supplies the long-range order estimate directly for this polynomial interaction. It follows the [reflection-positivity approach to infrared bounds](https://arxiv.org/pdf/math-ph/0610025#page=41), with a different current and a comparison across a reflected bond.

## 1. Rotating the Gram vectors

Write $\Phi(u)=(1,\sqrt t\,u_1,\sqrt t\,u_2)$ so $w(u,v)=\Phi(u)\cdot\Phi(v)$. For $a=1$ or $2$, rotate the two coordinates indexed by $0,a$ at each site $x$ by an angle $h_x$ before forming the inner products. Let $Z(h)$ be the resulting integral of the product of those inner products. Then
$$
 Z(h)\le Z(0).
$$

Indeed maximize over the compact angle space and among maximizers minimize the number of edges with unequal angles modulo $2\pi$. Bisect the torus by two parallel bond-midpoint planes into mirror halves. Expand the inner products on crossing edges as sums over coordinate indices. This writes $Z(h)$ as a scalar product of two real vectors of half-torus integrals, indexed by assignments of indices to the crossing edges. Reflection identifies corresponding endpoints and each crossing edge is taken to itself. Squared norms are the two integrals obtained by reflecting one half of the angles onto the other. Cauchy–Schwarz and positivity of $Z(0)$ imply both reflected assignments are maximizers. Their total number of unequal edges is twice the old number minus twice the number of unequal crossing edges. If any unequal edge existed we could bisect through it, contradicting minimality. Constant angles give $Z(0)$.

For an arbitrary orientation per edge (each edge counted once) let $\nabla h_{xy}=h_x-h_y$ and put
$$
 J_{xy}=\frac{u_x-u_y}{w(u_x,u_y)}.
$$
Differentiate $Z(sh)$ twice at $s=0$. The logarithmic first derivative on an edge is $\pm\sqrt t\,\nabla h_{xy} J_{xy,a}$ with a common sign. The second derivative of the **weight**, divided by the original weight, equals
$$
 -(\nabla h_{xy})^2\,\frac{1+t u_{x,a}u_{y,a}}{w(u_x,u_y)}.
$$
The second derivative of the log weight subtracts the square of the first logarithmic derivative. Consequently, since $Z''(0)\le0$ along this line,
$$
 t\left\langle\left(\sum_{xy}\nabla h_{xy}J_{xy,a}\right)^2\right\rangle
 \le \sum_{xy}(\nabla h_{xy})^2
 \left\langle\frac{1+t u_{x,a}u_{y,a}}{w(u_x,u_y)}
              +t J_{xy,a}^2\right\rangle .
$$
The last integrand is at most $(1+t)/(1-t)+4t/(1-t)^2=5$. Dividing by $t$ and summing the two components yields
$$
 \left\langle\left|\sum_{xy}\nabla h_{xy}J_{xy}\right|^2\right\rangle
 \le 30\sum_{xy}(\nabla h_{xy})^2. \tag{2}
$$

## 2. A mixed-correlation comparison

Fix a bond $xy$ and the lattice reflection $\sigma$ interchanging $x,y$ across the midpoint plane as above. For $z$ in the half containing $x$,
$$
 \left\langle u_z\cdot(u_x-u_y)\right\rangle
 \le (1+t)\left\langle u_z\cdot J_{xy}\right\rangle . \tag{3}
$$

To see this, subtract the left side from the right and combine the denominator with the weight on the selected bond. Its weight is replaced by $1+t-w(u_x,u_y)\ge0$. Reflection antisymmetry allows us to replace $u_z$ by $(u_z-u_{\sigma z})/2$. For each $i$ in the half containing $x$, represent the angles of $i,\sigma i$ by $\alpha_i+\beta_i,\alpha_i-\beta_i$ with independent uniform angles $\alpha_i,\beta_i$. This preserves the product uniform measure by the surjective torus homomorphism. The inserted dot product becomes
$$
 2\cos(\alpha_z-\alpha_x)\sin\beta_z\sin\beta_x.
$$
All crossing weights, including the replacement, are nonnegative functions of the individual $\cos(2\beta_i)$. A noncrossing edge and its mirror have joint weight, writing $a=\alpha_i-\alpha_j$, $b=\beta_i-\beta_j$,
$$
 1+2t\cos a\cos b+\tfrac{t^2}{2}\big(\cos(2a)+\cos(2b)\big).
$$
Before expanding, rewrite $1+\tfrac{t^2}{2}\cos(2b)$ as $1-\tfrac{t^2}{2}+t^2\cos^2 b$. This leaves a sum of products with positive scalar coefficients. Every $\alpha$-integral is nonnegative since all cosine differences have nonnegative Fourier coefficients in the joint variables. For the $\beta$-integrals expand each $\cos b$ as $\cos\beta_i\cos\beta_j+\sin\beta_i\sin\beta_j$. At each site this leaves nonnegative functions of $\cos(2\beta_i)$ times powers of $\sin\beta_i$ and $\cos\beta_i$. If either power is odd the integral vanishes by reflection of that angle. Otherwise the integrand is nonnegative. This proves (3), including $z=x$.

## 3. Long-range order

Let $g$ be the zero-mean Green function on the torus, with positive graph Laplacian
$$
 \sum_{y\sim x}(g_x-g_y)=1_{\{x=0\}}-|\mathbb T|^{-1}.
$$
For each edge orient $xy$ so that zero lies in the $x$ half of its midpoint reflection. Then $g_x-g_y\ge0$. Indeed $g-g\circ\sigma$ is antisymmetric and has nonnegative Laplacian in this half. At a negative minimum it would be constant on all neighbors, impossible by connectedness and the crossing edges.

Using summation by parts, (3), Cauchy–Schwarz and (2),
$$
 \begin{aligned}
 1-\langle|\bar u|^2\rangle
 &=\langle u_0\cdot(u_0-\bar u)\rangle\\
 &=\sum_{xy}(\nabla g_{xy})\langle u_0\cdot(u_x-u_y)\rangle\\
 &\le(1+t)\left\langle u_0\cdot\sum_{xy}\nabla g_{xy}J_{xy}\right\rangle
 \le (1+t)\sqrt{30g_0}.
 \end{aligned}
$$
Here we used translation invariance and $\sum(\nabla g_{xy})^2=g_0$.

By Fourier diagonalization, $g_0$ is the normalized sum over torus frequencies excluding zero of $[2\sum_{i=1}^d(1-\cos k_i)]^{-1}$. It converges to the corresponding integral $I_d$ with normalized measure on $[-\pi,\pi]^d$. The singularity is bounded by $C|k|^{-2}$, so frequencies within radius $\delta$ contribute $O_d(\delta^{d-2})$ by counting in dyadic annuli, uniformly in $L$. Group the coordinates into 40 triples. Convexity of the reciprocal gives $I_{120}\le I_3/40$. In three dimensions use $2(1-\cos k)\ge4k^2/\pi^2$ and integrate on the enclosing ball to get
$$
 I_3\le\frac{\pi^2}{4(2\pi)^3}\cdot 4\pi^2\sqrt3
 =\frac{\pi\sqrt3}{8}.
$$
Therefore $(1+t)^2 30 I_{120}\le\pi\sqrt3/6<1$, proving (1).

## 4. Exact quadrature and ergodic components

On every torus, the product of the edge weights is a trigonometric polynomial of degree at most $2d$ in each angle separately. Inserting a product of complex spins $\zeta_x=e^{i\theta_x}$ or their conjugates, with at most one factor per site, raises the bound to $2d+1=241$. Integration in each variable is identical to the average over the 242 angles by the geometric series identity. The normalized correlations therefore agree in the continuous and discrete models. For instance the torus mean-square magnetization is identical since repeated sites there contribute the constant one. Also every such product with unequal numbers of spins and conjugates has mean zero by global rotation invariance of the continuous model.

Take a subsequential local limit $\mu$ of the discrete torus laws, a translation-invariant Gibbs state by locality. Write $M_n$ for the complex spin mean in a side-$n$ box. On any larger torus, Jensen applied to the translates of this box gives $\mathbb E |M_n|^2\ge\mathbb E |\bar u|^2$. Thus the limit law $\mu$ has $\mathbb E_\mu |M_n|^2$ bounded away from zero uniformly in $n$. By the mean ergodic theorem these averages converge in $L^2(\mu)$ to the conditional mean $M$ given the translation-invariant sigma field. In particular $\mathbb E_\mu |M|^2>0$.

For fixed integers $a,b\ge0$ with $a\ne b$, expand $\mathbb E_\mu[M_n^a\overline{M_n}^{\,b}]$. Terms at distinct sites vanish by the quadrature identity passed to the local limit. The fraction with repeated sites is $O_{a,b}(n^{-d})$. Boundedness and convergence now yield $\mathbb E_\mu[M^a\overline M^{\,b}]=0$. These moment identities imply invariance of the distribution of $M$ under every rotation, by polynomial approximation on the closed unit disk. This distribution gives positive mass outside zero and has no atoms there.

In the translation-ergodic decomposition of $\mu$, almost every component is Gibbs. Indeed invariant events are exterior-measurable modulo null sets for each finite region, by approximating them in probability by cylinder events and translating the approximants off the region. Conditional expectation against the invariant field therefore preserves the finite-volume Gibbs identities. A countable set of identities for cylinder tests suffices. For strictly positive finite weights every such translation-invariant Gibbs state has maximal pressure. The conditional pressure in a box given the exterior is the log partition function with that boundary. Both its log partition function and the energy differ from the free-boundary expressions by at most a constant times the surface, and unconditional entropy only increases. The reverse bound follows from the finite-volume variational inequality.

Finally $M$ is the magnetization of the ergodic component. Since its law has a nonzero nonatomic part, there must be uncountably many distinct components of the required kind.
