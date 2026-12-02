---
title: "Vibro-Sense: Robust Vibration-based Impulse Response Localization and Trajectory Tracking for Robotic Hands"
collection: publications
permalink: /publication/vibrosense
excerpt: 'Topics: Tactile Sensing, Vibro-Acoustic Sensing, Contact Localization, Deep Learning.'
date: 2026-11-28
venue: 'Robotics and Autonomous Systems'
paperurl: 'https://www.sciencedirect.com/science/article/pii/S0921889026005439'
pub_type: 'full_paper'
venue_short: 'RAS 2027'
code: 'https://github.com/wzaielamri/vibrosense'
dataset: 'https://huggingface.co/datasets/wzaielamri/vibrosense'
pdf: '/assets/paper_files/vibrosense_zaielamri.pdf'
arxiv: 'https://arxiv.org/abs/2601.20555'
open_access: 'CC BY 4.0'
topics: ['Tactile Sensing', 'Vibro-Acoustic Sensing', 'Contact Localization', 'Deep Learning']
header:
  teaser: 'teasers/vibrosense.jpg'
citation: '<b>Wadhah Zai El Amri</b>, Nicolás Navarro-Guerrero (2027). &quot;Vibro-Sense: Robust vibration-based impulse response localization and trajectory tracking for robotic hands.&quot; <i>Robotics and Autonomous Systems</i>, 208, Article 105871. https://doi.org/10.1016/j.robot.2026.105871'
---

## Abstract

Rich contact perception is crucial for robotic manipulation, yet traditional tactile skins remain expensive and complex to integrate. This paper presents a scalable alternative: high-accuracy whole-hand touch localization via vibro-acoustic sensing. By equipping a robotic hand with seven low-cost piezoelectric microphones and leveraging an Audio Spectrogram Transformer, we decode the vibrational signatures generated during physical interaction. Extensive evaluation across stationary and dynamic tasks reveals an average localization error below 5 mm in static conditions. Furthermore, our analysis highlights the distinct influence of material properties: stiff materials (e.g., metal) excel in impulse response localization due to sharp, high-bandwidth responses, whereas textured materials (e.g., wood) provide superior friction-based features for trajectory tracking. The system demonstrates robustness to the robot's own motion, maintaining effective tracking even during active operation. Trained with additional no-contact recordings of the moving hand, the model further distinguishes external contacts from internal motor and structural vibrations, reaching a detection accuracy of 99.0% with a false-positive rate of 0.2%. Our focus is on contact perception, enabling a robot to sense interactions with its surroundings. Our primary contribution is demonstrating that complex physical contact dynamics can be effectively decoded from simple vibrational signals, offering a viable pathway to widespread, affordable contact perception in robotics. To accelerate research, we provide our full datasets, models, and experimental setups as open-source resources.

## Experimental Setup

The following image illustrates our experimental setup, showcasing the robotic hand equipped with piezoelectric microphones used for the first task (impulse response localization):

<p align="center">
    <img src="/assets/images/vibrosense/experiment_setup.jpeg" width="960" height="869" alt="Robotic hand instrumented with seven piezoelectric microphones" />
</p>

## Demonstration Video

Impulse localisation. The network predicts the contact location on the hand from the vibro-acoustic signal. Here the hand is stationary but its motor is running, so the prediction is made under continuous environmental noise.

<p align="center">
  <video src="/assets/images/vibrosense/localisation.mp4" width="320" style="max-width:100%;height:auto" autoplay loop muted playsinline controls></video>
</p>

Trajectory tracking under motion. Two heads run together: a contact head detects contact vs. no-contact, and a position head tracks the (X, Y) location of the moving contact point. This runs while the hand itself is in motion.

<p align="center">
  <video src="/assets/images/vibrosense/trajectory_target.mp4" width="320" style="max-width:100%;height:auto" autoplay loop muted playsinline controls></video>
</p>

Data collection. The automated procedure used to record the trajectory-tracking dataset.

<p align="center">
  <video src="/assets/images/vibrosense/video.mp4" width="960" style="max-width:100%;height:auto" autoplay loop muted playsinline controls></video>
</p>

## Resources

<ul class="resources">
  <li><a href="https://github.com/wzaielamri/vibrosense"><i class="fab fa-github" aria-hidden="true"></i> Code</a> Our code is available on GitHub, including data processing scripts, model training code, and evaluation pipelines.</li>
  <li><a href="https://huggingface.co/datasets/wzaielamri/vibrosense"><i class="fas fa-database" aria-hidden="true"></i> Dataset</a> Our dataset is available on Hugging Face, along with detailed documentation.</li>
</ul>

## Citation

{% raw %}
```bibtex
@article{ZaiElAmri2027VibroSense,
  author        = {{Zai El Amri}, Wadhah and {Navarro-Guerrero}, Nicol{\'a}s},
  title         = {{Vibro-Sense}: Robust vibration-based impulse response localization and trajectory tracking for robotic hands},
  journal       = {Robotics and Autonomous Systems},
  volume        = {208},
  pages         = {105871},
  year          = {2027},
  publisher     = {Elsevier},
  doi           = {10.1016/j.robot.2026.105871},
  eprint        = {2601.20555},
  archivePrefix = {arXiv},
  primaryClass  = {cs.RO},
}
```
{% endraw %}