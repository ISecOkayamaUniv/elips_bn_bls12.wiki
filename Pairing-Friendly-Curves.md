This documet is based on paprameter proposed in http://eprint.iacr.org/2017/334
For finding the parameter please refer to toxonomy [paper](http://theory.stanford.edu/~dfreeman/papers/taxonomy.pdf). 

<a href="https://www.codecogs.com/eqnedit.php?latex=u=2^{114}&plus;2^{101}-2^{14}-1" target="_blank"><img src="https://latex.codecogs.com/gif.latex?u=2^{114}&plus;2^{101}-2^{14}-1" title="u=2^{114}+2^{101}-2^{14}-1" /></a>

# 128-bit Security Level
|                        | BN-curve                           | BLS12                                                  | KSS16                                                                      |
| ---------------------- | ---------------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------- |
| Mother parameter       | $u=2^{114}+2^{101}-2^{14}-1$     | $u=-2^{77}+2^{50}+2^{33}$ $u=-2^{77}-2^{59}+2^{9}$|$u=-2^{34}+2^{27}-2^{23}+2^{20}-2^{11}+1$ $u = 2^{35}-2^{32}-2^{18}+2^{8}+1$ |
| Curve                  | $y^2=x^3-4$                      | $y^2=x^3+4$                                          | $y^2=x^3+x$                                                              |
| Irreducible polynomial | $X^2+1$ for $\mathbb{F}_{p^2}$ | $X^6-(1+i)$ for $\mathbb{F}_{p^{12}}$              | $X^{16}-2$ for $\mathbb{F}_{p^{16}}$                                 |



| KSS18            |                                          |
| ---------------- | ---------------------------------------- |
| Mother parameter | $$u=2^{44}+2^{22}-2^{9}+2$$              |
| Irreducuble poly | $$X^{18}-3$$ for $$\mathbb{F}_{p^{18}}$$ |

# 192-bit Security Level
## KSS18
| Mother parameter | $$u=-2^{85}-2^{31}-2^{26}+2^6$$          |
| ---------------- | ---------------------------------------- |
| Irreducuble poly | $$X^{18}-2$$ for $$\mathbb{F}_{p^{18}}$$ |
| Curve            | $$y^2=x^3+2$$                            |

## BLS24
| Mother parameter | $$u=-2^{56}-2^{43}-2^{9}+2^6$$                              |
| ---------------- | ----------------------------------------------------------- |
| Irreducuble poly | $$X^{12}-(1+i)$$ for $$\mathbb{F}_{p^{24}}$$ and Fp2 =Fp[i] |
| Curve            | $$y^2=x^3-2$$                                               |


Optimal Ate pairing Equations:

| BN    | $$f_{6u+2,Q}(P )\cdot l_{[6u+2]Q,[p]Q} (P ) \cdot l_{[6u+2+p]Q,[-p^2 ]Q} (P)$$ | $$(p^{12}-1)/r$$         |
| ----- | ------------------------------------------------------------------------------ | ------------------------ |
| BLS12 | $$f_{u,Q}(P )$$                                                                | $$(p^{12}-1)/r$$         |
| KSS16 | $$((f_{u,Q}\cdot l_{[u]Q,[p]Q})^{p^3}\cdot l_{Q,Q})$$                          | $${\frac{p^{16}-1}{r}}$$ |
| KSS18 | $$f_{u,Q}(P)\cdot f_{3,Q}(P)^p \cdot l_{[u]Q,[3p]Q}(P)$$                       | $${\frac{p^{18}-1}{r}}$$ |