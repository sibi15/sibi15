<a href="https://sibi-karthik-portfolio.vercel.app/">
  <img align="right" height="28" src="https://img.shields.io/badge/-sibi--karthik--portfolio.vercel.app-0b3d2e?style=flat-square&logo=vercel&logoColor=white&labelColor=0b3d2e"/>
</a>

### Hi, I'm Sibi <kbd>MSc DS & AI · TU/e</kbd> <kbd>Thesis · ASML Research</kbd> <kbd>ex-ASML · Tech United</kbd> <kbd>UEFA C coach</kbd>

---

<table border="0">
<tr>
<td width="60%" valign="top">

I'm a **data scientist and machine learning engineer** in Eindhoven, finishing an MSc in Data Science & AI at **TU/e**. My thesis at **ASML Research** asks how image-to-image models degrade when they get less measurement input, and whether that degradation is predictable.

I like the whole path from raw data to a model people use: cleaning and analysing it, testing ideas statistically, then building and deploying. Most of that has been **computer vision**: satellite imagery, medical scans, insurance photos, and contributions to the perception and strategy software for **Tech United's** humanoid football robots.

The other half of me is **football**. I hold a UEFA C licence, coached a student team in Eindhoven through the first half of a promotion campaign, and built **TactiTrack** to track players from match video. Football analytics is where the two halves meet.

</td>
<td width="40%" valign="top">

```yaml
based_in:    Eindhoven, NL
studying:    MSc Data Science & AI @ TU/e (to Aug 2027)
thesis:      ASML Research
previously:  ASML · Tech United Eindhoven
focus:       computer vision · ML · football data
hackathon:   3rd place, JADS geospatial 2026
coaching:    UEFA C (English FA Level 2)
certs:       NVIDIA NCA-GENL · AWS CCP
languages:   English · Tamil · Spanish · Dutch
```

[![Portfolio](https://img.shields.io/badge/Portfolio-0b3d2e?style=for-the-badge&logo=vercel&logoColor=white)](https://sibi-karthik-portfolio.vercel.app/) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sibi-karthik-c-v/) [![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sibikarthik1@gmail.com)

</td>
</tr>
</table>

---

## <samp>// timeline</samp>

```text
2026 ●─── 🔬 MSc thesis · ASML Research: degradation of image-to-image models
     │   💼 Software Development Intern · ASML, Veldhoven (Mar to Aug)
     │   🥉 3rd place · HERE Technologies & DS Connect geospatial hackathon, JADS
     │   📄 Paper: is hedging in LLMs mediated by a single direction? (TU/e)
     │
2025 ●─── 🇳🇱 MSc Data Science & AI · TU Eindhoven
     │   🤖 Software Engineer, Strategy & Vision · Tech United Eindhoven
     │   ⚽ P4 Head Coach · E.S.V.V. Pusphaira, Eindhoven
     │   🎓 B.Tech Computer Science and Engineering · VIT Vellore (CGPA 8.81/10)
     │   🧾 Deep Learning Developer Intern · Civilytix, Vellore (LLMs and LangChain for tender management)
     │
2024 ●─── 💻 Data Science & ML Intern · Common Sense Software Solutions
     │   ✍️  Sports analytics writer · Samford University (published EFL analysis)
     │   📊 Football performance analyst · StepOut
     │   🏆 Player and assistant coach · VIT, Chief Minister's Trophy final
     │
2021 ●─── 🎓 B.Tech CSE begins · VIT Vellore
```

---

## <samp>// featured work</samp>

<table>
<tr>
<td width="50%" valign="top">

#### ⚽ TactiTrack
**`0.9 m map error · 40 tests · CI · Docker`** · [repo →](https://github.com/sibi15/TactiTrack) · [results →](https://huggingface.co/spaces/sibi15/TactiTrack)

Football analytics from broadcast video, packaged as a tested Python CLI: a fine-tuned YOLO detector tracks players and the ball, jersey colours split the teams, and possession, speed and distance are computed per player. My top-down tactical map follows the camera with frame-to-frame homographies and calibrates the pitch from its markings (0.9 m average error, against up to 33 m before), and a second high-resolution pass finds the ball in 64% of frames instead of 30%. Detection and tracking extend [Abdullah Tarek's](https://github.com/abdullahtarek) open-source pipeline.

`YOLO` `OpenCV` `Homography` `pytest` `Docker` `GitHub Actions`

</td>
<td width="50%" valign="top">

#### 🧠 Sitting on the Fence: Hedging in LLMs
**`Paper in preparation · team of 5`** · [repo →](https://github.com/sibi15/hedge-direction)

Is hedging ("it depends…") mediated by a single direction in a language model's residual stream? Ablating it turns 89–100% of hedged answers direct across seven open models (Qwen2.5 1.5B to 32B, Mistral-7B, Gemma-2-9B), against 5–17% for random directions. Began as a TU/e course project and is now being prepared for a conference submission; I ran the model training and experiments.

`PyTorch` `Interpretability` `Activation steering`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🗺️ One Way or Another
**`Hackathon 3rd prize · 92.7% direction accuracy`** · [repo →](https://github.com/danushkumar-v/one-way-or-another) · [deck →](https://danushkumar-v.github.io/one-way-or-another/)

Fills in a blanked-out city road map from street-level photos: one-way direction, turn restrictions and truck limits for 18,040 hidden links, using a two-stage LightGBM model and a flow-consistency MILP solver.

`LightGBM` `MILP` `OpenStreetMap` `Mapillary`

</td>
<td width="50%" valign="top">

#### 🛰️ Oil Spill Detection
**`Capstone · U-Net F1 0.92 on SAR`** · [repo →](https://github.com/sibi15/oil-spill-detection) · [live demo →](https://oil-spill-frontend.vercel.app)

Pixel-level segmentation of oil spills in SAR and infrared satellite imagery. I built the U-Net, DeepLabv3 and CNN models, the React front end, and the Flask API and deployment.

`U-Net` `DeepLabv3` `TensorFlow` `Flask` `React`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🚗 Vehicle Damage Detection
**`Internship · 93.7% accuracy`** · [repo →](https://github.com/sibi15/vehicle-damage-detection)

A CNN classifier for insurance-claim photos, trained on 10,000+ images, with a reworked OpenCV preprocessing pipeline for automated claims processing.

`TensorFlow` `Keras` `OpenCV`

</td>
<td width="50%" valign="top">

#### 🩻 Cloud Health Diagnostics
**`University project · best model 83.8%`** · [repo →](https://github.com/sibi15/cloud-health-diagnostics)

Two-stage medical imaging pipeline: a first model identifies the scan type (X-ray, MRI or CT), then a type-specific CNN gives a preliminary diagnosis, deployed on AWS SageMaker.

`ResNet` `DenseNet` `VGG` `AWS SageMaker`

</td>
</tr>
</table>

<details>
<summary><b>More projects</b></summary>
<br/>

| Project | What it is |
|---|---|
| [Travelling Tournament Problem](https://github.com/sibi15/traveling-tournament-problem) | Sports scheduling at TU/e: my genetic algorithm solves every NL4 to NL10 benchmark in under 3 seconds, against exact CP-SAT |
| [Global Insights Dashboard](https://github.com/danushkumar-v/cia-world-factbook-dashboard) | Linked Dash and Plotly views of 78 CIA World Factbook indicators for 259 countries (TU/e, team of four), [live on Render](https://cia-world-factbook-dashboard.onrender.com/) |
| [xG Match Outcome Prediction](https://github.com/sibi15/xG-match-outcome-prediction) | Simulates 10,000 games from per-shot xG to estimate win, draw and loss probabilities |
| [EFL 2023/24 Prediction](https://github.com/sibi15/efl-2023-24-prediction) | Pythagorean Expectation model for the Championship, [published by Samford University](https://www.samford.edu/sports-analytics/fans/2024/How-reliable-is-Pythagorean-Expectation-to-predict-the-result-of-the-202324-EFL-Soccer-Championship) |
| [EPL 2020/21 Season Analysis](https://github.com/sibi15/epl-2020-21-season-analysis) | Team performance, player statistics and match outcome trends |
| [Telegram Joke Bot](https://github.com/sibi15/telegram-joke-bot) | A chatbot built with LangChain and Groq-hosted LLMs |
| [Netflix Clone](https://github.com/sibi15/netflix-clone) | Responsive front-end replica of Netflix's homepage, [live on Vercel](https://netflix-clone-five-dun.vercel.app/) |

</details>

---

## <samp>// toolbox</samp>

**Data & ML**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)

**Deep learning & vision**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square) ![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

**Engineering & deployment**<br/>
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white) ![AWS SageMaker](https://img.shields.io/badge/AWS%20SageMaker-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**Analytics**<br/>
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white) ![Spotfire](https://img.shields.io/badge/Spotfire-1F4E79?style=flat-square)

---

<sub>Open to data science and ML engineering roles, research collaborations and football analytics work. More on my <a href="https://sibi-karthik-portfolio.vercel.app/">portfolio</a>.</sub>
