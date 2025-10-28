# Human Activity Recognition

This repository is a review of outcomes from my fellowship conducted at [Carnegie Mellon University](https://www.cmu.edu) (CMU).

## 🧭 Overview

The work focuses on **computational modeling**, **experimental validation**, and **biomechanical analysis** of data collected from patients with ACL (ligament fracture) injuries. Sensors are worn by patients recovering from ACL injuries during their daily rehabilitation activities.

I developed **artificial intelligence** models that could be used for qualitatively improving patient rehabilitation process through faster and accurate diagnosis.

## 🎓 Fellowship Details
- **Lab**: [Musculoskeletal Biomechanics Lab](https://meche.engineering.cmu.edu/faculty/halilaj-musculoskeletal-biomechanics-lab.html)
- **Advisor**: [Prof. Eni Halilaj](https://meche.engineering.cmu.edu/directory/bios/halilaj-eni.html)
- **Duration**: Jun – Aug 2022
- **Funding**: Graduate Research Fellowship Program, [Dept. of Mechanical Engineering](https://meche.engineering.cmu.edu/), CMU

## 🎯 Research Goals
- Build and deploy AI models to classify human gait — such as walking, running, sprinting, or sleeping — using data from wearable sensors.
- Investigate gait patterns under various conditions (e.g. whether a patient's jumping pattern coincides with increased risk of injury).

## 🗂️ Datasets
- **SimTk** - Data collected in lab environment showing healthy gait characteristics and no noise
- **ACLR** - Data collected from patients that deviates away from ideal gait characteristics and has noise
>Datasets were made available through university access for the duration of the fellowship

## 🔬 The Actual Research (aka *"How I kept convincing the Graduate Committee to keep funding me"* 😇)

### Data Visualisation

"You should know what you are dealing with, *before* you actually start dealing with it" (a saying I just created)

Jokes apart, it is true. I probably spent **majority** of my time understanding (and cleaning and re-cleaning) the data that was provided (jump [here](#data-driven-analytics) for more info.). I trained a separate classifier for each activity of interest (walking, running, jumping, and so on) instead of a single model covering all activities. This approach allows each classifier to devote its capacity to learning subtle, activity-specific patterns and therefore yields higher accuracy on novel data (jump to [here](#visualising-neural-network) for more info.).

<figure style="text-align: center;">
  <img src="images\data_compare.png" alt="data_compare">
    <figcaption style="text-align: center;">
        Figure 1: Comparison between laboratory (SimTk) and actual (ACLR) data.
    </figcaption>
</figure>

Having an overview at hand of your data also helps in fine tuning the classifier to attain high generalisability. As illustrated in Fig. 2, individual completion times vary widely (one subject may finish a walk in 25 minutes, another in 5 minutes). Therefore, the classifier must be trained to focus on activity-specific patterns relevant to the research objective and ignore unnecessary information.

<figure style="text-align: center;">
  <img src="images\patient_hist.png" alt="patient_hist">
    <figcaption style="text-align: center;">
        Figure 2: Insight into walking behaviour of a healthy patient (tagged with anonymised identifier HS006).
    </figcaption>
</figure>

---

### Model Architecture Design

Based on the literature review and since the data was time-series, my first intuition was to use LSTM based NN, which however turned out to plateau during training i.e. got stuck at local optima. I implemented sliding-window based binary classifiers in `PyTorch` - which are essentially 1D Convolutional Neural Networks (CNNs) - and with some modifications (see [here](#Final_Presentation.pdf) for details) achieved convergence by the 50<sup>th</sup> epoch.

<figure style="text-align: center;">
  <img src="images\neural_net.png" alt="neural_net">
    <figcaption style="text-align: center;">
        Figure 3: Backbone used in the most accurate neural network (NN) model.
    </figcaption>
</figure>

---

### Machine Learning Model Results

<figure style="text-align: center;">
  <img src="images\walk_nowalk.png" alt="walk_nowalk">
    <figcaption style="text-align: center;">
        Figure 4: Results from sliding-window type binary classifier based on backbone shown in Fig. 1.
    </figcaption>
</figure>

The figures above show that the CNN-based models were already delivering strong performance, even before any hyperparameter tuning. Their output was a binary string like `00000111100011000001111111111110`, optimized for ultra-low latency during edge inference. In this string, each character represents a 250-frame window:  
- `0` indicates `No Walking`  
- `1` indicates `Walking`  

Each window is non-overlapping, making the output distinct, efficient, and easy to interpret.

---

### Visualising Neural Network

There are several techniques that help us visualize what’s happening inside a neural network—often considered a “black box.”

Since I had used CNN as backbone in my architectures; I extracted the individual filters (1D) from the best performing model for 'Walking vs No Walking' binary classification using `PyTorch` and convolved each filter with a representative input from a healthy subject (left) and a representative input from a patient (right); the results are shown in Fig. 5.

This filter clearly learned to isolate the gait signature of walking in both healthy and patient signals. Intuitively, it responds to sharp, well-defined transitions in healthy data and to blunter but similarly shaped transitions in patient data.

<figure style="text-align: center;">
  <img src="images\walking_filter.png" alt="walking_filter">
    <figcaption style="text-align: center;">
        Figure 5: Filter response to an example healthy signal (left) and patient signal (right), showing a filter that isolates the walking gait pattern; sharp edges in healthy data and blunter but similar-shaped edges in patient data are emphasized.
    </figcaption>
</figure>

---

### Data Driven Analytics

A key trend in Deep Learning today is data-driven optimization. **NNs are only as effective as the quality of the data they’re trained on** — poor data leads to poor results.

To avoid this “garbage-in, garbage-out” scenario, I used the `seaborn` package to perform correlation analysis. In data analytics, correlation functions help identify signals that behave similarly. When two signals have a high absolute correlation value (denoted by ρ), it means they carry similar information, even if they differ slightly in timing, intensity, or direction.

<figure style="text-align: center;">
  <img src="images\correlation_kendall.png" alt="correlation_kendall">
    <figcaption style="text-align: center;">
        Figure 6: A correlation map generated from the train data to help quantify redundancy in gait features.
    </figcaption>
</figure>

As depicted in Fig. 6, the signals (variables) coded dark red in the correlation matrix were almost the same but inverted. Likewise, those coded dark blue were same but differed in amplitude. Or they had a phase shift in either cases. But when fed together, they didn't help the NN learn more meaningful information; rather wasted time, energy and in some cases *introduced confusion* to the NN. These similar signals were flagged redundant and were removed before re-training the NN to make learning more efficient.

<p style="text-align: center;"><b>The final versions achieved >98% accuracy on unseen test data.</b></p>

---

## 📚 Reports
Click on [Fellowship Final Presentation](docs/Final_Presentation.pdf)

## 📬 Contact
For questions or inquiries:

**Email**: neeldjoshi@gmail.com