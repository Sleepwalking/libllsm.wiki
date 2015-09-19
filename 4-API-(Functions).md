###llsm_init
Obtain a configuration set initialized with default values.

`llsm_parameters llsm_init();`

###llsm_analyze
Analyze a speech waveform and return LLSM model parameters.

`llsm* llsm_analyze(llsm_parameters param, FP_TYPE* x, int nx, int fs, FP_TYPE* f0, int nf0);`

| name | description |
| ------------- | ------------- |
| param | vocoding configuration set |
| x | input speech signal |
| nx | length of x |
| fs | sampling rate of x, in Hertz |
| f0 | an array of fundamental frequency of x, in Hertz |
| nf0 | length of f0 |

###llsm_synthesize
Given LLSM model parameters, synthesize and return speech waveform.

`FP_TYPE* llsm_synthesize(llsm_parameters param, llsm* model, int* ny);`

| name | description |
| ------------- | ------------- |
| param | vocoding configuration set |
| model | LLSM model parameters |
| ny | pointer to an integer which stores the length of synthesized signal (as return value) |

###llsm_delete
Delete a LLSM model parameter set.

`void llsm_delete(llsm* model);`

| name | description |
| ------------- | ------------- |
| model | LLSM model parameters |
