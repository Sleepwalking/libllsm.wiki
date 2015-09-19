```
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