# Models

Spectrum model definition files for Especia are expected to be in a custom text format using the US-ASCII character set.

## Extragalactic lines

**Voigt profiles** are described by seven parameters:

1. laboratory wavelength (Å)
2. oscillator strength
3. cosmological redshift
4. radial velocity (km s-1)
5. line broadening velocity (km s-1)
6. decadic logarithm of the particle column number density (cm-2)
7. damping constant (s-1)

**Doppler profiles** are described by six parameters, since the damping constant is not relevant:

1. laboratory wavelength (Å)
2. oscillator strength
3. cosmological redshift
4. radial velocity (km s-1)
5. line broadening velocity (km s-1)
6. decadic logarithm of the particle column number density (cm-2)

Doppler profiles in a **many-multiplets analysis** to infer the variation of the fine-structure constant α are described by eight parameters:

1. laboratory wavelength (Å)
2. oscillator strength
3. cosmological redshift
4. radial velocity (km s-1)
5. line broadening velocity (km s-1)
6. decadic logarithm of the particle column number density (cm-2)
7. relativistic correction coefficient
8. Δα/α  (1.0E-05)

## Interstellar lines

Doppler profiles for **interstellar lines** are described by five parameters:

1. laboratory wavelength (Å)
2. oscillator strength
3. radial velocity (km s-1)
4. line broadening velocity (km s-1)
5. decadic logarithm of the particle column number density (cm-2)


# Example

The example data file starts with a comment on what the data is and where it comes from. The comment mark is the percent `%` character. Everything after the comment mark `%` until the end of the line is ignored. Empty lines are ignored, too. In fact, any text not within a `{section definition block}` is ignored.

````````
% Example model definition file
% Copyright (c) 2016 Ralf Quast
%
````````

A model definition block specifies a single region of spectral data, here termed section. A definition model block begins with a left curly brace `{` and ends with a right curly brace `}`. In this example, the block starts with a mnemonic for the section header. The section header consists of a single line of five entries separated by space ` `.

1. section identifier (alphanumeric)
2. path to the spectroscopic data file
3. photon wavelength (Å) specifying the begin of the section (0 = as in data file)
4. photon wavelength (Å) specifying the end of the section (0 = as in data file)
5. number of Legendre basis polynomials to be used to model the background continuum (0 = constant, 1 = linear, 2 = quadratic, 3 = cubic)

````````
{
% section 1
% id            source                  begin       end         polynomials
  C_I_1560      /data/synth1561.dat     3355.00     3359.00     3
%
````````

Average spectral resolution (R = λ/∆λ) of the instrument within the section.


````````
% spectral resolution
% initial       min         max         optimize    reference
  49000         40000       60000       0
%
````````

TBD.

````````
% absorption lines
% id
% initial       min         max         optimize    reference

  C_I_3P0-3D1_1 % C I
  1560.3092     0           0           0
  0.0719        0           0           0
  1.1508        1.150       1.152       1
  0             -10.0       0.0         0
  0             0.0         10.0        1
  12.0          11.0        14.0        1

````````

TBD.

````````
  C_I_3P1-3D2_1 % C I*
  1560.6822     0           0           0
  0.0539        0           0           0
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  12.0          11.0        14.0        1

  C_I_3P1-3D1_1 % C I*
  1560.7090     0           0           0
  0.0180        0           0           0
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P1-3D2_1

  C_I_3P2-3D2_1 % C I**
  1561.3402     0           0           0
  0.0108        0           0           0
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  12.0          11.0        14.0        1

  C_I_3P2-3D1_1 % C I**
  1561.3667     0           0           0
  0.000716      0           0           0
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P2-3D2_1

  C_I_3P2-3D3_1 % C I**
  1561.4384     0           0           0
  0.0603        0           0           0
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P2-3D2_1

  C_I_3P0-3D1_2 % C I
  1560.3092     0           0           0
  0.0719        0           0           0
  1.1508        1.150       1.152       1
  0             -10.0       10.0        0
  0             0.0         10.0        1
  12.0          11.0        14.0        1

  C_I_3P1-3D2_2 % C I*
  1560.6822     0           0           0
  0.0539        0           0           0
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  12.0          11.0        14.0        1

  C_I_3P1-3D1_2 % C I*
  1560.7090     0           0           0
  0.0180        0           0           0
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P1-3D2_2

  C_I_3P2-3D2_2 % C I**
  1561.3402     0           0           0
  0.0108        0           0           0
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  12.0          11.0        14.0        1

  C_I_3P2-3D1_2 % C I**
  1561.3667     0           0           0
  0.000716      0           0           0
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P2-3D2_2

  C_I_3P2-3D3_2 % C I**
  1561.4384     0           0           0
  0.0603        0           0           0
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P2-3D2_2
}
````````

Second section.

````````
{
% section 2
% id            source                  begin       end         polynomials
  C_I_1656      /data/synth1657.dat     3562.00     3567.00     3
%
% spectral resolution
% initial       min         max         optimize    reference
  0             0           0           0           C_I_1560
%
% absorption lines
% id
% initial       min         max         optimize    reference

  C_I_3P1-3P2_1 % C I*
  1656.2672     0           0           0
  0.0589        0           0           0
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P1-3D2_1

  C_I_3P0-3P1_1 % C I
  1656.9283     0           0           0
  0.139         0           0           0
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1

  C_I_3P2-3P2_1 % C I**
  1657.0082     0           0           0
  0.104         0           0           0
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P2-3D2_1

  C_I_3P1-3P1_1 % C I*
  1657.3792     0           0           0
  0.0356        0           0           0
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P1-3D2_1

  C_I_3P1-3P0_1 % C I*
  1657.9068     0           0           0
  0.0473        0           0           0
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P1-3D2_1

  C_I_3P2-3P1_1 % C I**
  1658.1212     0           0           0
  0.0356        0           0           0
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P0-3D1_1
  0             0           0           0           C_I_3P2-3D2_1

  C_I_3P1-3P2_2 % C I*
  1656.2672     0           0           0
  0.0589        0           0           0
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P1-3D2_2

  C_I_3P0-3P1_2 % C I
  1656.9283     0           0           0
  0.139         0           0           0
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2

  C_I_3P2-3P2_2 % C I**
  1657.0082     0           0           0
  0.104         0           0           0
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P2-3D2_2

  C_I_3P1-3P1_2 % C I*
  1657.3792     0           0           0
  0.0356        0           0           0
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P1-3D2_2

  C_I_3P1-3P0_2 % C I*
  1657.9068     0           0           0
  0.0473        0           0           0
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P1-3D2_2

  C_I_3P2-3P1_2 % C I**
  1658.1212     0           0           0
  0.0356        0           0           0
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P0-3D1_2
  0             0           0           0           C_I_3P2-3D2_2
````````

Generic lines (unidentified species)

````````
  G1 % generic
  3564.10       3563.90     3564.20     1
  1.0           0           0           0
  0.0           0           0           0
  0.0           0           0           0
  7.0           4.0         10.0        1
  12.0          10.0        14.0        1

  G2 % generic
  3564.30       3564.20     3564.40     1
  1.0           0           0           0
  0.0           0           0           0
  0.0           0           0           0
  0             0           0           0           G1
  12.0          10.0        14.0        1

  G3 % generic
  3564.55       3564.40     3564.70     1
  1.0           0           0           0
  0.0           0           0           0
  0.0           0           0           0
  0             0           0           0           G1
  12.0          10.0        14.0        1
}
````````
