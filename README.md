<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:141E30,100:243B55&height=220&section=header&text=Rutuja%20Jadhav&fontSize=45&fontAlignY=35&animation=fadeIn&fontColor=ffffff" />
</p>

<p align="center">
  <b>Data Science | Machine Learning | Deep Learning for Sequential Data</b><br>
  Published in JETIR: CNN-BiLSTM with Dual Attention for ECG Classification<br>
  Open to Data Science / ML roles
</p>

---

### Where I'm coming from

I studied mathematics because I wanted to understand *why* things work, not just how to use them. That instinct followed me into data science: I don't just fit a model and report the accuracy, I want to know where it breaks, and I say so.

That mindset is basically the whole story behind my ECG project below.

- Final-year **MSc Data Science** at Symbiosis Skills and Professional University, Pune graduating August 2026
- BSc Mathematics (SPPU) underneath all of it, still doing a lot of the quiet work
- Published a multi-scale **CNN-BiLSTM with dual attention** framework for 5-class ECG arrhythmia classification, evaluated the hard way (inter-patient, AAMI standard)
- Reach me: **[LinkedIn](https://linkedin.com/in/rutuja-jadhav-592388321)**

---

### What I actually build with

<p align="center">
<img src="https://skillicons.dev/icons?i=python,sklearn,tensorflow,pytorch,git,github" />
<br>
<img src="https://skillicons.dev/icons?i=sql,vscode,anaconda,powerbi" />
</p>

---

### The project I'm proudest of

#### ECG Arrhythmia Classification — Multi-Scale CNN-BiLSTM with Dual Attention

Most published ECG classifiers report great numbers because they're evaluated the easy way the same patient's heartbeats leak between training and test. I built this one under the inter-patient paradigm instead (DS1/DS2 split on MIT-BIH), the harder, more clinically honest standard that most work quietly avoids. Then I validated it on a completely unseen dataset (INCART) because a model that only works on data it's already seen isn't actually useful.

- EMD-based feature extraction + MRMR selection, with S-class targeted SMOTE to fight severe class imbalance
- Stacking ensemble reaches **94.08% accuracy, Macro-F1 0.7611** on MIT-BIH the best result across CNN, BiLSTM, and CNN-BiLSTM with dual attention, combined
-
