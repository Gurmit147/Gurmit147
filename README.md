<img src="./assets/vision.svg" width="100%" alt="Gurmit Singh — Computer vision and applied AI at Universiti Utara Malaysia">

<p align="center"><a href="#vision-projects">Vision projects</a> · <a href="#other-builds">Other builds</a> · <a href="https://www.linkedin.com/in/gurmit-singh-98b987201">LinkedIn</a> · <a href="mailto:gurmitgs147@gmail.com">Email</a></p>

I'm **Gurmit Singh A/L Gurnam Singh**, an Information Technology undergraduate at Universiti Utara Malaysia. I build computer vision models and the applications that put them in front of users. My favourite part is the handoff from a trained model to a working demo, where I can see which predictions hold up and which ones need another look.

## Vision projects

| Facial expression classification | Licence plate detection |
| :--- | :--- |
| **79.54% accuracy** on FER2013 PrivateTest | **0.854 mAP@0.5** for plate detection |
| I grouped FER2013 expression labels into two project classes, *Stress* and *Calm*, and trained a CNN on 48 × 48 grayscale images. The labels describe facial expressions and serve as a proxy for stress. | I trained a YOLO detector to locate licence plates in images. Its best F1 was **0.78**, balancing missed plates against incorrect detections. |
| TensorFlow · Keras · OpenCV · Flask | YOLO · Object detection |

### Inside the expression classifier

Four convolutional blocks expand from **32 to 256 channels**. Global average pooling feeds a dense layer and a two-class softmax. On PrivateTest, the model achieved **0.7831 precision**, **0.7632 recall** and **0.7730 F1**. I connected it to a Flask webcam demo with opt-in capture, prediction charts and CSV logging.

## Other builds

| Project | What I built |
| :--- | :--- |
| **Explainable résumé matching** | A RoBERTa named-entity recognition pipeline for résumés and job descriptions. My goal is to show which skills and qualifications support each match. |
| **StudySphere** | A learning platform where lecturers publish notes, quizzes and assignments and students submit work. It earned silver at IIMOS 2026. [Open StudySphere ↗](https://programming-front-end.vercel.app/) |
| **E-Koperasi** | A cooperative shop system combining TensorFlow price verification with inventory and purchase history. |
| **Heart Disease Expert System** | A team project that uses forward-chaining rules to explain how its inputs lead to a risk category. |

## My toolkit

**Vision and modelling**　Python · TensorFlow · Keras · PyTorch · OpenCV · scikit-learn  
**Applications**　Flask · React · Node.js · Express · Flutter · ASP.NET  
**Data**　NumPy · pandas · MongoDB · SQL Server · Firebase

## Beyond the model

At **Coherent Corp**, I built manufacturing software for equipment checklists, downtime tracking and temperature monitoring. At UUM, I co-founded **AIHackerDorm.UUM**, where students bring a problem to a weekly check-in and develop a working project together.

<details>
<summary><strong>Competitions and recognition</strong></summary>

- Silver Medal for StudySphere, IIMOS 2026
- First place, KL20 Penang Semiconductor Product Pitching
- Gold Award, iDRIVE at UTHM
- Bronze Award, iRISE at UiTM Kelantan
- Top 10 finalist, WorldSkills Malaysia Belia
- Best Project Award, Politeknik Seberang Perai

</details>

<details>
<summary><strong>Google developer community</strong></summary>

GDG on Campus member · Google Developer Program member · Google I/O ’23 attendee · Chrome DevTools User · Android Studio User

</details>
