Developers are expected to have some speech signal processing background, or at least some understanding of what's going on in the frequency domain, etc. However, an introduction of these background knowledge goes beyond the scope of this manual.

Dependencies
---

*libllsm* does not depend on any static or dynamic library.  
But the demo under `test/` depends on [*libpyin*](https://github.com/Sleepwalking/libpyin) and [*libgvps*](https://github.com/Sleepwalking/libgvps), which performs fundamental frequency extraction - *libllsm* itself doesn't extract f0 so you may need to bring your own f0 extractor.

How to build
---

* `git clone` and `cd` into libllsm directory;
* `make`

###Build the demo
* `git submodule init`
* `git submodule update`
* if `external/libpyin` and `external/libpyin/external/libgvps` don't show up, download and place them there;
* `make test`

\* git submodule sucks; I'm planning to remove it.
