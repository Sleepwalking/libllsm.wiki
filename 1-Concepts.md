What does LLSM do?
---

We all know that speech sound can be stored as waveform. But waveform may not be an efficient representation in terms of the possibility to manipulate, such as shifting the pitch or stretching its length. Once you try to time compress, techincally, downsample and interpolate the speech waveform, you would find the pitch and timbre are also changed along with the duration, which make it sounds like Mickey Mouse.

This is usually not what we want to hear. We hope to modify only certain aspects (pitch, duration or timbre) of the speech at a time, while keeping other aspects intact. Thus the need for a more powerful speech representation arises; such representation should allow us to modify each aspect independently. If we convert speech waveform to this representation, perform modifications, and convert it back to waveform, the result would sound better than directly modifying the waveform. Such process is called *vocoding*.

**LLSM (Low Level Speech Model) is a flexible speech representation that tries to handle the above work. It comes with an analysis algorithm and a synthesis algorithm, which allow us to convert back and forth between speech waveform and LLSM parameters.** The structure of LLSM and its vocoder are implemented in *libllsm*.

Note that *libllsm* is not a lossless vocoder, which means after converting LLSM parameters back to waveform, the result won't be exactly same as the waveform from which parameters were derived. However, you can hardly hear the difference.

Field of Application
---

Conventional vocoding techniques try to maximize speech quality while minimizing bandwidth consumption, taking account of low SNR scenarios (e.g. talking over phone).

These are **not** what LLSM is designed for. Instead, LLSM targets at Artistic Speech Synthesis and Singing Voice Synthesis, where bandwidth, noise and distortion are typically not an issue. In other words, we're willing to sacrifice some bandwidth in exchange for more detailed modelling and we don't need to care about low SNR.

What can we do with *libllsm*?
---

*libllsm* itself is just a vocoder; it only does "format conversion".  
But there would be lots of fun if we modify the intermediate LLSM parameters by a little bit.

LLSM offers you the possibility to control the frequency, amplitude and phase of each individual harmonic along time, thanks to the underlying sinusoidal sub-model. Moreover, you can reshape the frequency response of breath sounds and consonants, as well as energy distribution of turbulent noise in relatively high frequency band. The parameters are interpolatable between frames, which means we can do cross-synthesis and mixing/joining different speech segments together!

Why Low Level
---

You may notice the above modifications are quite fundamental and have lots of things to do with signals - this is why I name it **Low Level** Speech Model. In essence, **the whole meaning of LLSM is to parameterize speech with minimal quality loss, making it *possible* to be modified, but rather than making it *easy* to be modified**.