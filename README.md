<p align="center">
  <img src="./header.svg" width="100%" alt="Anjali Patel — applied machine learning researcher and engineer working in computer vision, speech, and language models">
</p>

<p align="center">
  <a href="https://portfolio-anjalii-patel.vercel.app/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/anjalipatel45/">LinkedIn</a> ·
  <a href="https://scholar.google.com/citations?user=64KNuf4AAAAJ&amp;hl=en">Google Scholar</a> ·
  <a href="mailto:anjalijpatel.45@gmail.com">Email</a>
</p>

I’m a **Project Associate-I at Pandit Deendayal Energy University (PDEU)**. On an ISRO RESPOND project with the Space Applications Centre in Ahmedabad, I study how to match lunar optical images with elevation maps. My current work asks whether an optical image can retrieve the correct Chandrayaan-2 terrain patch among its five highest-ranked candidates.

Previously, at **Artem Health Tech**, I built streaming speech recognition for healthcare consultations and a pipeline that turned consultation transcripts into nine-field clinical records.

## Selected work

**Computer vision · Sentinel-2 change detection**  
I compared classical image differencing with an early-fusion U-Net on held-out OSCD scenes. Across three training seeds, the U-Net averaged **0.337 pooled change-class IoU**, compared with **0.200** for change vector analysis.  
[Repository](https://github.com/Anjalii-Patel/satellite-change-detection) · [Benchmark CSVs](https://github.com/Anjalii-Patel/satellite-change-detection/tree/main/results/metrics)

**Speech · Speaker diarization and ASR**  
I tested how voice activity detection affects who gets credited with each spoken turn. On constructed two-speaker cases with a known speaker count and 12 dB signal-to-noise ratio, switching from energy-based VAD to Silero VAD reduced mean diarization error from **55.32% to 1.18%** with the same ECAPA-TDNN embeddings and a 0.25-second scoring collar.  
[Repository](https://github.com/Anjalii-Patel/speaker-diarization-asr-toolkit) · [Benchmark matrix](https://github.com/Anjalii-Patel/speaker-diarization-asr-toolkit/blob/main/results/benchmark_matrix.json)

**Language models · Clinical field extraction with FLAN-T5**  
I fine-tuned FLAN-T5 to extract structured fields from synthetic consultations. A split audit showed that all **125 distinct test dialogues** also appeared in training under different questions. In a separate FLAN-T5-small compression experiment, dynamic INT8 reduced checkpoint size by **58.9%**, while CPU latency rose from **116 to 194 ms per sample**.  
[Repository and split audit](https://github.com/Anjalii-Patel/clinical-flan-t5-finetuning-distillation) · [Saved predictions](https://github.com/Anjalii-Patel/clinical-flan-t5-finetuning-distillation/blob/main/results/evaluation_results_sft_50.json)

## Research paper

**Cross-Modal Registration of Lunar DEM and Optical Imagery: A Benchmark Study of Classical and Learning-Based Methods**  
**A. Patel**, K. Suresh, K. V. Iyer, Amitabh, S. Satapathy, A. Changela, G. Thakur, R. Vyas  
First author and presenter · IEEE InGARSS 2026 · Hyderabad, Dec 2026  
[Lunar registration case study](https://portfolio-anjalii-patel.vercel.app/projects/lunar-image-registration)
