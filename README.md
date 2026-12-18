# Dynamic Lagged Factor Analysis (DLFA)
Dynamic factor analysis (DFA) is widely used in fisheries
science to estimate synchronous variation in demographic rates among
species and areas. Distributed lag (DL) regression models are less
commonly used, but can estimate time-lagged responses to a specified
driver. Here, we combine DFA and DL to form Dynamic lagged factor
analysis (DLFA), which simultaneously estimates latent drivers and
variable-specific lags and can be efficiently estimated as a Gaussian
Markov random field using package \texttt{dsem}. We demonstrate DLFA by
estimating contemporaneous and lagged responses to a shared factor in
sablefish cohort strength across seven regions in the Northeast Pacific.
This analysis identifies positive contemporaneous synchrony, but also a
positive lagged response in the Bering Sea, Aleutian Islands, and
Chatham Strait relative to the Gulf of Alaska. Similarly, a simulation
experiment shows that lagged responses are estimable for 40-year
time-series without substantial bias, albeit with modest precision. We
recommend greater consideration of time-lags in exploratory factor models, and
that multi-area stock assessment models consider representing lagged
correlations among process errors.
