# Calculator of the Number of Molecules in the Asymmetric Unit
This website provides a calculator of the number of nucleic acid molecules in the asymmetric unit of the crystal based on Matthews coefficient.

You can access this website via the following URL. https://s-ando-biophysics.github.io/Cal-Nm/

## Matthews coefficient
Here, if $V_M$ is the Matthews coefficient, $V_{AU}$ is the volume of the asymmetric unit (Å<sup>3</sup>), $N_m$ is the number of molecules, and $MW$ is the molecular weight per molecule (Da), then:

$$
V_M := \frac{V_{AU}}{N_m \times MW}
$$

For protein crystals, Matthews coefficient $V_M$ typically falls in the range of **1.68–3.53 Å<sup>3</sup>/Da**. The same criterion is usually applied to nucleic acid crystals.

## Volume of the asymmetric unit
The volume of the asymmetric unit $V_{AU}$ is given by:

$$
V_{AU} := \frac{V}{Z} = \frac{a\ b\ c\ \sqrt{1 - \cos^2\\alpha - \cos^2\\beta - \cos^2\\gamma + 2 \cos\\alpha\ \cos\\beta\ \cos\\gamma}}{Z}
$$

where    
- $V$ is the volume of the crystal.
- $a$, $b$, $c$, $\alpha$, $\beta$, $\gamma$ are the lattice constants.    
- $Z$ is the number of asymmetric units. This is determined by the space group.

## Molecular weight of nucleic acids
Here, if $n_G$, $n_A$, $n_C$, $n_U$, $n_T$ denote the numbers of G, A, C, U, T, respectively, then:

- **MW of RNA**: $MW_{RNA} =363.22\ n_G + 347.22\ n_A + 323.20\ n_C + 324.18\ n_U - 18(N-1) - 78.97$, where $N = n_G + n_A + n_C + n_U$

- **MW of DNA**: $MW_{DNA} =347.22\ n_G + 331.22\ n_A + 307.20\ n_C + 322.21\ n_T - 18(N-1) - 78.97$, where $N = n_G + n_A + n_C + n_U$

## References
- Matthews B. W. (1968). Solvent content of protein crystals. _Journal of molecular biology_, _33_(2), 491–497. https://doi.org/10.1016/0022-2836(68)90205-2
- International Union of Crystallography. (2016). _International tables for crystallography: Volume A: Space-group symmetry_ (2nd online ed.; ISBN 978-0-470-97423-0). https://doi.org/10.1107/97809553602060000114 
