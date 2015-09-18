###llsm_init
Obtain a configuration set initialized with default values.

`llsm_parameters llsm_init();`

###llsm_analyze
Analyze a speech waveform and return LLSM model parameters.

`llsm* llsm_analyze(llsm_parameters param, FP_TYPE* x, int nx, int fs, FP_TYPE* f0, int nf0);`

###llsm_synthesize
Given LLSM model parameters, synthesize and return speech waveform.

`FP_TYPE* llsm_synthesize(llsm_parameters param, llsm* model, int* ny);`

###llsm_delete
Delete a LLSM model parameter set.

`void llsm_delete(llsm* model);`
