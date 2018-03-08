# Format

Spectroscopic data for Especia are expected to be in a variant of character-separated values format. Two columns must contain the *wavelength* (Å) and the *spectral flux* (arbitrary unit) of the spectrum. The optional third column may contain the *spectral flux uncertainty*. The optional fourth column may exhibit a *data mask*, indicating a data record not to be considered. In summary, the four columns are:

1. Wavelength (Å)
2. Spectral flux (arbitrary unit)
3. Spectral flux uncertainty (same arbitrary unit) - *optional*
4. Mask (0 = bad) - *optional*

Lines with a hash mark `#`, an exclamation point `!` or a percent sign `%` in the first text column are interpreted as comments. Inline comments are not permitted. Empty lines are ignored. The character set is US-ASCII.

The number format is flexible and the number of space characters used to separate them is arbitrary. *The wavelength sampling must be equidistant for most accurate modelling of the instrumental convolution.* If you use spectroscopic data with a non-equidistant sampling, the instrumental convolution will be accurate at the center of a data section, but will become more inaccurate farther away. For data sections not too long, however, the inaccuracy may be acceptable.

# Example

The example data file starts with a comment on what the data is and where it comes from. The comment mark is the hash `#` character.

```
# Example data
# Copyright (c) 2016 Ralf Quast
#
```

The data sections starts with a comment that explains the columns. The actual numbers follow in records of four columns, separated by space ` ` characters. Data records not to be considered in the analysis (e.g. hits by cosmic rays) are to be indicated by the number `0` in the fourth column.  

```
#  Wavelength (A)         Flux (arb. unit)        Flux uncertainty (arb. unit)  Mask (0 = bad)
   3355.00000000000       1.010119585239950       1.875573987277340E-002
   3355.01250000000       0.982919755353500       1.842703329222910E-002
   3355.02500000000       0.981813323326010       1.846016733876327E-002        0
   3355.03750000000       1.024143690426320       1.885912689028925E-002        0
   3355.05000000000       0.995161204839115       1.855322674414309E-002        0
   3355.06250000000       0.989148057261948       1.848122171158930E-002
   3355.07500000000       0.991362047445012       1.857716640148533E-002
   3355.08750000000       0.986316234076342       1.848422752143110E-002
   3355.10000000000       0.985647730837961       1.845715761064067E-002
   3355.11250000000       0.980943375978718       1.849924924475549E-002
   3355.12500000000       0.964898853995894       1.830604030118134E-002
   3355.13750000000       0.996834981161730       1.858015668985562E-002
   3355.15000000000       1.000924851474110       1.867559311441385E-002
   3355.16250000000       1.016994838401840       1.873202843490937E-002
   3355.17500000000       1.017896588091050       1.877350379768808E-002
   3355.18750000000       1.008624355096520       1.874981482449680E-002
   3355.20000000000       0.971627119950609       1.837268505017489E-002
   3355.21250000000       1.025647737123580       1.882079229521399E-002
   3355.22500000000       0.986233534891399       1.850825642660377E-002        0
   3355.23750000000       1.001853304683790       1.862495340359952E-002
   ...
```

In the example above the wavelength sampling is equidistant. Additional example spectrum data (`.dat`) files are included with the test resources of Especia.