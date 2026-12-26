# Translation symmetry via the law of a layer

Here is a partial answer to the **first** question. Suppose that the interaction matrix $W=(w_{ij})$ is symmetric, entrywise strictly positive and invertible over the reals. Activities are arbitrary positive numbers. Then in every dimension every periodic law of maximal pressure is invariant under every parity-preserving translation. In fact it is also invariant under reflections in the planes $x_i=k$ and $x_i+x_j=k$ for integers $k$ and $i\ne j$.

We prove this using entropy per transverse site, first for reflection of a slab of arbitrary width. This part also works for hard constraints. In the reconstruction step we need the two additional matrix hypotheses. The example in [angles.md](angles.md) has rank three, so the two results address different aspects of the problem.

## 1. Layer entropy

A periodic law is invariant under every translation in $m\mathbb Z^d$ for some $m\ge1$. Use either height $r(x)=x_i$ or $r(x)=x_i+x_j$. Each layer $r(x)=n$ is a translate of the height-zero lattice by $ne_i$. Choose a basis of the latter lattice, using $e_j-e_i$ in place of $e_j$ in the second case. These coordinates and $e_i$ give a unimodular basis. Neighboring sites have heights differing by at most one. Reflection $\rho_k$ in height $k$ fixes every site at that height. In the second case it maps $x$ to $x+(k-r(x))(e_i+e_j)$. It commutes with transverse translations and acts on each layer by a fixed offset in transverse coordinates together with changing its height.

Write $X_n$ for the whole field at height $n$. Let $h[a,b]$ denote the entropy of $(X_a,\ldots,X_b)$ **per transverse site**, with no division by the number of layers. Write $h[a]=h[a,a]$. These rates exist by tiling for finite alphabets periodic in the transverse coordinates. In dimension one take ordinary entropy. The full entropy density $h$ is
$$
 h=\lim_{n\to\infty}\frac{h[a,a+n-1]}{n}.
$$
Indeed, in the chosen coordinates the block entropy divided by volume on rectangular boxes with all sides divisible by $m$ tends to its infimum as all sides grow, by tiling and subadditivity. The same infimum results by first taking the transverse limit and then the height limit. The entropy density is unchanged by the change of lattice basis since large boxes in either basis can be tiled up to vanishing volume fraction by fixed period-aligned boxes in the other. End and starting offsets have vanishing relative cost.

For three jointly periodic transverse fields $A,B,C$ on finite alphabets we have
$$
 h(A,B,C)\le h(A,B)+h(B,C)-h(B)
$$
by entropy submodularity on finite boxes. Equality holds if $A,C$ are conditionally independent given the **entire** field $B$. To check this, for growing transverse boxes $Q$,
$$
 \lim_Q |Q|^{-1}H(A_Q\mid B)=h(A,B)-h(B).
$$
The upper bound follows by conditioning only on $B_Q$. For the reverse bound tile $Q$ by fixed period-aligned tiles $D$ and bound $H(A_Q\mid B_Q)$ by summing $H(A_D\mid B_{D^{+R}})$ over interior tiles with margin $R$ inside $Q$, allowing the full entropy on the remaining boundary strip. First take the box limit then send the margin to infinity. This bounds the right side by $|D|^{-1}H(A_D\mid B)$ for all such tiles, proving the identity. Apply it also to $(A,C)$ and use conditional independence.

## 2. A reflected extension of any slab

Take a periodic law $\mu$ of maximal pressure, allowing nonnegative interactions for this section. Its adjacent pairs are legal almost surely, since with at least one positive entry the free pressure is finite. We use the finite-volume variational inequality, which bounds the pressure of any periodic law by the free pressure $p_*$. Here an energy contribution means the mean **log weight**, so pressure is entropy plus this contribution.

Fix a width $L\ge1$ and write $b=a+L$. Use the actual joint law of layers $[a,b]$ as a building block. Place a reflected copy on $[b,b+L]$ by $\rho_b$, matching the common layer $X_b$ and sampling the remaining layers conditionally independently of the past given $X_b$. Continue by successive reflections at the endpoints, and extend likewise to the left. Formally on a finite run of slabs glue consecutive laws by their relatively independent product over the shared layer. Endpoint marginals match since reflection fixes that layer pointwise. Iterated disintegration gives consistency on subruns and thus a law on all layers. This law is invariant under transverse periods of $\mu$ and under the translation that is the composition of two successive reflections. Those periods generate a finite-index subgroup. It is also invariant under reflection at any joining plane by the construction. Its two halves at a join are independent given the common layer.

The pressure of the resulting periodic law equals
$$
 p[a,b]=\frac{h[a,b]-\tfrac12 h[a]-\tfrac12 h[b]+E[a,b]}{L}, \tag{4}
$$
where $E[a,b]$ counts all mean log weights in the slab per transverse site, counting activities and same-layer edges on its two end layers with factor $1/2$. This follows for entropy by §1, subtracting the entropy of each shared layer once in a long chain. For energy it follows by direct addition, since no edge skips a layer and the interactions are isotropic. The transverse offsets from reflection do not affect entropy or energy per transverse site.

For the original law, partition a long run of layers into consecutive slabs of width $L$ sharing endpoints. Submodularity bounds its entropy above by the sum of the slab entropies minus the joining-layer entropies. Energy adds with just the endpoint convention of (4), up to bounded end terms. Divide by the total height and pass to the limit. The pressure of $\mu$ is at most the average of $p[a+nL,b+nL]$ over one period in $n$. Each of these is at most $p_*$ by the reflected construction, whereas $\mu$ has pressure $p_*$. Hence **every** such reflected extension is maximal, for every starting layer and width.

A periodic maximal law obeys the Gibbs specification. For completeness, if the conditional law in some finite window given its whole exterior fails the specification, then given a sufficiently large finite margin (including all neighbors) there is still a strict expected deficit in conditional entropy plus expected local log weight, compared with resampling by the specification. This follows by conditional entropy convergence and strictness of the finite Gibbs variational inequality away from the maximizer. Simultaneously resample copies of the window at sufficiently spaced multiples of the periods, so the margins avoid all other windows. Conditional on the unchanged sites use independent Gibbs fillings. In large boxes apply the entropy chain rule first to unchanged sites. Originally the remaining entropy per complete interior window is bounded above by its conditional entropy given the margin. After resampling it equals the conditional Gibbs entropy, because the required neighbors are present and the fillings are conditionally independent. The expected change in log weight is the sum of the local changes as the windows are nonadjacent. Boundary terms are of surface order, using only legal weights. This strictly increases the pressure of a periodic law, an impossibility.

## 3. Coordinate layers determine the next layer

Now take $r=x_i$ and assume $W$ strictly positive and invertible. Let $Y=X_0$, $X=X_1$ under $\mu$. Use the width-one reflected extension of their joint law. By §2 this is Gibbs. In this extension the two adjacent layers to $Y$ are independent copies of $X$ conditional on $Y$.

Take a finite set $D$ in the transverse lattice, identify corresponding sites on adjacent layers, and write $p_y$ for the conditional probability of $Y_D=y$ given $Y_{D^c}$. Let $H(y)$ be its internal activity product times all horizontal weights touching $D$ in that layer, using the given exterior there. Put
$$
 M(y,x)=\prod_{v\in D}w_{y_v x_v}.
$$
All conditional probabilities for finite assignments used as denominators below are strictly positive almost surely, by the finite-energy bound from positive weights. For any two fillings $y,z$, the single-window Gibbs ratio, averaged given $Y$ with $Y_D=y$, gives
$$
 \frac{p_z H(y)}{p_y H(z)}
 =
 \left(\sum_x\Pr(X_D=x\mid Y)\frac{M(z,x)}{M(y,x)}\right)^2. \tag{5}
$$
Indeed before averaging, changing $y$ to $z$ multiplies the weight by the horizontal ratio and one such interaction ratio on each side. Under the conditional distribution given the full layer, the two ratios are independent and identically distributed.

Take the positive square root. Varying $z$ yields an invertible linear system since $M=W^{\otimes |D|}$, followed by nonzero column scalings. Thus the marginal law of $Y$ determines the entire joint law of $Y,X$ by taking all finite $D$. This statement uses maximality of the reflected extension, whose pair marginal was the original one.

The full future from this pair is unique among Gibbs laws. Suppose the joint law through layers $0,\ldots,n$ is known for $n\ge1$. At layer $n$ use the same notation $Y=X_n$, $X=X_{n+1}$, now conditioning also on the past $P=(X_0,\ldots,X_{n-1})$ in the definition of $p$. The same Gibbs ratio gives
$$
 \frac{p_z H(y)M(y,X_{n-1,D})}{p_y H(z)M(z,X_{n-1,D})}
 =
 \sum_x\Pr(X_D=x\mid P,Y)\frac{M(z,x)}{M(y,x)} . \tag{6}
$$
Here $X_{n-1,D}$ denotes the restriction of the preceding layer to $D$. No independence is needed since that layer is known. Invert again to obtain the next joint law. Induction determines the whole nonnegative half-space. Two periodic laws agreeing there agree everywhere by a common positive period in the height direction.

It follows that $\mu$ equals its width-one coordinate extension. It is invariant under reflection through all integral coordinate layers and in particular under every $2e_i$ translation.

## 4. Diagonal layers supply the other periods

For $i\ne j$ use §2 on any slab $0\le x_i+x_j\le L$. Its reflected extension is maximal and periodic. By §3 it is invariant under $2e_i$, just like $\mu$. Given any fixed finite test set $U$, translate it by a sufficiently large multiple of $2e_i$ into the nonnegative half-space and take $L$ large enough to contain that translate. The two laws agree there. In particular, applying this to $U$ together with $\rho_0 U$, and translating their joint set back by the period, shows that $\mu$ has the reflection symmetry $\rho_0$ of the extension. Shifting the starting layer gives reflection through every integral diagonal layer. Composing reflections in consecutive ones gives period $e_i+e_j$. These periods together with the $2e_i$ generate every vector with even coordinate sum.

The proof of §3 does not presume reflection positivity of the original interaction matrix or uniqueness of the Gibbs state. It does use both entrywise positivity in the ratios and full matrix rank to recover arbitrary conditional cylinder probabilities.
