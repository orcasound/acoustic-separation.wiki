## GSoC 2022 Final Report

## Project description
Since orca sounds are recorded using underwater microphones known as hydrophones, this project intends to develop a novel machine learning pipeline to analyse, detect, and classify orca calls from the audio captured by the hydrophones. In particular, we focused on the pre-processing stage prior to feeding the denoised audio to Spleeter, a pretrained audio source separation model. Most pre-processing techniques utilised were adapted from Kawade et al 's paper[1]. 
They are
- Fourier Transforms
- Least Mean Square
- Discret Wavelet Transfoms
- Short Time Fourier Transforms
- Empirical Mode Decomposition 
- Spectrogram analysis
## Key Deliverables
- A [graphical user interface (GUI)](https://github.com/orcasound/acoustic-separation/tree/499be1959a553155c113f9e89b3661cb4dea6d10/GUI) that allows any user to pre-process any ".wav" or ".mp3" file using Fourier Transforms or Discrete Wavelet Transforms while offering thorough plot analysis of the audios.
- [Code to allow any developer to access pre-processing techniques](https://github.com/orcasound/acoustic-separation/blob/499be1959a553155c113f9e89b3661cb4dea6d10/GUI/transforms.py) without requiring the use of the GUI
- In-depth examination of [Fourier Transforms for denoising orca calls](https://github.com/orcasound/acoustic-separation/blob/499be1959a553155c113f9e89b3661cb4dea6d10/Signal_analysis/Fourier_transforms_analysis.ipynb)
- In-depth examination of [Discrete Wavelet Transforms for denoising orca calls](https://github.com/orcasound/acoustic-separation/blob/499be1959a553155c113f9e89b3661cb4dea6d10/Signal_analysis/Discrete_wavelet_transforms.ipynb)
- [Google Drive](https://drive.google.com/drive/folders/1a-YaLSVSjOw7XEYRBfM-tKke5rTxhw14?usp=sharing) containing all the results mentioned in the above examinations
- [Blog article](https://www.orcasound.net/2022/08/01/how-to-write-your-first-blogpost-from-ambra/) about my GSoC experience
- [Presentation "Orca call analysis for acoustic separation"](https://docs.google.com/presentation/d/1Ui0kLKgqXg_PvhMLhR9wL6M1Ztb532Fn/edit?usp=sharing&rtpof=true&sd=true) in the workshop "Towards Predicting Whale Movement: A Workshop in Harnessing the Power of Underwater Hydrophone Data for Detecting Whales in an Era of Forecast Models, Machine Learning, Cluster-based Computing, and Citizen Science Engagement",  hosted by the Department of Fisheries and Oceans (Canada), Simon Fraser University, Dalhousie University and Carleton University
## What code is merged
The repository can be found [here](https://github.com/orcasound/acoustic-separation/tree/499be1959a553155c113f9e89b3661cb4dea6d10). Among all of the folders:
- GUI It contains the GUI code, a read.me file that explains how to execute it, and secondary functions that support the GUI.
- Signal processing
It includes the code that allows any developer to use pre-processing techniques without using the GUI, the script that runs the Fourier Analysis, and two notebooks that reflect the findings of the in-depth investigation of Fourier and Discrete wavelet Transforms.
- Data 
It contains all of the audio clips that have been analysed in the previous folders.
## What code isn't merged
The unmerged repository is available [here](https://github.com/TGAmbra/Gsoc_orcasound/tree/9549912100ae885936a0d2712812f5ec6af2629c).
It includes additional spectrogram denoising tests.
At the same time, we are developing a pipeline to pre-process and classify unlabeled data from the [Orcasound sandbox](https://s3.console.aws.amazon.com/s3/buckets/streaming-orcasound-net?prefix=rpi_orcasound_lab/hls/&region=us-west-2) using Spleeter.
## What is left to do
In the future, we may look at spectrogram denoising and Empirical Mode Decomposition for denoising.
In particular, we may continue with tests to determine the tempo of a boat in order to discern between boat and animal calls. In addition, we might continue our vibrato studies, discovering additional parallels between musical vibrato and orca calls.
Finally, we might investigate how Empirical Mode Decomposition works in denoising.
## Challenges
The ability to test potential solutions to an open problem was the first hurdle we encountered. We had no notion what amount of denoising we were looking for because we didn't have any ground truth data with just clean orca calls. It takes a lot of reading and experimentation to come up with feasible answers and next actions.
Second, I mistook a humpback grunt for the sound of a boat. I had never heard a humpback before, therefore I was surprised since it was an animal sound. Before an expert disclosed the reality, I spent the whole second month attempting to analyse regular patterns in humpback sounds, assuming it was a boat.
Finally, despite its obvious benefits, working remotely presented some challenges. The biggest challenge was the time difference.
At the Canadian workshop, I found myself presenting at half past midnight.
## Learnings
It was an honour to be given this opportunity to study and improve personally.
I learned more about orcas, humpback whales, and other species that live in the same habitat. I was also given the opportunity to work with an incredible team, which gave me lots of freedom to experiment and test my hypotheses. In addition, we had experts from various backgrounds who gave me fresh perspectives. This includes meeting Dr. Tom Denton about his bird studies and the HALLO project's machine learning team.
## Bibliography
[1] Kawade, A.N. and Shastri, R.K., 2016. Denoising techniques for underwater ambient noise. Int. J. Sci. Technol. Eng, 2(7), pp.150-154. Vancouver and Li, Y.X. and Wang, L., 2020 
