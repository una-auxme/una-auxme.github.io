---
layout: single
title: "Bridging the Data Gap: Demonstration-Based Synthetic Data Generation for Machine-Learning-Driven Human-Robot Interaction"
permalink: /projects/nora_sdg/
lang: en
header:
  overlay_color: "#000"
  overlay_filter: "0.5"
  overlay_image: /assets/projects/NORA_sdg_pipeline/real_workcell.jpg
  caption: "Photo credit: Noah Böckmann"
  actions:
    - label: "🎥 Video"
      url: "https://youtu.be/FiXL0fONXEQ"
#    - label: "💻 Code"
#      url: "#"
#    - label: "💾 Data"
#      url: "#"
excerpt: "A pipeline that generates the training data for a hand-following Vision-Language-Action policy in simulation, from a single motion capture recording of the task."
author_profile: false
toc: false
toc_label: "Contents"
toc_sticky: true
---

<style>
.project-meta {
    text-align: center;
    margin: 2em 0;
    padding: 1.5em;
    border-radius: 8px;
    background: rgba(255,255,255,0.05);
}

.authors {
    margin: 1em 0;
    font-size: 1.1em;
}

.authors a {
    margin: 0 0.5em;
}

.authors .role {
    font-size: 0.8em;
    opacity: 0.7;
}

.video-container {
    position: relative;
    padding-bottom: 56.25%;
    height: 0;
    overflow: hidden;
    margin: 2em 0;
    border-radius: 8px;
    background: rgba(255,255,255,0.05);
}

.video-container iframe {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
}

.figure-caption {
    text-align: center;
    font-style: italic;
    margin-top: 1em;
    opacity: 0.8;
}

.bibtex-box {
    background: rgba(255,255,255,0.05);
    border-left: 4px solid #667eea;
    padding: 1.5em;
    margin: 1.5em 0;
    font-family: 'Courier New', monospace;
    font-size: 0.9em;
    overflow-x: auto;
    border-radius: 4px;
}

/* Row of figures with equal height: each flex-grow is the image's aspect ratio. */
.figure-row {
    display: flex;
    gap: 1em;
    margin: 2em 0 0.5em;
    align-items: flex-start;
}

.figure-row figure {
    margin: 0;
    min-width: 0;
}

.figure-row img {
    width: 100%;
    height: auto;
    border-radius: 4px;
}

.figure-row figcaption {
    font-family: inherit;
    text-align: center;
    font-size: 0.75em;
    opacity: 0.8;
    margin-top: 0.4em;
}

@media (max-width: 768px) {
    .figure-row {
        flex-direction: column;
    }
}
</style>

<div class="project-meta">
  <div class="authors">
    <a href="https://www.noahb.de/">Noah Böckmann</a> <span class="role">(Author)</span>
    <a href="https://scholar.google.de/citations?user=oQEw8bsAAAAJ&hl=de">Nils Mandischer</a> <span class="role">(Supervisor)</span>
  </div>

  <div class="affiliations">
    <a href="https://www.uni-augsburg.de/de/fakultaet/fai/informatik/prof/imech/">University of Augsburg, Chair of Mechatronics</a>
  </div>

  <div style="margin-top: 1em;">
    <strong>Master's Thesis 2026</strong>
  </div>
</div>

## Video

<div class="video-container">
  <iframe src="https://www.youtube.com/embed/FiXL0fONXEQ"
          frameborder="0"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
          allowfullscreen>
  </iframe>
</div>

**Key Insight:** The training data for a robot that follows the worker's hand can be generated in simulation from a single recording of the task, and a policy trained only on these data transfers to the real UR10e.

## Method Overview

<div class="figure-row">
  <figure style="flex: 1.282;">
    <img src="/assets/projects/NORA_sdg_pipeline/folding_cropped.jpg" alt="Motion capture recording of the box-folding task">
    <figcaption>(a) Recording: motion capture of the folding hand and the box</figcaption>
  </figure>
  <figure style="flex: 1.831;">
    <img src="/assets/projects/NORA_sdg_pipeline/randomized_cameras.jpg" alt="Rendered camera views under domain randomization">
    <figcaption>(b) Generation: rendered camera views under domain randomization</figcaption>
  </figure>
  <figure style="flex: 1.461;">
    <img src="/assets/projects/NORA_sdg_pipeline/real_follow_2.jpg" alt="UR10e following the worker's hand">
    <figcaption>(c) Real robot: the policy follows the hand on the UR10e</figcaption>
  </figure>
</div>
<p class="figure-caption"><strong>Figure 1:</strong> From a single recording (a), the pipeline generates randomized training episodes in simulation (b). A SmolVLA policy trained only on these data follows the hand on the real UR10e (c).</p>

### Pipeline

- **Task extraction:** From a single motion capture recording, the pipeline extracts the six process steps of the one-handed box-folding task and, for each step, the pose of the workpiece relative to the folding hand.
- **Motion synthesis:** The motion of the hand is synthesized, and the robot trajectory follows from it.
- **Expert labels:** Each frame carries an expert target, the pose the robot should have. In states away from the hand, which real demonstrations seldom contain, the expert target labels the way back.
- **Rendering:** A simulation renders the trajectories under domain randomization.

## Results

- **Data generation:** 3997 episodes with 20.9&nbsp;h of robot data, generated in 22.6&nbsp;h on one GPU, reproducibly and without manual intervention. The throughput grows linearly with the number of GPUs.
- **Sim-to-real transfer:** A SmolVLA policy trained only on synthetic data transfers to the real UR10e. In a qualitative test, it follows the hand and approaches it again after the hand has moved away.
- **Closed-loop evaluation in simulation:** The policy follows the hand in position and holds still on command. Actions relative to the measured flange pose bring the largest gain.
- **Limitations:** The policy diverges in a quarter of the evaluation episodes, does not rotate the workpiece with the hand, and stops correcting within about 20&nbsp;mm of its target. A quantitative evaluation on the real robot and the training of larger models are the next steps.

## Citation

<div class="bibtex-box">
<pre>
@mastersthesis{boeckmann2026bridging,
      title={Bridging the Data Gap: Demonstration-Based Synthetic Data Generation for Machine-Learning-Driven Human-Robot Interaction},
      author={Noah B\"{o}ckmann},
      school={University of Augsburg},
      year={2026},
}
</pre>
</div>

---

<p>This website is licensed under a <a href="https://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.</p>
