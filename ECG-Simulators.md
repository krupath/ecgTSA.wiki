### 1.  ECGSYN 

**Description** 

ECGSYN generates a synthesized ECG signal with user-settable mean heart rate, number of beats, sampling frequency, waveform morphology (P, Q, R, S, and T timing, amplitude,and duration), standard deviation of the RR interval, and LF/HF ratio. The output is reproduces many features of the human ECG, including beat-to-beat variation in morphology and timing, respiratory sinus arrhythmia, QT dependence on heart rate, and R-peak amplitude modulation. 

**References**

Goldberger, A., Amaral, L., Glass, L., Hausdorff, J., Ivanov, P.  C., Mark, R., ... & Stanley, H. E. (2000). PhysioBank,  PhysioToolkit, and PhysioNet: Components of a new research resource for  complex physiologic signals. Circulation [Online]. 101 (23), pp.  e215–e220.

**Link** 

https://physionet.org/content/ecgsyn/1.0.0/

**Implementation** 

MATLAB, Octave, C, Java 



### 2. ECG waveform generator for Matlab/Octave

**Description**

ECGwaveGen generates a synthesized ECG signal with user-settable heart  rate, signal duration, sampling frequency, QRS amplitude and duration,  and T-wave amplitude; it uses QRSpulse to create premature beats  followed by compensatory pauses.

**Reference**

Ruha A, Sallinen S, Nissilä S. A real-time microprocessor QRS detector system with a 1-ms  timing accuracy for the measurement of ambulatory HRV. IEEE Trans Biomed Eng. 1997 Mar;44(3):159-67. doi: 10.1109/10.554762. PMID: 9216129.

**Con** 

The synthesized ECG is not intended to be highly realistic; the primary  application is for testing the fidelity of analog signal-processing  components of cardiac monitors and similar instruments, using an  ECG-like signal with well-defined characteristics.

**Link**

https://physionet.org/content/ecgwavegen/1.0.0/

**Implementation** 

MATLAB 


### 3. CVSim

**Description** 

CVSim is a lumped-parameter model of the human cardiovascular system  that has been developed and used for research and for teaching  quantitative physiology courses at MIT and Harvard Medical School since 1984.

**Reference**

T Heldt, R Mukkamala, GB Moody, and RG Mark. CVSim: An Open-Source Cardiovascular Simulator for Teaching and Research. Open Pacing, Electrophysiol & Ther J 3:45-54 (2010).

**Link** 

https://physionet.org/content/cvsim/1.0.0/

**Implementation** 

Java 

**GitHub**

https://github.com/MIT-LCP/cvsim



### 4. SimGANs : 

**Description** 
SimGANs is a Simulator-Based Generative Adversarial Networks for ECG Synthesis to improve deep ECG classification, enriched with additional knowledge from ECGSYN. 

**References** 
Golany, T., Radinsky, K., & Freedman, D. (2020, November). SimGANs: Simulator-Based Generative Adversarial Networks for ECG Synthesis to Improve Deep ECG Classification. In International Conference on Machine Learning (pp. 3597-3606). PMLR.

**Link**
https://arxiv.org/pdf/2006.15353v1.pdf

### 5. FECGSYN Toolbox 

**Description** 
The FECGSYN toolbox is a reference open-source platform for non-invasive foetal electrocardiography (NI-FECG) research. It facilitates realistic modelling of adult and fetal ECGs, provides algorithms for processing NI-FECG recordings & benchmarking algorithms for NI-FECG QRS detection and extraction of morphological features along with a large freely available database of simulated NI-FECG signals. 

**References** 
Behar J., Andreotti F., Zaunseder S., Li Q., Oster J. and Clifford G D., An ECG model for simulating maternal-foetal activity mixtures on abdominal ECG recordings. Physiol Meas 35, pp.1537-50, 2014.

Andreotti F., Behar J., Zaunseder S.,Oster J. and Clifford G D., An Open-Source Framework for Stress-Testing Non-Invasive Foetal ECG Extraction Algorithms. Physiol Meas 5, pp. 627-648, 2016.

**Link** 
http://www.fecgsyn.com/

**Implementation** 
MATLAB,Octave 

**GitHub** 
https://github.com/fernandoandreotti/fecgsyn 
