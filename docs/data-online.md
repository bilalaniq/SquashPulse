# Squash Analytics: Online Data, Repositories, Papers and Products

## What Is This File?

This file is a curated resource list for building squash video analytics, coaching, and refereeing systems. It is written for the SquashPulse project but can be used by anyone working on squash or court-sport computer vision.

It covers four types of resources:

1. Datasets you can download and train or evaluate on.
2. Open-source GitHub repositories you can study, fork, or reuse.
3. Academic research papers that explain methods and results.
4. Commercial products that show what exists in the market and what gaps remain.

Each entry explains what the resource is, what it is useful for, and where to find it.

## How to Use This File

- Start with the Datasets section if you need training or test data.
- Start with the GitHub Repositories section if you want working code to build on.
- Start with the Research Papers section if you want to understand methods and accuracy numbers.
- Start with the Commercial Products section if you want to understand the market, pricing, and feature expectations.

---

## Datasets

### Squash-Specific Datasets

#### SquashAI Datasets

- What it is: A set of CSV files and helper scripts from the SquashAI project.
- What is inside: Player bounding boxes (`pboxes.csv`), T-box keypoints (`tboxes.csv`), and player positions transposed into a court coordinate system of (-3.2, 3.2) by (-4.875, 4.875).
- What it is useful for: Training or evaluating player position models, T-position analysis, and court-coordinate mapping.
- Link: [GitHub: SquashAI-Data-Visualization](https://github.com/Psha0077/SquashAI-Data-Visualization)

#### Cross Court Analytics Dataset

- What it is: A collection of professional squash rally datasets with positional and shot data.
- What is inside: Shot-by-shot positional coordinates, rally sequences, player movement, and shot classifications.
- What it is useful for: Rally structure analysis, shot selection studies, and probabilistic decision-making research.
- Link: [GitHub: Cross-Court-Analytics](https://github.com/Psha0077/Cross-Court-Analytics)

#### CVBASE 06

- What it is: An academic dataset from the University of Ljubljana.
- What is inside: Squash videos in AVI format, annotations for individual player actions and group activity, and trajectories in both court and camera coordinate systems.
- What it is useful for: Action recognition, trajectory prediction, and player tracking benchmarks.
- Link: [CVBASE 06 Downloads](http://vision.fe.uni-lj.si/cvbase06/downloads.html)

#### LaTBT (Large-scale Tiny Ball Tracking)

- What it is: A multi-sport dataset that includes squash.
- What is inside: More than 300 video sequences and more than 223,000 annotations from 19 types of professional matches for tiny ball tracking.
- What it is useful for: Training and benchmarking ball tracking models that must handle small, fast objects.
- Link: [GitHub: TrackFormer](https://github.com/Gi-gigi/TrackFormer)

#### Squash Shot Distribution Dataset

- What it is: A dataset used in probabilistic analysis of squash shots.
- What is inside: Shot distributions across four court regions for professional and intermediate players.
- What it is useful for: Comparing skill levels, studying shot selection, and building statistical baselines.
- Link: [GitHub: SOP-SquashProbabilisticAnalysis](https://github.com/PrathameshAnwekar/SOP-SquashProbabilisticAnalysis)

#### Bowdoin Honors Project Dataset

- What it is: A dataset created for a Bowdoin College honors project.
- What is inside: Footage segmented by gender, skill level, and match phase, with player coordinates extracted using YOLO and TrackNet.
- What it is useful for: Studying gameplay patterns across demographics and match phases.
- Link: [Digital Collections: Bowdoin](https://digitalcollections.bowdoin.edu)

### Ball Tracking Datasets (Multi-Sport, Squash-Inclusive)

#### TrackNetV2 Benchmark

- What it is: The foundational dataset for tiny ball tracking.
- What is inside: Badminton, tennis, and table tennis footage with ball position labels.
- What it is useful for: Training a baseline ball tracker that can be adapted to squash.
- Link: [GitHub: TrackNetV2](https://github.com/Chieh-YuChang/TrackNetV2)

#### TrackNetV6 Unified Framework

- What it is: A unified framework for fast-moving tiny-ball tracking.
- What is inside: Validated on badminton, tennis, table tennis, and squash.
- What it is useful for: Understanding newer methods that handle blur and occlusion better than earlier TrackNet versions.
- Link: [ACM DL](https://dl.acm.org/doi/10.1145/3746264.3750080)

---

## GitHub Repositories

### Full-Stack Squash Analytics Platforms

#### SpunkyMartian/squash-vision

- What it is: An open-source player and ball tracking platform for PSA professional squash.
- What it is useful for: Seeing a complete working pipeline with a Streamlit dashboard.
- Key features: YOLO11 and BoT-SORT player tracking, TrackNetV3 ball tracking, homography-based court calibration, heat maps, T-position dominance, score OCR, and a Streamlit dashboard.
- Tech stack: Python, PyTorch, OpenCV, Streamlit.
- Link: [GitHub: squash-vision](https://github.com/SpunkyMartian/squash-vision)

#### adityakinifr/squashvid

- What it is: A hybrid computer vision and LLM squash video analyzer.
- What it is useful for: Learning how to combine tracking with LLM-generated coaching insights without expensive hardware.
- Key features: Rally segmentation, shot proxies for drive, crosscourt, volley drop, and boast, T-recovery metrics, LLM coaching insights, and a rally review scrubber UI.
- Tech stack: Python, OpenCV, optional OpenAI API.
- Link: [GitHub: squashvid](https://github.com/adityakinifr/squashvid)

#### grifffinptaylor/backwall-metrics

- What it is: A squash video analytics and scouting web app.
- What it is useful for: Studying how to present tracking results in a scouting report format.
- Key features: Player tracking, top-down court mapping, court heatmap, recovery-to-T time, manual shot scouting, and scouting reports.
- Tech stack: Python, Streamlit, OpenCV, Ultralytics YOLO.
- Link: [GitHub: backwall-metrics](https://github.com/grifffinptaylor/backwall-metrics)

#### Psha0077/SquashAI-Data-Visualization

- What it is: Dataset visualization and helper scripts for the SquashAI project.
- What it is useful for: Inspecting and loading SquashAI data quickly.
- Key features: Player bounding boxes, T-box keypoints, player positions in court coordinates, and data extraction scripts.
- Tech stack: Python.
- Link: [GitHub: SquashAI-Data-Visualization](https://github.com/Psha0077/SquashAI-Data-Visualization)

#### Psha0077/Cross-Court-Analytics

- What it is: Squash performance analytics exploring shot selection, rally structure, and T-domination.
- What it is useful for: Studying rally-level analytics and probabilistic decision-making.
- Key features: Professional rally datasets, hypothesis-driven analysis, and probabilistic decision-making insights.
- Tech stack: Python, Jupyter notebooks.
- Link: [GitHub: Cross-Court-Analytics](https://github.com/Psha0077/Cross-Court-Analytics)

### Ball Tracking and Shot Classification

#### JachymMracek/Deep-learning-squash-shots-classification

- What it is: A complete pipeline for squash ball detection, hit detection, and shot classification.
- What it is useful for: Understanding how to label squash shots and train a classifier end to end.
- Key features: Dataset creation scripts, YOLO ball detector training, TrackNet label generation, a ConvNeXt shot classifier for boast, cross, drive, and drop, and evaluation scripts.
- Tech stack: Python, PyTorch, YOLO, TrackNet, ConvNeXt.
- Link: [GitHub: Deep-learning-squash-shots-classification](https://github.com/JachymMracek/Deep-learning-squash-shots-classification)

#### JachymMracek/Bachelor-thesis-code

- What it is: Thesis code for deep learning-based classification of squash shots.
- What it is useful for: Finding annotation tooling, synthetic data generation, and hit detection logic.
- Key features: Frame extraction, manual annotation tool, synthetic data generation, TrackNetV1 and V5 integration, and a hit detection state machine.
- Tech stack: Python, PyTorch.
- Link: [GitHub: Bachelor-thesis-code](https://github.com/JachymMracek/Bachelor-thesis-code)

#### Sanjay1712KSK/IncedoSquashBallDetectionDocumentation

- What it is: Documentation for a computer-vision system tracking a 40mm squash ball.
- What it is useful for: Learning about real-world failure modes before you build your own ball tracker.
- Key features: TrackNetV1 baseline, and documented challenges on white courts and glass courts where lights are mistaken for the ball.
- Tech stack: Python, documentation site.
- Link: [GitHub: IncedoSquashBallDetectionDocumentation](https://github.com/Sanjay1712KSK/IncedoSquashBallDetectionDocumentation)

### Refereeing and Line-Calling

#### Somaan/Squash-Hawkeye

- What it is: An AI-powered line-calling system for squash built as an academic research project.
- What it is useful for: Understanding an audio-visual approach to line calls and the accuracy limits of a low-cost setup.
- Key features: Audio-visual detection using a smartphone and laptop, 82 percent accuracy on edge cases, millisecond-precision audio impact detection, dual-sensor validation, and implementation of the official rule that a ball on the line is out.
- Tech stack: Python, OpenCV, Java for audio.
- Link: [GitHub: Squash-Hawkeye](https://github.com/Somaan/Squash-Hawkeye)

#### mahmoud-yassin10/SquashVAR

- What it is: A single-camera, geometry-aware assistant referee for squash.
- What it is useful for: Studying a homography-based approach to line calls with confidence-scored decisions.
- Key features: YOLOv8 ball detection, BoT-SORT tracking, plane assignment for front wall, floor, and side walls, homography to court coordinates in centimeters, impact detection, and IN, OUT, or NO DECISION calls.
- Tech stack: Python, YOLOv8, OpenCV, Docker.
- Link: [GitHub: SquashVAR](https://github.com/mahmoud-yassin10/SquashVAR)

### Coaching and Pose Estimation

#### TonyGao286/ai-squash-coach

- What it is: A Streamlit app that analyzes squash footage with Gemini Vision.
- What it is useful for: Learning how to map player feet to court coordinates and measure T-recovery time.
- Key features: Pixel-to-court homography for a 6.4 by 9.75 meter court, player foot mapping, and T-recovery time measurement.
- Tech stack: Python, Streamlit, Gemini Vision.
- Link: [GitHub: ai-squash-coach](https://github.com/TonyGao286/ai-squash-coach)

#### ScripterMoussa/Squash-AI

- What it is: An AI-powered squash coaching platform.
- What it is useful for: Seeing how training plans and drills can be structured around analysis output.
- Key features: Personalized training plans, adaptive difficulty, a smart drill library, and mental game guidance.
- Link: [GitHub: Squash-AI](https://github.com/ScripterMoussa/Squash-AI)

#### neeyati-saini/squash-ai-showcase

- What it is: A squash AI coaching showcase.
- What it is useful for: Learning about ready-position timing and live grip coaching.
- Key features: Ready position timing, grip coaching through a live webcam, and motion forecasting.
- Link: [GitHub: squash-ai-showcase](https://github.com/neeyati-saini/squash-ai-showcase)

---

## Research Papers

### Core Squash Analytics Papers

#### SquashSight: A Single-Camera Deep Learning Pipeline for Automated Squash Match Analysis and Coaching Decision Support

- What it is: A 2026 peer-reviewed paper in MDPI Big Data and Cognitive Computing describing a full single-camera squash analysis pipeline.
- What it is useful for: Serving as the most detailed coaching-pipeline blueprint available. It explains how to go from raw video to coaching metrics.
- Key contributions: A nine-stage pipeline, YOLOv8m-pose player tracking with F1 0.973, dual-color ball tracking with precision 0.91 to 0.94, rally detection at 1.000, wall-hit and racket-hit detection with F1 0.978 and 0.992, coaching metrics across five domains, and roughly two times real-time speed on a consumer GPU.
- Link: [MDPI](https://www.mdpi.com/2504-2289/10/11/369)

#### Towards Highly Effective Moving Tiny Ball Tracking via Vision Transformer (TrackFormer)

- What it is: A 2024 paper in Advanced Intelligent Computing Technology and Applications from Springer.
- What it is useful for: Understanding a Vision Transformer approach to tiny ball tracking and the LaTBT dataset.
- Key contributions: A Vision Transformer architecture for tiny ball tracking, a Global Context Sampling Module, a Context Enhancement Module, and the LaTBT dataset with more than 300 sequences and 223,000 annotations.
- Link: [Springer](https://link.springer.com)

#### TrackNetV6: A Unified Framework for Lightweight and Robust Fast-Moving Tiny Ball Tracking

- What it is: A 2026 paper in the ACM International Conference on Multimedia Retrieval.
- What it is useful for: Learning about newer ball tracking methods that handle severe blur and short-term occlusion.
- Key contributions: A unified framework validated on badminton, tennis, table tennis, and squash, addressing severe blur and short-term occlusions with a proactive prediction strategy.
- Link: [ACM DL](https://dl.acm.org/doi/10.1145/3746264.3750080)

#### Probabilistic Analysis of Various Squash Shots and Skill Study of Different Levels of Squash Players and Teams

- What it is: A 2025 arXiv paper on shot distribution and skill levels.
- What it is useful for: Building statistical baselines for shot selection and comparing player levels.
- Key contributions: Region-wise shot distribution analysis across four regions, professional versus intermediate comparison, and shot success and failure counts.
- Link: [arXiv](https://arxiv.org)

#### A Computer Vision Driven Squash Players Tracking System

- What it is: A 2018 IEEE MELECON paper.
- What it is useful for: Understanding a low-cost prototype for real-time player tracking with a GoPro camera and bird's-eye perspective.
- Key contributions: Real-time player tracking, bird's-eye perspective recovery, and trajectory illustration.
- Link: [IEEE Xplore](https://ieeexplore.ieee.org)

#### A Low-Cost Real-Time Tracker of Live Sport Events

- What it is: An IEEE paper on real-time player tracking for squash singles.
- What it is useful for: Learning about automatic tracker initialization and bird's-eye view position recovery.
- Key contributions: Real-time player tracking, automatic tracker initialization, and bird's-eye view position recovery.
- Link: [IEEE Xplore](https://ieeexplore.ieee.org)

#### Measurement Error Associated with the SAGIT/Squash Computer Tracking Software

- What it is: A 2010 paper in Taylor and Francis.
- What it is useful for: Understanding accuracy limits of an older fixed single-camera tracking system.
- Key contributions: Accuracy evaluation of SAGIT/Squash, fixed single camera above the court, and manual tagging of shots.
- Link: [Taylor and Francis](https://www.tandfonline.com)

#### Enriching Practice Understanding for Leisure-Time Squash Players

- What it is: A 2026 IEEE VIS paper.
- What it is useful for: Learning how to present analysis to players using visual and auditory cues.
- Key contributions: Video-based visual and auditory cues, ball highlights, trajectory traces, shot indicators, and first-person squash practice videos.
- Link: [IEEE VIS](https://ieeevis.org)

#### Exploring the Effect of Core Tactics and Demographics on Squash Gameplay Patterns Using Computer Vision

- What it is: A Bowdoin Digital Collections paper.
- What it is useful for: Understanding how YOLO and TrackNet outputs can be turned into heatmaps and coverage stats.
- Key contributions: YOLO and TrackNet tracking, player coordinates, heatmaps, court coverage, and distance-over-time graphs.
- Link: [Bowdoin Digital Collections](https://digitalcollections.bowdoin.edu)

#### A Computer Vision Approach to Analyzing Player Movement

- What it is: A 2025 Princeton senior thesis.
- What it is useful for: Learning how to handle perspective distortion and manual court mapping.
- Key contributions: YOLOv8 and StrongSORT tracking, a manual court mapping interface, and perspective distortion correction.
- Link: [Princeton Senior Theses](https://theses.princeton.edu)

#### Audio-Based Performance Evaluation of Squash Players

- What it is: A 2018 PLOS ONE paper.
- What it is useful for: Understanding audio classification for racket, wall, floor, and glass impact, which is useful for refereeing.
- Key contributions: Audio classification for racket, wall, floor, and glass impact, and SMOTE for class balancing.
- Link: [PLOS ONE](https://journals.plos.org/plosone/)

### Related Racket Sports Papers (Methodology Transferable)

#### TrackNet: A Deep Learning Network for Tracking High-Speed and Tiny Objects in Sports Applications

- What it is: A 2019 IEEE AVSS paper.
- What it is useful for: Understanding the original ball tracking network that most later squash ball trackers are based on.
- Link: [IEEE Xplore](https://ieeexplore.ieee.org)

#### TrackNetV2: Efficient Shuttlecock Tracking Network

- What it is: A 2020 IEEE Pervasive AI paper.
- What it is useful for: Understanding an efficient tiny-object tracking variant.
- Link: [IEEE Xplore](https://ieeexplore.ieee.org)

#### A Computer Vision Driven Squash Players Tracking System (Tahan et al.)

- What it is: A 2018 IEEE MELECON paper.
- What it is useful for: Understanding player tracking methodology in squash.
- Link: [IEEE Xplore](https://ieeexplore.ieee.org)

---

## Commercial Products

### Performance Analytics and Rating Platforms

#### SquashLevels

- What it is: A global rating system from Levels Technologies in the UK, endorsed by World Squash and the PSA.
- What it is useful for: Understanding how ratings, behavioral modelling, and API integrations work in the squash market.
- Key features: Dynamic player ratings, real-time performance tracking, behavioral modelling, API integrations with tournament software, and launches in Germany, France, and PanAm regions.
- Link: [SquashLevels](https://squashlevels.com)

#### PlaySight

- What it is: A video and analytics platform for tennis, padel, pickleball, and squash.
- What it is useful for: Understanding what a commercial SmartCourt product looks like.
- Key features: Video replay and highlights, match statistics, live streaming, and SmartCourts technology.
- Link: [PlaySight](https://playsight.com)

#### SmartSquash AI

- What it is: An AI-driven squash performance analytics startup from Dallas, USA, listed as unfunded in 2024.
- What it is useful for: Understanding the feature set expected from a modern squash analytics product.
- Key features: Match footage analysis, heatmaps, spray charts, court coverage statistics, ball trajectory, and T-position dominance metrics.
- Link: [SmartSquash AI](https://smartsquash.ai)

#### Cross Court Analytics

- What it is: A squash performance analytics company and competitor to SmartSquash AI.
- What it is useful for: Comparing feature sets in the commercial squash analytics space.
- Link: [Cross Court Analytics](https://crosscourtanalytics.com)

#### Racketware

- What it is: A company making AI and IoT sensors for squash rackets.
- What it is useful for: Understanding sensor-based performance tracking, which is an alternative to camera-based tracking.
- Key features: Sensor-based performance tracking.
- Link: [Racketware](https://racketware.com)

#### BanyanBoard (SPAN)

- What it is: A cloud-based sports analysis platform from Bengaluru.
- What it is useful for: Understanding how real-time graphics and stream coverage enhancement are packaged for academies.
- Key features: Real-time graphics, stream coverage enhancement, and accessible analytics for academies.
- Link: [BanyanBoard](https://banyanboard.com)

### Coaching and Training Apps

#### Squash Ghosting Buddy

- What it is: An iOS app that acts as an AI-powered ghosting companion.
- What it is useful for: Understanding how on-device tracking and voice-guided drills are delivered to players.
- Key features: Real-time player tracking, automatic court detection, voice-guided shot calling, eight shot pattern selections, session history and analytics, on-device CoreML processing, and a free tier with a Pro subscription.
- Link: [App Store](https://apps.apple.com)

#### Squash Sense

- What it is: A connected training system from Portsmouth Abbey School that won a design award.
- What it is useful for: Understanding how racket sensors and body-pose visualization can be combined.
- Key features: A racket-mounted motion sensor, a courtside computing terminal, an HTML-based app, camera-based body-pose visualization, and IMU motion curves.
- Link: [Squash Sense Project](https://www.portsmouthabbey.org)

#### SportsReflector

- What it is: An AR-powered form correction app on iOS.
- What it is useful for: Understanding how live form correction and biomechanical screening are presented to users.
- Key features: Live form correction, biomechanical screening, and support for cricket and other sports. Squash is not explicitly listed, but the methodology is applicable.
- Link: [App Store](https://apps.apple.com)

### Professional Officiating Systems

#### Hawk-Eye

- What it is: A professional line-calling system used in elite squash.
- What it is useful for: Understanding the cost and capability baseline of professional officiating technology.
- Cost: Roughly USD 60,000 to USD 100,000 per court.
- Link: [Hawk-Eye Innovations](https://www.hawkeyeinnovations.com)

#### View 4D

- What it is: A professional multi-camera tracking system.
- What it is useful for: Understanding enterprise multi-camera tracking capabilities.
- Cost: Enterprise pricing, not publicly listed.
- Link: [View 4D](https://www.view4d.com)

---

## Additional Resources

### Open-Source Tools and Libraries

#### TrackNet (unofficial PyTorch)

- What it is: A PyTorch implementation of TrackNet for ball tracking.
- What it is useful for: Getting a working ball tracker without writing one from scratch.
- Link: [GitHub: yastrebksv/TrackNet](https://github.com/yastrebksv/TrackNet)

#### TrackNetV5 SDK

- What it is: The official TrackNetV5 implementation.
- What it is useful for: Using a newer TrackNet version in your pipeline.
- Link: [GitHub: codelancera-offical/TrackNetV5-SDK](https://github.com/codelancera-offical/TrackNetV5-SDK)

#### Ultralytics YOLO

- What it is: A widely used object detection library.
- What it is useful for: Detecting players and, in some setups, the ball.
- Link: [Ultralytics](https://github.com/ultralytics/ultralytics)

#### BoT-SORT

- What it is: A multi-object tracking algorithm.
- What it is useful for: Keeping stable player IDs across frames.
- Link: [GitHub: BoT-SORT](https://github.com/NirAharon/BoT-SORT)

#### OpenCV

- What it is: A computer vision library.
- What it is useful for: Homography, video processing, and frame extraction.
- Link: [OpenCV](https://opencv.org)

#### MediaPipe

- What it is: A pose estimation framework.
- What it is useful for: Optional body-pose analysis.
- Link: [MediaPipe](https://mediapipe.dev)

### Squash Governing Body Resources

#### World Squash Rules

- What it is: The official singles rules of squash.
- What it is useful for: Implementing correct rules in a refereeing module. The 2025 edition is the current reference.
- Link: [World Squash](https://www.worldsquash.sport)

#### World Squash Federation

- What it is: The official governing body of squash.
- What it is useful for: Finding official documents, rule updates, and event data.
- Link: [World Squash Federation](https://www.worldsquash.org)

### Related GitHub Topics

- [GitHub Topic: squash](https://github.com/topics/squash)
- [GitHub Topic: sports-analytics](https://github.com/topics/sports-analytics)
- [GitHub Topic: ball-tracking](https://github.com/topics/ball-tracking)

---

## Notes for Building SquashPulse

### Architecture Insights

- SquashSight provides the most comprehensive single-camera coaching pipeline blueprint, using a nine-stage DataFrame enrichment design.
- SquashVAR and Squash-Hawkeye demonstrate two different refereeing approaches: geometry-aware homography-based logic, and audio-visual fusion.
- squash-vision is the most feature-complete open-source platform with a working Streamlit dashboard.
- squashvid shows how to integrate LLM reasoning for coaching insights without expensive hardware.

### Common Technical Challenges Reported

1. Ball tracking on white and glass courts: TrackNetV1 trained on one match fails on white courts and mistakes lights for the ball on glass courts.
2. Synchronization: Multi-camera systems require precise timestamp correlation between audio and video.
3. Hardware constraints: Raspberry Pi performance was a limiting factor in Squash-Hawkeye, forcing a pivot to offline processing.
4. Small datasets: Most academic work relies on one to five videos, so generalization remains unproven.
5. 3D ground truth: Often missing in squash, which makes monocular 3D localization a research challenge.

### Cost Considerations

- Free components: All GitHub repositories listed are open-source under MIT or similar licenses. Datasets are publicly available for research.
- Paid dependencies in research papers: SquashSight uses Roboflow for court segmentation and the OpenAI API for the assistant. Both can be replaced with local alternatives.
- Commercial baseline: Professional line-calling systems cost roughly USD 60,000 to USD 100,000 per court, which shows the value gap for affordable amateur solutions.

---

Compiled for the SquashPulse project. Last updated: 2026.