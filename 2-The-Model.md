The Low Level Speech Model
---

Similar to other Sinusoid+Noise-based speech models, LLSM describes speech as the algebraic sum of

1. sinusoidal (quasiharmonic) and periodic component for voicing parts;
2. noisy and stochastic component for unvoiced parts (e.g. unvoiced consonants) and breath sounds accompanying the voiced speech;

Prof. Xavier Serra's and Prof. Yannis Stylianou's papers (see works cited in readme) did a good job on setting up the above framework.  
Differences between LLSM and other models emerge when we go into details.

###1. The Sinusoidal Component

Periodic parts in the speech signal are approximated using a fixed number of sinusoids, each represents a certain harmonic of fundamental frequency. Although we know voiced speech is almost perfectly harmonic, inharmonicity still does happen so we allow these sinusoids to slightly deviate from integer multiples of f0. In summary, we keep tracking frequencies, amplitudes and phases of each harmonic/sinusoid on each time instant during analysis.

###2. The Noise Component

Aperiodic signals such as unvoiced consonants (think of plosives `/b/` `/p/` `/t/` and fricatives `/s/` `/ʒ/`) can't be well represented by Sinusoidal Model because they don't have nice harmonic structure. Another thing to pay attention is the air flow coming out during phonation - it also brings a noise which is relatively weak comparing to the periodic component, but still audible and its absence would make a difference. What's more, the energy of such noise in high frequency band (for example, > 8kHz) is quasiperiodic and synchronous to f0; we call these high frequency noise "turbulent noise".

LLSM models the noise using its spectral envelope. But storing it in full-resolution would be space consuming - say we're using 1024-point STFT and each spectral envelope would then take 512 numbers. To alleviate this issue, LLSM subsamples the spectral envelope on an auditory scale, which is obtained by increasing the wrapping factor of mel-frequency scale. This does introduce a quality loss, but the adoption of an auditory scale reduces the loss to an acceptable extent.

Finally, the energy variation of turbulent noise is also modeled as sinusoids since it's also quasiharmonic. The difference is that only 3 to 5 harmonics would suffice and there's no need to model the noise here. Note that noise energy has a large DC offset for which sinusoidal model won't work. So we need to track down this DC separately.  
Credit for turbulent noise modeling goes to Yannis Pantazis' work (see works cited in readme).
