# KFMDeint

KFMDeint ([KFMDeint.avsi](https://github.com/rainman74/AviSynthCUDAFilters/blob/master/TestScripts/KFMDeint.avsi)) is a deinterlacing filter that uses KFM and KTGMC.

Internally it invokes [Inverse Telecine](https://github.com/rainman74/AviSynthCUDAFilters/wiki/Inverse-Telecine-Filters), [QTGMC supplemental filtering](https://github.com/rainman74/AviSynthCUDAFilters/wiki/QTGMC-Supplemental-Filter), [scene-change frame replacement (DecombUCF)](https://github.com/rainman74/AviSynthCUDAFilters/wiki/DecombUCF), KTGMC, and KSMDegrain.

### KFMDeint(clip src, int "mode", int "pass", string "preset", float "thswitch", bool "ucf", bool "nr", bool "svp", string "filepath", bool "cuda", int "dev", int "threads", bool "show")

* **clip src**  
  * Source clip (interlaced)
* **int mode = 0**  
  * Processing mode. The following values are available:  
    * **0:** VFR  
    * **1:** 60fps via QTGMC  
    * **2:** 24fps via KFM  
    * **3:** 3‑clip mode for 24/30/60fps  
    * **4:** VFR (60fps output)  
  * For **mode=3**, the function returns three clips for 24p, 30p, and 60p. (More precisely, it returns a function that yields the corresponding clip when an fps is passed as an argument.)
* **int pass = 0**  
  * Pass number when using multipass. The following values are available:  
    * **0:** Single pass (no multipass). Processes in real time. **mode=0** and **mode=4** perform the same processing (a 60fps clip is returned).  
    * **1:** Telecine pattern analysis (available in **mode=0,2,4**)  
    * **2:** Timecode generation (requires the result of **pass=1**; available in **mode=0,4**)  
    * **3:** Frame output (in **mode=2** requires **pass=1** results; in **mode=0,4** requires **pass=2** results)  
  * For **pass=1,2**, when you request frames until the end of KFMDeint’s output clip, analysis results are written to files, which are required for the subsequent pass.
  * Advantages of multipass:  
    * Slightly higher accuracy  
    * Telecine patterns become more stable  
    * Can output VFR timecodes
* **string preset = (Height(src) >= 720) ? "Faster" : "Slower"**  
  * Q(K)TGMC preset
* **float thswitch = 0.5**  
  * Threshold for switching between 24/30fps and 60fps
* **bool ucf = false**  
  * Whether to enable [DecombUCF](https://github.com/rainman74/AviSynthCUDAFilters/wiki/DecombUCF)
* **bool nr = false**  
  * Whether to enable noise reduction via KSMDegrain
* **bool svp = false**  
  * Whether to enable frame interpolation via [SVP](https://www.svp-team.com/wiki/Main_Page/ja)  
  * Requires [Avisynth and Vapoursynth plugins](https://www.svp-team.com/wiki/Download#libs)  
  * SVP is supported only in **mode=2** or **4**. In **mode=2**, an interpolated 60fps clip is returned.
* **string filepath = "kfmdeint"**  
  * Output path prefix for intermediate files when using multipass. Filenames will be as follows (the _kfmdeint_ part is replaced by the string specified by `filepath`):  
    * Telecine pattern analysis result (**pass=1** output): _kfmdeint_.result.dat  
    * Frame durations (**pass=2** output): _kfmdeint_.duration.txt  
    * Timecodes (**pass=2** output): _kfmdeint_.timecode.txt
* **bool cuda = false**  
  * Whether to process with CUDA
* **int dev = 0**  
  * GPU index to use when processing with CUDA
* **int threads = 6**  
  * Number of threads when processing on CPU
* **bool show = false**  
  * Show info at top-left corner

#### Example: VFR via multipass

First, run **pass=1** (request frames to the end of the clip):
```
LWLibavVideoSource("path_to_source").OnCPU(2)
KFMDeint(mode=0, pass=1, cuda=true)
```
This outputs _kfmdeint_.result.dat.

Next, run **pass=2** (again, request frames to the end):
```
LWLibavVideoSource("path_to_source").OnCPU(2)
KFMDeint(mode=0, pass=2, cuda=true)
```
This outputs _kfmdeint_.duration.txt and _kfmdeint_.timecode.txt.

Finally, encode with **pass=3**:
```
LWLibavVideoSource("path_to_source").OnCPU(2)
KFMDeint(mode=0, pass=3, cuda=true)
```
Apply _kfmdeint_.timecode.txt to the encoded result to complete VFR conversion.

#### Example: **mode=3**
```
LWLibavVideoSource("path_to_source").OnCPU(2)
c = KFMDeint(mode=3, cuda=true)
c(24) # 24fps clip
c(30) # 30fps clip
c(60) # 60fps clip
```
