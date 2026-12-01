
<!-- README.md is generated from README.Rmd. Please edit that file -->

## AeroSampleR Introduction

Air sampling systems are used in many applications that require the
monitoring of hazardous airborne particles. When tubing is used to
collect aerosol particles, some of the particles are lost along the way.
The efficiency of the system depends on the particle and tubing
configuration.

This version of AeroSampleR provides sampling efficiency for a limited
set of system elements. Sampling systems always include a probe, after
which are combinations of straight tubing and bends. While some systems
include expansion or contraction elements, or sample splitters. These
components are not covered in this version of AeroSampleR. The probe
model is limited to a simple open ended pipe in still air.

AeroSampleR relies on the concept of aerodynamic median activity
diameter (AMAD), which accounts for particle density and shape, leaving
equivalent spherical water droplets as the modeling targets.

Efficiency functions are based predominantly on testing with aerosol
particles through stainless steel tubing. The
[Zhang](https://doi.org/10.1016/j.jaerosci.2012.05.007) and
[Pui](https://doi.org/10.1080/02786828708959166) bend models are used in
this package.

The aerosol transport models are based on tests on clean systems. This
package is designed primarily for new tubing designs. If a system is not
maintained clean – and free of condensation, there can be no expectation
that sampling efficiency models will be accurate.

### example data

The first task in evaluating a system is to set up a table that includes
all the “elements” with the following column headers: - `system`
optional. Useful if you want to subset the system data for multiple
systems - `el_num` sequential number of the element - `el_type` starting
with “probe”, followed by “tube” and “bend” elements. Order should
follow naturally from the sample collection point to the last element
before the sample filter. Only these exact names are allowed. -
`length_cm` length of tubes in centimeters. Leave blank for probe and
bends. - `angle_to_horiz` degree of slope of straight tube elements.
Leave blank for probes and bends. - `orient` orientation of the probe.
Options are “u” for up, “d” for down and “h” for horizontal.
\``bend_angle` how many degrees a bend turns the sample. Typically, 90
or 45. Leave blank for probes and tubes. - `bend_rad_cm` the bend radius
in centimeters. Leave blank for probes and tubes.

<img src="man/figures/README-unnamed-chunk-3-1.png" alt="" width="100%" />

### 1) Get the system data

You need to get this data into R. Name it `sys_df` to allow default use
of this data in the efficiency functions. There are many options on how
to do this and Rstudio makes it easy from the Environment tab.

### 2) Create particle distribution with `particle_dist()`

This function provides a logarithmic distribution of 1000 particle sizes
and an additional set of discrete particles. By default, the
logarithmically-distributed particles have an AMAD of 5 and a lognormal
standard deviation of 2.5, consistent with ICRP 66.

The discrete particles are 1, 5, and 10 micrometers AMAD.

``` r
df <- particle_dist() #Default
```

<img src="man/figures/README-unnamed-chunk-5-1.png" alt="" width="100%" />

### 3) Set up the parameters for tube size, flow rate, temperature, and pressure. These parameters are not particle dependent. Since they are the same for all particle sizes, they are not included in the working data frame (df).

- D_tube is the inner diameter of the tube {cm}
- Q_lpm is the flow rate of air {lpm}
- T_C is the system pressure {Celsius}
- P_kPa is the pressure of the system {kPa}

``` r
# In this example the tubing wall is 1.65 mm thick. 
params <- set_params_1("D_tube" = 2.54 - (2 * 0.165), #1 inch tube diameter
                       "Q_lpm" = 2 * 28.3, #2 cfm converted to lpm
                       "T_C" = 25, 
                       "P_kPa" = 101.325)
```

Next, we compute the particle size-dependent parameters. These include
factors for transport efficiency computation. - Cunningham Correction
Factor {C_c} - terminal settling velocity {v_ts} - Particle Reynolds
number (tube) {Re_p} - Stokes number {Stk}

``` r
df <- set_params_2(df, params)
```

At this point, our main particle distribution data frame has been
modified with computed factors for use in the transport efficiency
models, row by row.

### 4) Next, we compute the efficiency, element by element in transport order. We have only four elements in this example and we will evaluate them with `prob_eff()`, `tube_eff()`, `bend_eff()`, and lastly `tube_eff()` again. This will add columns to our particle data frame.

Calculate the efficiency of the probe via `prob_eff()` and add it to a
new data frame. The orient argument sets the orientation of the probe.
“u” means the probe is vertically upward. “d” is for a vertically
downward facing probe. “h” is for a probe in a side configuration. The
probe is in the first row, so we use `[1]` to identify the orient
parameter.

``` r
df <- probe_eff(my_df = df, el_num = 1, my_params = params, my_sys_df = sys_df) 
```

Calculate the efficiency of the first tube. Tube Efficiency is found
using `tube_eff()` function. The length is given in cm (`length_cm`) and
the angle from tube to horizontal orientation parameter
(`angle_to_horiz`) is specified here. All three parameters can be added
to the above data frame, which will return a column for each
distribution.

``` r
df <- tube_eff(my_df = df, el_num = 2, my_params = params, my_sys_df = sys_df)
```

Calculate the efficiency of the bend. Here, we’ll take the Zhang model
option. Bend Efficiency is found via the `bend_eff()` function and is
where you will choose to use one of three different tube models {Zhang
(the default), or Pui}. The bend angle and element number are also
listed in the function.

``` r
df <- bend_eff(my_df = df, el_num = 3, my_params = params, my_sys_df = sys_df)
```

Finally, we’ll calculate transport efficiency through the last tube
element.

``` r
df <- tube_eff(my_df = df, el_num = 4, my_params = params, my_sys_df = sys_df)
```

### At this point, the transport efficiencies have been built into the data frame. Let’s have a look at a sample of the lognormal rows and all the discrete rows.

*It doesn’t all fit horizontally, so match the top portion and the
bottom portion by the row number.*

``` r
(df[c(seq(100, 700, length.out = 5), 1001:1003), -c(4:7)])
#>              D_p         prob     dist eff_probe_1 eff_tube_2 eff_bend_3
#> 100   0.00167609 1.396887e-19 log_norm   0.9999926  0.5628601  0.9999998
#> 250   0.01047726 7.362009e-13 log_norm   0.9999540  0.9501266  0.9999985
#> 400   0.06549350 7.101852e-08 log_norm   0.9997123  0.9948791  0.9999867
#> 550   0.40940077 1.253970e-04 log_norm   0.9982018  0.9986778  0.9997803
#> 700   2.55916979 4.052688e-03 log_norm   0.9887590  0.9838381  0.9922260
#> 1001  1.00000000 1.000000e+00 discrete   0.9956077  0.9969063  0.9988344
#> 1002  5.00000000 1.000000e+00 discrete   0.9780280  0.9384595  0.9686750
#> 1003 10.00000000 1.000000e+00 discrete   0.9557690  0.6079818  0.8699504
#>      eff_tube_4
#> 100   0.9086574
#> 250   0.9915105
#> 400   0.9991519
#> 550   0.9998770
#> 700   0.9999714
#> 1001  0.9999421
#> 1002  0.9999821
#> 1003  0.9999889
```

### 5) Generate reports with `report_basic`, `report_plots` and `report_cum_plots`

The `report_basic` function provides total system efficiency for either
all of the logarithmically distributed particles or all of the discrete
particle sizes.

The `report_plots` function shows individual element efficiency. The
`report_cum_plots` function shows cumulative efficiency through the
system. This plot takes efficiency data from the rows of the data frame.
It therefore only works for individually selected particle sizes.

We’ll show the parameter set first, so that the output message on the
basic report, regarding units, makes sense.

``` r
report_params(params)
#>             name        value                       units
#> 1         D_tube 2.210000e-02                      meters
#> 2          Q_lpm 5.660000e+01           liters per minute
#> 3   velocity_air 2.459182e+00           meters per second
#> 4            T_K 2.981500e+02                      Kelvin
#> 5          P_kPa 1.013250e+02                         kPa
#> 6    density_air 1.183907e+00          kg per cubic meter
#> 7  viscosity_air 1.837408e-05                        Pa-s
#> 8            mfp 6.665617e-02                  micrometer
#> 9    density_par 1.000000e+03          kg per cubic meter
#> 10            Re 3.501829e+03    unitless Reynolds number
#> 11             k 1.380700e-23 unitless Boltzmann constant
```

``` r

ft <- flextable(report_basic(my_df = df, dist = "discrete"))
ft <- colformat_double(ft, digits = 3)
ft <- set_caption(ft, "results for discrete particle diameters")
ft
```

<img src="man/figures/README-unnamed-chunk-14-1.png" alt="" width="100%" style="display: block; margin: auto;" />

``` r

report_plots(my_df = df, "discrete")
```

<img src="man/figures/README-unnamed-chunk-14-4.png" alt="" width="100%" style="display: block; margin: auto;" />

``` r

report_cum_plots(my_df = df, 1)
```

<img src="man/figures/README-unnamed-chunk-14-5.png" alt="" width="100%" style="display: block; margin: auto;" />

``` r
report_cum_plots(my_df = df, 5)
```

<img src="man/figures/README-unnamed-chunk-14-6.png" alt="" width="100%" style="display: block; margin: auto;" />

``` r
report_cum_plots(my_df = df, 10)
```

<img src="man/figures/README-unnamed-chunk-14-7.png" alt="" width="100%" style="display: block; margin: auto;" />

``` r


ft <- flextable(report_basic(my_df = df, dist = "log"))
ft <- colformat_double(ft, digits = 3)
ft <- set_caption(ft, "results for log distribution of particle diameters")
ft  
```

<img src="man/figures/README-unnamed-chunk-14-2.png" alt="" width="100%" style="display: block; margin: auto;" />
