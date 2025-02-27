In this entry, we briefly describe the theory behind the bosonic algorithms implemented in this code.

## Naive algorithm

In the case of bosons, the partition function must be evaluated in a properly symmetrized basis. As a result, the partition function contains contributions from $N!$ permutations, where $N$ is the number of quantum particles. A naive bosonic PIMD algorithm takes into account all the $N!$ permutations. Labeling the spring energy due to a specific permutation $\sigma$ as

$$
E^{\sigma}=\frac{1}{2}m\omega_{P}^{2}\sum_{\ell=1}^{N}\sum_{j=1}^{P}\left(\mathbf{r}_ {\ell}^{j}-\mathbf{r}_ {\ell}^{j+1}\right)^{2},\\;\text{where} \\; \mathbf{r}_ {\ell}^{P+1}=\mathbf{r}_ {\sigma\left(\ell\right)}^{1},
$$

one can define an effective bosonic ring polymer potential as

$$
V_B =-\frac{1}{\beta}\ln\left[\frac{1}{N!}\sum_{\sigma}e^{-\beta E^{\sigma}}\right].
$$

The spring force on a given bead $\mathbf{r}_{\ell}^{j}$ is then given by

$$
\mathbf{f}_ {\ell}^{j}=-\nabla_{\mathbf{r}_ {\ell}^{j}}V_{B}=-\frac{\sum_{\sigma}e^{-\beta E^{\sigma}}\nabla_{\mathbf{r}_ {\ell}^{j}}E^{\sigma}}{\sum_{\sigma}e^{-\beta E^{\sigma}}}.
$$

It is not actually necessary to evaluate all the terms in $E^{\sigma}$ when calculating the weights. Indeed, let us define $\Delta E^{\sigma}$ as 

$$
\Delta E^{\sigma}=E^{\sigma}-\frac{1}{2}m\omega_ {P}^{2}\sum_ {\ell=1}^{N}\sum_ {j=1}^{P-1}\left(\mathbf{r}_ {\ell}^{j}-\mathbf{r}_ {\ell}^{j+1}\right)^{2}=\frac{1}{2}m\omega_ {P}^{2}\sum_{\ell=1}^{N}\left(\mathbf{r}_ {\ell}^{P}-\mathbf{r}_ {\sigma\left(\ell\right)}^{1}\right)^{2}.
$$

Since $E^{\sigma} - \Delta E^{\sigma}$ is the same for all permutations, we can write

$$
V_{B}=\left(E^{\sigma}-\Delta E^{\sigma}\right)-\frac{1}{\beta}\ln\left[\frac{1}{N!}\sum_{\sigma}e^{-\beta\Delta E^{\sigma}}\right],
$$

and also

$$
\mathbf{f}_ {\ell}^{j}=-\frac{\sum_{\sigma}e^{-\beta\Delta E^{\sigma}}\nabla_{\mathbf{r}_ {\ell}^{j}}E^{\sigma}}{\sum_{\sigma}e^{-\beta\Delta E^{\sigma}}}.
$$

For interior beads, that is, for $j=2,\dots,P-1$, the forces coincide with the ordinary spring forces in systems of distinguishable particles, i.e.,

$$
-\nabla_{\mathbf{r}_ {\ell}^{j}}E^{\sigma}=-m\omega_ {P}^{2}\left(2\mathbf{r}_ {\ell}^{j}-\mathbf{r}_ {\ell}^{j+1}-\mathbf{r}_ {\ell}^{j-1}\right).
$$

Bosonic exchange affects only the forces acting on the exterior beads ($j=1,P$). Note however that the aforementioned optimizations do not change the scaling of this algorithm which remains $\mathcal{O}(N!)$.

For the primitive kinetic energy estimator, we use the following convenient expression:

$$
\left\langle K\right\rangle =\frac{dNP}{2\beta}-E_{\mathrm{sp,interior}}-\left\langle \frac{\sum_{\sigma}\Delta E^{\sigma}e^{-\beta\Delta E^{\sigma}}}{\sum_{\sigma}e^{-\beta\Delta E^{\sigma}}}\right\rangle,
$$

where

$$
E_{\mathrm{sp,interior}}=\frac{1}{2}m\omega_{P}^{2}\sum_{\ell=1}^{N}\sum_{j=1}^{P-1}\left(\mathbf{r}_ {\ell}^{j}-\mathbf{r}_ {\ell}^{j+1}\right)^{2},
$$

is the spring energy of the interior beads. 

This naive algorithm is implemented in the files `old_bosonic_exchange.h` and `old_bosonic_exchange.cpp`. It can be enabled by setting the preprocessor directive `OLD_BOSONIC_ALGORITHM` to `1`.

## Quadratic algorithm,

It is possible to avoid explicit enumeration of all the $N!$ permutations. [Feldman *et al.*](https://doi.org/10.1063/5.0173749) have shown, that the naive effective bosonic potential can be replaced with a different potential, $V^{[1, N]}$, that does not alter the partition function. The crucial point is that $V^{[1, N]}$ is given by the recurrence relation

$$
e^{-\beta V^{\left[1,N\right]}}=\frac{1}{N}\sum_{k=1}^{N}e^{-\beta\left(V^{\left[1,N-k\right]}+E^{\left[N-k+1,N\right]}\right)},
$$

where $V^{[1,0]}=0$ and where the *cycle energies*, $E^{[u,v]}$, have their own recurrence. As shown in the paper, this allows an efficient implementation of bosonic PIMD that scales quadratically with the number of particles. This algorithm is implemented in the files `bosonic_exchange.h` and `bosonic_exchange.cpp`, and it is used as a default algorithm unless specified otherwise during the compilation process.