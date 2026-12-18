---
layout: page
permalink: /projects/
title: Projects
description: Research and engineering projects, mostly computer vision and autonomy for Unmanned Aerial Systems.
nav: true
nav_order: 5
---
<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/voice_uas.jpg" alt="Voice-Controlled UAS with a Fine-Tuned Small Language Model" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>Voice-Controlled UAS with a Fine-Tuned Small Language Model</h3>
        <span class="timeline">2025 - 2026</span>
        </div>
        <p>An offline voice interface for a custom Pixhawk quadcopter. Spoken commands are turned into MAVLink flight instructions by a QLoRA fine-tuned Qwen2.5-1.5B model, with a dual-layer rejection stage and flight-state safety checks. Built a 5,450-command dataset, benchmarked five small language models, and quantized the winner to run on the aircraft.</p>
        <a href="https://digitalcommons.kennesaw.edu/asi/2026/proceedings/2/"><button>Paper (ASI 2026)</button></a>
    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/building_thermal.jpg" alt="Aerial Thermal Anomaly Localization on Building Envelopes" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>Aerial Thermal Anomaly Localization on Building Envelopes</h3>
        <span class="timeline">2026</span>
        </div>
        <p>A UAS perception pipeline for a Skydio X10 that registers RGB and thermal imagery, segments the building with open-vocabulary models, and ranks warm and cold spots on the envelope by isothermal clustering, as a first step toward drone-based energy audits.</p>

    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/pv_inspection.jpg" alt="UAV-Based Solar Panel Inspection and Fault Diagnosis" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>UAV-Based Solar Panel Inspection and Fault Diagnosis</h3>
        <span class="timeline">2026</span>
        </div>
        <p>A two-stage RGB-thermal workflow: a YOLOv11 segmentation model localizes photovoltaic modules (mAP@0.5 of 0.99 on 2,861 aerial images), then radiometric analysis inside each module flags hot spots following IEC TS 62446-3. Constraining thermal analysis to the segmented modules cut background false alarms by 94%.</p>

    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/plate_recognition.jpg" alt="Aerial License-Plate Recognition for Parking-Lot Vehicle Search" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>Aerial License-Plate Recognition for Parking-Lot Vehicle Search</h3>
        <span class="timeline">2026</span>
        </div>
        <p>A drone flies a zig-zag coverage path over a parking lot, tracks every vehicle (YOLOv8 + ByteTrack), reads plates with YOLO11 and PaddleOCR, votes across frames to fix character confusions, infers the issuing state from the plate text, and raises an alert on watchlist matches.</p>

    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/fod_detection.jpg" alt="DualFOD: Foreign Object Debris Detection on Runways" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>DualFOD: Foreign Object Debris Detection on Runways</h3>
        <span class="timeline">2025 - 2026</span>
        </div>
        <p>A dual-modality framework that fuses a YOLO12 RGB detector with an unsupervised thermal anomaly branch to find debris on runway surfaces from a UAS. Validated at the Cobb County Sport Aviation Complex, where the thermal branch recovers debris the RGB detector misses at higher altitudes. This is also my PhD thesis topic.</p>
        <a href="https://www.mdpi.com/2504-446X/10/3/225"><button>Paper (Drones)</button></a>
        <a href="https://arc.aiaa.org/doi/10.2514/6.2026-4204"><button>Paper (AIAA)</button></a>
    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/head_temperature.jpg" alt="Thermal Head Temperature Estimation for Search and Rescue" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>Thermal Head Temperature Estimation for Search and Rescue</h3>
        <span class="timeline">2025 - 2026</span>
        </div>
        <p>Detects people in aerial thermal imagery and estimates head surface temperature from radiometric data, comparing segmentation-based and pose-assisted head localization. Aimed at flagging fever or hypothermia from the air during search-and-rescue missions.</p>
        <a href="https://www.mdpi.com/2504-446X/10/4/295"><button>Paper (Drones)</button></a>
        <a href="https://arc.aiaa.org/doi/10.2514/6.2026-4785"><button>Paper (AIAA)</button></a>
    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/human_condition.jpg" alt="Thermal Human Condition Detection from UAS" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>Thermal Human Condition Detection from UAS</h3>
        <span class="timeline">2025 - 2026</span>
        </div>
        <p>A two-stage, privacy-preserving system on a Skydio X10: a YOLOv12n thermal person detector followed by pose-based analysis that tells upright (conscious) from fallen (possibly unconscious) people in a live thermal stream.</p>
        <a href="https://arc.aiaa.org/doi/10.2514/6.2026-4752"><button>Paper (AIAA)</button></a>
        <a href="https://peer.asee.org/human-condition-monitoring-using-unmanned-aerial-system-uas"><button>Paper (ASEE)</button></a>
    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/vehicle_detection.jpg" alt="Real-Time Vehicle Detection and Counting from UAS" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>Real-Time Vehicle Detection and Counting from UAS</h3>
        <span class="timeline">2025 - 2026</span>
        </div>
        <p>YOLOv12 fine-tuned on VisDrone to detect and count vehicles from aerial video in real time, across altitudes, lighting conditions, and dense parking-lot scenes, for traffic analytics.</p>
        <a href="https://arc.aiaa.org/doi/10.2514/6.2026-4753"><button>Paper (AIAA)</button></a>
    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/pedestrian_detection.jpg" alt="AI-Assisted Pedestrian Detection and Counting from UAS" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>AI-Assisted Pedestrian Detection and Counting from UAS</h3>
        <span class="timeline">2025 - 2026</span>
        </div>
        <p>Evaluated recent YOLO models for finding and counting people from aerial views and fine-tuned a detector on a refined aerial dataset. Field tests showed reliable detection up to 40 m altitude, for crowd monitoring and search and rescue.</p>
        <a href="https://journals.sagepub.com/doi/10.1177/17298806261453409"><button>Paper (IJARS)</button></a>
    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/hurricane_damage.jpg" alt="Post-Hurricane Damage Assessment with UAS" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>Post-Hurricane Damage Assessment with UAS</h3>
        <span class="timeline">2025 - 2026</span>
        </div>
        <p>Collected and annotated drone imagery of homes in Georgia after Hurricane Helene and trained a model that grades each home as Destroyed, Major, Minor, or Affected, helping relief teams prioritize the worst-hit homes.</p>
        <a href="https://arc.aiaa.org/doi/10.2514/6.2026-4205"><button>Paper (AIAA)</button></a>
    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/tello_landing.jpg" alt="Autonomous ArUco Marker Landing on a DJI Tello" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>Autonomous ArUco Marker Landing on a DJI Tello</h3>
        <span class="timeline">2026</span>
        </div>
        <p>Vision-based precision landing: the drone takes off, flies a preset mission, searches for an ArUco marker, and lands on it, with take-off drift correction, return verification, and telemetry logging. The control loop was tested in simulation before flight.</p>
        <a href="https://github.com/owais142002/tello-non-edu-precision-landing"><button>View Project</button></a>
    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/publication_preview/SSRN.png" alt="Survey on Multi-Robot Collaboration and Communication" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>Survey on Multi-Robot Collaboration and Communication</h3>
        <span class="timeline">2025 - 2026</span>
        </div>
        <p>A PRISMA-style review of 53 multi-robot studies, organized into a taxonomy of communication, coordination, and learning. It covers collaborative SLAM, task allocation (including LLM-based planners), and opportunistic communication, and identifies open challenges for real-robot deployment at scale.</p>
        <a href="https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7067272"><button>Preprint (SSRN)</button></a>
    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/projects/skin_milling.jpg" alt="Chemical vs. Mechanical Skin Milling in Aerospace Manufacturing" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>Chemical vs. Mechanical Skin Milling in Aerospace Manufacturing</h3>
        <span class="timeline">2025 - 2026</span>
        </div>
        <p>A university-industry study with AMTEC (South Korea) comparing chemical and mechanical milling of aircraft skin panels on cycle time, cost, and environmental impact, together with a multi-tier supply chain analysis across Boeing, Lockheed Martin, Textron Aviation, and Gulfstream.</p>

    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/road-object-detection.jpg" alt="Road Object Detection and Tracking with YOLOv8 and DeepSORT" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>Road Object Detection and Tracking with YOLOv8 and DeepSORT</h3>
        <span class="timeline">Jul 2024 - Aug 2024</span>
        </div>
        <p>Detects and tracks vehicles, pedestrians, and other road objects on the BDD100K dataset using YOLOv8 for detection and DeepSORT for multi-object tracking, for road-safety and traffic-management applications.</p>
        <a href="https://github.com/owais142002/Road-Object-Tracking"><button>View Project</button></a>
        <a href="https://github.com/user-attachments/assets/28b75fbd-2915-4bde-b23e-5ad19dc6ce17"><button>View Demo</button></a>
    </div>
</div>

<div class="project0">
    <div class="image-container0">
        {% include figure.liquid loading="lazy" path="assets/img/fyp.jpg" alt="Robotic Object Grasping and Manipulation (Undergraduate Thesis)" %}
    </div>
    <div class="project-details0">
        <div class="heading">
        <h3>Robotic Object Grasping and Manipulation (Undergraduate Thesis)</h3>
        <span class="timeline">Aug 2022 - Aug 2023</span>
        </div>
        <p>An autonomous robotic arm for warehouse picking. Two monocular cameras estimate each object's 6D pose, and a learned grasping strategy, combined with forward and inverse kinematic models of the arm, picks it up.</p>
        <a href="https://arxiv.org/abs/2411.13205"><button>Paper (arXiv)</button></a>
        <a href="https://www.youtube.com/shorts/nJrsF2eAPDo"><button>View Demo</button></a>
        <a href="https://docs.google.com/presentation/d/1angaKsRuR_vHHrlyIwOUKt6ev2wqfSnjwKETaQpPNFc/"><button>View Presentation</button></a>
    </div>
</div>
