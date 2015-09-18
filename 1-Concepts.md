What does LLSM do?
---

We all know that speech sound can be stored as waveform. But waveform may not be an efficient representation in terms of the ease to manipulate, such as shifting the pitch or stretching its length. Once you try to time compress, techincally, downsample and interpolate the speech waveform, you would find the pitch and timbre are also changed along with the duration, which make it sounds like Mickey Mouse.

This is usually not what we want to hear. We hope to modify only certain aspects of the speech at a time, while keeping other aspects intact. Thus the need for a more powerful speech representation arises; such representation should allow us to modify each aspect (pitch, duration and timbre) independently. If we convert speech waveform to this representation, perform modifications, and convert it back to waveform, the result would sound better than directly modifying the waveform. Such process is called *vocoding*.

**LLSM (Low Level Speech Model) is a flexible speech representation that tries to handle the above work. It comes with an analysis algorithm and a synthesis algorithm, which allow us to convert back and forth between speech waveform and LLSM parameters.** The structure of LLSM and its analysis/synthesis algorithms are implemented in libllsm.

Note that LLSM is not a lossless speech coder, which means after converting LLSM parameters back to waveform, the result won't be exactly same as the waveform from which parameters were derived. However, you can hardly hear the difference.
