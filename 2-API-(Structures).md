Floating Point Type
---

```c
#define FP_TYPE double
```

All floating point numbers are defined through macro `FP_TYPE` so it's possible to switch between double and single precision. However we haven't tested the library on single float yet, and one known problem is that `external/fftsg_h.c` uses double precision only. So you may have to do a few adaptions to use single float.

llsm_parameters
---

```c
typedef struct {
  // params for analysis
  int a_nhop;           // hop size in samples
  int a_nhar;           // number of harmonics
  int a_nhare;          // number of harmonics for noise energy
  int a_nnos;           // size of noise spectrum
  FP_TYPE a_noswrap;    // wrapping factor for noise spectrum
  FP_TYPE a_tfft;       // size of transformation in seconds
  FP_TYPE a_rwin;       // ratio of analysis window length to period
  FP_TYPE a_mvf;        // maximum voiced frequency

  // params for synthesis
  int s_fs;             // sampling frequency
} llsm_parameters;
```

`llsm_parameters` contains configurations for the vocoder. It is passed into both analysis and synthesis functions to control many details in the whole operation.

Those members begin with `a_` are analysis settings; those with `s_` are synthesis settings.

llsm
---

```c
typedef struct {
  llsm_sinparam* sinu;  // sinusoidal parameters
  llsm_sinparam* eenv;  // sinusoidal parameters for turbulent noise energy
  FP_TYPE** noise;      // wrapped noise spectrogram
  FP_TYPE* emin;        // minimum turbulent noise energy
  FP_TYPE* f0;          // fundamental frequency (Hz)
  llsm_conf conf;       // configuration
} llsm;
```

`llsm` is the main structure which holds the LLSM model parameters. Each `llsm` object describe a whole speech utterance (it actually can be arbitrary long, if you want).
