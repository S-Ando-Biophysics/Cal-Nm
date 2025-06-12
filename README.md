# Calculator of the Number of Molecules in the Asymmetric Unit
This website provides a calculator the number of molecules in the asymmetric unit of the crystal based on Matthews coefficient.

You can access this website via the following URL. https://s-ando-biophysics.github.io/Cal-Nm/

## Molecular weight
Here, if $n_G$, $n_A$, $n_C$, $n_U$, $n_T$ denote the numbers of G, A, C, U, T, respectively, then:

- **MW of RNA**: $\mathrm{MW}_{\mathrm{RNA}}
  =363.22\ n_G + 347.22\ n_A + 323.20\ n_C + 324.18\ n_U - 18(N-1) - 78.97$, where $N = n_G + n_A + n_C + n_U$

- **MW of DNA**: $\displaystyle \mathrm{MW}_{\mathrm{DNA}}
  =347.22\ n_G + 331.22\ n_A + 307.20\ n_C + 322.21\ n_T - 18(N-1) - 78.97$, where $N = n_G + n_A + n_C + n_U$

## Matthews coefficient
Here, if \(V_M\) denotes the Matthews coefficient, \(V_{AU}\) the volume of the asymmetric unit (Å³), \(N\) the number of molecules in the asymmetric unit, and \(M\) the molecular weight per molecule (Da = g/mol), then:

\[
V_M = \frac{V_{AU}}{N\,M}
\]


## Reference
Matthews B. W. (1968). Solvent content of protein crystals. _Journal of molecular biology_, _33_(2), 491–497. https://doi.org/10.1016/0022-2836(68)90205-2
