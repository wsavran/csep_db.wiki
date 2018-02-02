**N(umber) Test**: As the name suggests, the N-test compares the number of events in the observations with the number of events in the simulated catalog. Like the L-test, a quantile score is computed as the fraction of simulated events less than the observed number of events. The observed number of events should be in the center of the distribution of the simulated catalog. The N-test provides the ability to reject a model that might be under-predicting events, but was not rejected using the L-test. The N-test does not consider the forecasted or observed spatial distribution of earthquakes.

**L(Data Consistency / Likelihood) Test**: The data-consistency test shows whether the observed likelihood of the hypothesis is consistent with likelihoods obtained from simulations. The test statistic for the L-test is the quantile score γ. γ represents the fraction of simulated likelihood values, less than or equal to the observed likelihood values. As such, if is small, the observed likelihood values are smaller than the simulated likelihoods meaning that the forecast over-predicted the hazard. Conversely, if γ_q is large, the observed likelihood values are larger than the simulated likelihoods. If the observed likelihood is in the middle of the simulated likelihoods, then the model agrees with the data.

**R(atio) Test**: The R-test compares two competing hypotheses using joint-likelihood ratios. The test statistic α represents the fraction of simulated joint-likelihood less than or equal to the observed joint-likelihood. By assuming that each forecast represents both a null-hypothesis and a test-hypothesis, the best performing model within a forecast group can be chosen. Significant values (either large or small) for the ratio indicate that the forecast can be taken in favor of a competing forecast.

**Fault-based Model**: In contrast with a grid-based model, a fault-based model assigns forecasts based on known faults.  For example, UCERF3 incorporates a fault-based approach that forecasts seismicity on individual faults or fault segments, as opposed to intervals typically gridded by 0.1 latitude/longitude and 0.1 Mw units.

**Point-process Model**:

**Grid-based Model**: In a grid-based forecast model, earthquake frequency-magnitude distributions are assigned to bins discretized by latitude and longitude ranges. Seismicity-rate forecasts are reported within each bin. These models do not implicitly contain information about individual faults although the seismicity forecasted should be clustered around known faults.

**Alarm-based Forecast**: A state-based forecasting model where an 'alarm' is triggered for a predefined space-time region based on a decision function; typically, where an alarm function exceeds a given threshold. For this region, an 'alarm' is issued and a target earthquake with magnitude M ≥ Mtarget is expected to occur.

**Rate-based Forecast**: Rate-based models estimate the rate parameter of the Poisson process that characterizes the occurrence of Mmin ≤ M ≤ Mmax earthquakes within a given space-time region. In contrast with alarm-based forecasts, the rate parameter can be converted into a probability of occurrence of the earthquake within the same magnitude range.

**Dynamic Forecast**: In dynamic forecasts, such as UCERF3, earthquake rupture probabilities are updated based on changing seismic conditions. This style of forecasts contrasts with static forecasts that do not update probabilities based on recent seismicity.

**Molchan Error Diagrams**:

**Contingency-Table Tests**:

**Forecast Group**: Collection of comparable forecasts for the same region with the same target events. The forecast group should use the same catalog data as well. For example, a forecast group could represent one-day forecast models for California using the same catalog.

**Likelihood**: The probability of observing ω events in a bin with expectation λ given by the Poisson distribution.

**Joint Likelihood**: Probability of realizing the observed number of earthquakes, given the expectation in all of the bins. In other words, the joint likelihood can be expressed as the sum of the individual bin log-likelihoods. The log-likelihood-ratio defined as the difference in likelihood between two models allows for pairwise comparisons between individual forecasts.

**Hypothesis**: Expressed as a forecast of earthquake rates per specified bin. The bins are defined by intervals of location (volume), magnitude, time, and focal mechanism. In the RELM framework, a hypothesis must generate a well-defined forecast of future earthquakes including location, magnitude, and time.

**Expectation**: The forecasted number λ of earthquakes for any given bin b, equal to the earthquake rate multiplied by the bin size.

**Forecast**: A set Λ of numerical estimates for the expected number of earthquakes in each bin, based on a hypothesis.

**Bin**: A bin b is defined using intervals of the location, time, magnitude, and focal mechanism. Therefore, b represents a multi-dimensional interval.

**Model**: A particular methodology used to express a scientific idea.

**Test**: In contrast with typical statistical testing using a standard null hypothesis, RELM implements a framework that compares each test hypothesis against all other hypotheses. This allows for significance to be determined between two competing hypotheses.
