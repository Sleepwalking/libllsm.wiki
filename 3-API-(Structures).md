###Floating Point Type

```c
#define FP_TYPE double
```

All floating point numbers are defined through macro `FP_TYPE` so it's possible to switch between double and single precision. However we haven't tested the library on single float yet, and one known problem is that `external/fftsg_h.c` uses double precision only. So you may have to do a few adaptions to use single float.

###llsm_parameters

```c
typedef struct {
  // params for analysis
  int a_nhop;           // hop size in samples
  int a_nhar;           // number of harmonics
  int a_nhare;          // number of harmonics for noise energy
  int a_nnos;           // size of noise spectrum
  FP_TYPE a_noswrap;    // warpping factor for noise spectrum
  FP_TYPE a_tfft;       // size of transformation in seconds
  FP_TYPE a_rwin;       // ratio of analysis window length to period
  FP_TYPE a_mvf;        // maximum voiced frequency

  // params for synthesis
  int s_fs;             // sampling frequency
} llsm_parameters;
```

`llsm_parameters` contains configurations for the vocoder. It is passed into both analysis and synthesis functions to control many details in the whole operation.

Note: 'wrap' as in `a_noswrap` is a typo which should be 'warp'. But for backward compatibility we have to leave it uncorrected. Or, you may understand it as a wrapping function mapping warped frequency to Hertz.

Those members begin with `a_` are analysis settings; those with `s_` are synthesis settings.

###llsm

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

`llsm` is the main structure which holds the LLSM model parameters. Each `llsm` object describe a whole speech utterance (it can be arbitrarily long, if you want).

LLSM analyzes speech into a list of overlapping frames, each lasts a few milliseconds and contains a set of time-local parameters which only describe signals around the frame. Thus, all `FP_TYPE*` parameters (e.g. `f0`, `emin`) can be simply **indexed by number of frame along time**. For `FP_TYPE**` (e.g. `noise`), unless otherwise specified, **the first dimension is time (in frames), and the second dimension holds a set of parameters on some particular frame**.

###llsm_sinparam

```c
typedef struct {
  FP_TYPE** freq; // Hz
  FP_TYPE** ampl; // linear
  FP_TYPE** phse; // rad
  int nfrm;
  int nhar;
} llsm_sinparam;
```

`llsm_sinparam` contains parameters for a sinusoidal model. Actually it's a quasiharmonic model because the second dimension of `freq`, `ampl` and `phse` is binded to harmonics of corresponding indices. For example, `freq[n][5]` is always the frequency of the sixth (it starts with zero) harmonic no matter what n is.

`nfrm` specifies the size of the first dimension of those three matrices; `nhar` is the size of the second dimension.

Phase is handled with special care. The phase of the 1st harmonic, or fundamental, is rotated to zero and all harmonics above are rotated accordingly to synchronize with the fundamental. Finally what we get are the relative phase differences between the fundamental and each harmonic.

###llsm_conf

```c
typedef struct {
  int nfrm;             // number of frames
  int nhop;             // hop size in samples
  int nhar;             // number of harmonics
  int nhare;            // number of harmonics for noise energy
  int nnos;             // size of noise spectrum
  FP_TYPE mvf;          // maximum voiced frequency
  FP_TYPE nosf;         // upper bound of noise frequency
  FP_TYPE noswrap;      // wrapping factor for noise spectrum
} llsm_conf;
```

`llsm_conf` are configurations for (or properties of) `llsm`. Note how `llsm_conf` is different from `llsm_parameters` - the former serves for the model while the later serves for analysis-synthesis process.
