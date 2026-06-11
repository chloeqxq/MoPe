<div align="center">
  <h1>MoPe: Motion Permanence for Robust Monocular Gaussian Mapping in Dynamic Environments</h1>
  <p>
    <strong>Qixin Xiao</strong>
  </p>
  <p><strong>University of Michigan, Ann Arbor</strong></p>
</div>

<p align="center">
  <img src="./main_fig.png" alt="MoPe pipeline" width="100%">
</p>

<p align="center">
  MoPe extends monocular Gaussian SLAM with a memory-aware temporal posterior that accumulates dynamic evidence across frames, guides tracking and mapping with that posterior, and performs Gaussian-level post-cleanup to suppress persistent ghosting in dynamic scenes. It realizes <em>Motion Permanence</em>: the principle that an object's dynamic identity should persist over time rather than be re-decided from each frame independently.
</p>

## Overview

Monocular Gaussian SLAM works well in many scenes, but dynamic distractors remain a major failure mode. A single-frame uncertainty estimate is fundamentally memoryless: once a moving object slows down, pauses, or reappears after occlusion, the current frame can look static again and dynamic content may leak into the map.

MoPe addresses this limitation with a temporal evidence pipeline that:

1. propagates a posterior of dynamic evidence across time with SE(3)-consistent warping,
2. fuses the propagated prior with current-frame uncertainty and semantic cues in log-odds space,
3. reuses the resulting temporal posterior during pose tracking, memory-aware mapping, and Gaussian insertion,
4. performs Gaussian-level post-cleanup through evidence collection and opacity decay.

The current repository contains the MoPe configurations used in our experiments, together with scripts for benchmark reproduction and artifact-focused analysis on `iphone_wandering`.

## Repository Highlights

- `src/utils/dyn_uncertainty/temporal_fusion.py`: temporal posterior propagation and fusion utilities.
- `src/depth_video.py`: posterior-guided tracking and person-prior integration.
- `src/mapper.py`: memory-aware mapping, insertion masks, and Gaussian-level cleanup.
- `scripts_run/`: single-sequence and batch benchmark runners for Wild-SLAM MoCap.

## Installation

Clone the repository with submodules:

```bash
