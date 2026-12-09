---
layout: publication
permalink: /publications/idsplat2/
title: "Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians"
venue: ARXIV
authors:
  - Rafidashti
  - Fatemi
  - Hammarstrand
code: https://github.com/zenseact/idsplat2
date: 2026-12-10 00:00:00 +00:00
arxiv: https://arxiv.org/abs/2611.38675
thumbnail-video: images/recon_collage_788.mp4
topics:
  - Simulation
---



---

# Abstract
The ability to realistically simulate pedestrians in diverse driving scenarios is key to evaluating the reliability of autonomous driving systems at scale. While recent advances in 3D Gaussian Splatting (3DGS) have enabled high-fidelity reconstruction of driving scenes, accurately representing pedestrians remains challenging. Existing annotation-free reconstruction methods lack explicit, posable pedestrian representations, and methods that do model pedestrians using parametric bodies rely on precise annotated 3D trajectories. Building on IDSplat, we present IDSplat2, a zero-shot 3DGS framework for reconstructing instance-decomposed dynamic driving scenes with temporally consistent, posable pedestrian representations. For each detected pedestrian, we leverage SAM-3D-Body to extract per-frame initial body poses and initialize its Gaussians in the body model frame, ensuring they move naturally with body articulation. Through scene optimization, our framework jointly refines pedestrian body shapes, dynamic poses, and overall scene appearance. With this representation, we can repose pedestrians independently of their global trajectories and generate realistic counterfactual scenarios. In addition, we propose a lightweight, learnable pose interpolant to recover smooth and natural pedestrian poses at unobserved timestamps. Experiments on several automotive datasets show better reconstruction and novel view synthesis, particularly for pedestrians, than annotation-free baselines and even some methods using ground-truth 3D boxes. Code will be released.

<figure class="figure__background">
  <img style="width: 75%; margin: 0 auto; mix-blend-mode: multiply;" src="images/teaser.png"/>
  <figcaption>From camera images and lidar (a), IDSplat2 reconstructs the scene as instance-decomposed 3D Gaussians with a body model for each pedestrian (b). The pedestrians can then be re-posed (c) and the edited scene rendered (d).</figcaption>
</figure>

---

# Method

IDSplat2 builds on [IDSplat](/publications/idsplat/), which decomposes a driving scene into a static background and rigidly moving object instances without any 3D annotations. Vehicles and other objects keep this rigid representation. Pedestrians are instead represented as posable bodies.

The method starts from camera images and lidar point clouds. Tracked instance masks from SAM 3 are refined and lifted to 3D with lidar to obtain object instances and their trajectories. For each pedestrian, SAM 3D Body estimates a body in every training image. The body is aligned with lidar and used to initialize the pedestrian's Gaussians. During scene optimization, the Gaussians follow the body through linear blend skinning (LBS), and the skeleton and per-frame poses are refined with rendering losses. 

<figure class="figure__background">
  <img style="width: 75%; margin: 0 auto; mix-blend-mode: multiply;" src="images/overview_mix.png"/>
  <figcaption>Overview. Dark green marks the parts added in IDSplat2, light green the parts inherited from IDSplat, and split boxes both.</figcaption>
</figure>

---

# Posable pedestrians

Each pedestrian gets one body in the MHR parametric model. SAM 3D Body estimates the body in every training image, and a single skeleton is kept per pedestrian. Its Gaussians are initialized on the body mesh and follow the joints, while extra Gaussians initiated from lidar point cloud cover clothing and carried objects. The skeleton and per-frame poses are then refined together with the rest of the scene.

---

# Pose interpolation

Held-out frames have no body estimate. Interpolating the neighbouring poses may result in the wrong pose, especially when training viewpoints are sparse, so a small learned network corrects the interpolated pose from the four nearest observations.

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; width: 75%; margin: 0 auto;">
  <img style="width: 100%;" src="images/fig_prior.png"/>
  <img style="width: 100%;" src="images/fig_suppl_interp_023.png"/>
</div>
<figcaption>Held-out frame t between two observed frames, with 25% of the frames used for training. Interpolating the observed poses (middle row) leaves the legs close together. The learned correction (bottom row) recovers the stride.</figcaption>

---

# Re-posing pedestrians

Since the Gaussians are attached to the body, a pedestrian's motion can be changed without retraining. Below, one pedestrian takes the motion of another while keeping its own shape and appearance.

<div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px; width: 75%; margin: 0 auto;">
  <video autoplay loop muted playsinline controls style="width: 100%;">
    <source src="images/reposing_scene621_62_takes_71_pose.mp4" type="video/mp4">
  </video>
  <video autoplay loop muted playsinline controls style="width: 100%;">
    <source src="images/reposing_scene788_42_takes_12_pose.mp4" type="video/mp4">
  </video>
</div>
<figcaption>Top: the recorded scene, with the target pedestrian (red) and the pedestrian whose motion it takes (blue). Bottom: the rendered scene after the transfer.</figcaption>

---

# Results

We evaluate on the Waymo Open Dataset (WOD) and PandaSet, against annotation-free methods and methods that use ground-truth 3D boxes. The video shows a reconstructed WOD scene with its rendered instance masks.

<video autoplay loop muted playsinline controls style="display: block; width: 75%; margin: 0 auto;">
  <source src="images/recon_collage_788.mp4" type="video/mp4">
</video>

The main setting is the eight-scene OmniRe split of WOD, chosen for its many pedestrians and other dynamic objects. Three front cameras are used at half resolution, and every tenth frame is held out for novel view synthesis (NVS). DPSNR is the PSNR inside the image regions of moving pedestrians and vehicles. Among annotation-free methods, IDSplat2 has the best reconstruction and NVS on every metric. At held-out frames it also scores above the methods that use ground-truth boxes, including OmniRe with its SMPL bodies. Compared with IDSplat, pedestrian DPSNR at held-out frames increases from 25.50 to 27.60 dB, while vehicles, which keep the IDSplat representation, remain similar.

<style>
.pub-table-wrap .rank-1 { background: rgb(255, 179, 179) !important; }
.pub-table-wrap .rank-2 { background: rgb(255, 217, 179) !important; }
.pub-table-wrap .rank-3 { background: rgb(255, 255, 179) !important; }
</style>

<div class="pub-table-wrap">
<table>
<thead>
<tr><th rowspan="2">Method</th><th rowspan="2">Anno. free</th><th rowspan="2">Inst. decomp.</th><th colspan="5">Reconstruction</th><th colspan="5">Novel view synthesis</th></tr>
<tr><th>PSNR ↑</th><th>SSIM ↑</th><th>LPIPS ↓</th><th>DPSNR ped. ↑</th><th>DPSNR veh. ↑</th><th>PSNR ↑</th><th>SSIM ↑</th><th>LPIPS ↓</th><th>DPSNR ped. ↑</th><th>DPSNR veh. ↑</th></tr>
</thead>
<tbody>
<tr><td>OmniRe</td><td>✗</td><td>✓</td><td>34.81</td><td>0.956</td><td>0.054</td><td>27.56</td><td>28.91</td><td>33.03</td><td>0.944</td><td>0.060</td><td>24.20</td><td>27.78</td></tr>
<tr><td>SplatAD</td><td>✗</td><td>✓</td><td>30.45</td><td>0.949</td><td>0.069</td><td>22.41</td><td>28.27</td><td>29.71</td><td>0.941</td><td>0.073</td><td>21.59</td><td>27.32</td></tr>
<tr><td>UnIRe w/ GT box</td><td>✗</td><td>✓</td><td>36.09</td><td>0.963</td><td>0.053</td><td>33.23</td><td>29.59</td><td>33.05</td><td>0.943</td><td>0.065</td><td>24.32</td><td>27.92</td></tr>
<tr class="sep-above"><td>AD-GS, front cam.</td><td>✓</td><td>✗</td><td class="rank-2">38.78</td><td class="rank-1">0.977</td><td class="rank-2">0.045</td><td class="rank-2">35.03</td><td class="rank-1">35.03</td><td class="rank-2">33.95</td><td class="rank-2">0.956</td><td class="rank-2">0.060</td><td class="rank-2">27.66</td><td class="rank-2">29.14</td></tr>
<tr><td><strong>IDSplat2 (ours), front cam.</strong></td><td>✓</td><td>✓</td><td class="rank-1"><strong>39.33</strong></td><td class="rank-1"><strong>0.977</strong></td><td class="rank-1"><strong>0.025</strong></td><td class="rank-1"><strong>35.81</strong></td><td class="rank-2"><strong>34.69</strong></td><td class="rank-1"><strong>35.03</strong></td><td class="rank-1"><strong>0.964</strong></td><td class="rank-1"><strong>0.033</strong></td><td class="rank-1"><strong>28.32</strong></td><td class="rank-1"><strong>30.29</strong></td></tr>
<tr class="sep-above"><td>EmerNeRF</td><td>✓</td><td>✗</td><td>31.51</td><td>0.891</td><td>0.112</td><td>22.73</td><td>24.76</td><td>29.53</td><td>0.878</td><td>0.139</td><td>21.37</td><td>21.98</td></tr>
<tr><td>PVG</td><td>✓</td><td>✗</td><td>32.61</td><td>0.936</td><td>0.103</td><td>24.72</td><td>24.29</td><td>28.94</td><td>0.881</td><td>0.127</td><td>21.92</td><td>21.59</td></tr>
<tr><td>DeSiRe-GS</td><td>✓</td><td>✗</td><td>32.71</td><td>0.949</td><td>0.103</td><td>24.87</td><td>24.51</td><td>30.67</td><td>0.933</td><td>0.118</td><td>22.53</td><td>22.70</td></tr>
<tr><td>UnIRe</td><td>✓</td><td>✓</td><td class="rank-2">35.58</td><td class="rank-2">0.967</td><td class="rank-3">0.053</td><td class="rank-2">30.44</td><td class="rank-2">30.62</td><td>31.56</td><td>0.935</td><td class="rank-3">0.074</td><td>22.75</td><td>24.82</td></tr>
<tr><td>DIAL-GS</td><td>✓</td><td>✓</td><td class="rank-3">34.57</td><td>0.954</td><td>0.072</td><td class="rank-3">30.15</td><td>29.09</td><td class="rank-3">31.85</td><td class="rank-3">0.936</td><td>0.087</td><td class="rank-2">26.20</td><td class="rank-3">25.42</td></tr>
<tr><td>IDSplat</td><td>✓</td><td>✓</td><td>34.25</td><td class="rank-3">0.963</td><td class="rank-2">0.046</td><td>27.73</td><td class="rank-3">30.39</td><td class="rank-2">32.46</td><td class="rank-2">0.951</td><td class="rank-2">0.052</td><td class="rank-3">25.50</td><td class="rank-2">28.26</td></tr>
<tr><td><strong>IDSplat2 (ours)</strong></td><td>✓</td><td>✓</td><td class="rank-1"><strong>36.69</strong></td><td class="rank-1"><strong>0.971</strong></td><td class="rank-1"><strong>0.035</strong></td><td class="rank-1"><strong>32.31</strong></td><td class="rank-1"><strong>31.79</strong></td><td class="rank-1"><strong>33.95</strong></td><td class="rank-1"><strong>0.957</strong></td><td class="rank-1"><strong>0.041</strong></td><td class="rank-1"><strong>27.60</strong></td><td class="rank-1"><strong>29.07</strong></td></tr>
<tr class="sep-above"><td>IDSplat2 (ours) full-res</td><td>✓</td><td>✓</td><td>34.62</td><td>0.951</td><td>0.087</td><td>31.49</td><td>30.49</td><td>32.55</td><td>0.940</td><td>0.093</td><td>27.26</td><td>28.16</td></tr>
</tbody>
</table>
<p class="table-note">Reconstruction and NVS on the OmniRe split of Waymo. PSNR and DPSNR in dB. The full-res row is not comparable with the other rows. Colours rank the annotation-free methods; the front-camera rows are ranked between themselves. <span class="rank-1" style="padding:0 0.3em;">1st</span> <span class="rank-2" style="padding:0 0.3em;">2nd</span> <span class="rank-3" style="padding:0 0.3em;">3rd</span></p>
</div>

At held-out frames, IDSplat moves each pedestrian rigidly and UnIRe deforms it without a body model. Both render the legs smeared or broken. OmniRe renders separated legs, but its poses at held-out frames differ from the ground truth.

<figure class="figure__background">
  <img style="width: 75%; margin: 0 auto; mix-blend-mode: multiply; margin: 0 auto;" src="images/fig_quality.png"/>
  <figcaption>NVS of pedestrians at held-out frames of the OmniRe split. OmniRe uses ground-truth boxes and is shown separately.</figcaption>
</figure>

To be controllable, a pedestrian must be reconstructed as one instance whose shape follows its pose. In IDSplat2, the legs in the rendered instance mask follow the stride of the body at the held-out frame. The IDSplat pedestrian is one instance, but its legs barely change between frames, so it can be moved but not posed. UnIRe assigns part of the pedestrian to a second instance.

<figure class="figure__background">
  <img style="width: 40%; margin: 0 auto; mix-blend-mode: multiply; margin: 0 auto;" src="images/fig_motion_masks.png"/>
  <figcaption>Rendered instance masks at a held-out frame t and the two neighbouring training frames, with the projected body skeleton at t.</figcaption>
</figure>

The body model also improves pedestrian geometry. On the lidar points of pedestrians at held-out sweeps, the median squared depth error drops from 0.073 to 0.010 m² and the Chamfer distance from 0.20 to 0.10 m² compared with IDSplat. On PandaSet, where pedestrians cover a small part of the image, the full-image metrics match IDSplat and pedestrian DPSNR increases from 23.11 to 23.46 dB. In the ablations, replacing the posable body with a rigid instance (no LBS) causes the largest drop in pedestrian DPSNR, from 27.60 to 26.30 dB.

## Downstream perception

Image metrics do not show whether a rendered pedestrian looks like a pedestrian to a perception model. We run pretrained detectors (ViTDet, Grounding DINO) and a pose estimator (ViTPose) on rendered held-out frames, without fine-tuning, and compare against the real images. Detection is measured by AP50 against the Waymo 2D boxes and by the detection agreement (DA) between rendered and real images, and keypoints by PCK and OKS. At every training density, the models respond to IDSplat2 renderings more as they do to real images than to those of IDSplat and UnIRe. The gap is largest for pose estimation, which depends most directly on the limbs. The learned interpolation matters most when only 25% of the frames are used for training. Rendered images still score below real images.

<div class="pub-table-wrap">
<table>
<thead>
<tr><th rowspan="2">Images</th><th colspan="2">ViTDet</th><th colspan="2">Grounding DINO</th><th colspan="2">ViTPose</th></tr>
<tr><th>AP50 ↑</th><th>DA ↑</th><th>AP50 ↑</th><th>DA ↑</th><th>PCK ↑</th><th>OKS ↑</th></tr>
</thead>
<tbody>
<tr class="sep-above"><td colspan="7"><em>50% of frames for training</em></td></tr>
<tr><td>Real</td><td>68.4</td><td>—</td><td>75.1</td><td>—</td><td>95.4</td><td>0.882</td></tr>
<tr><td>UnIRe</td><td>48.9</td><td>72.7</td><td class="rank-3">53.1</td><td>77.3</td><td>72.7</td><td>0.643</td></tr>
<tr><td>IDSplat</td><td class="rank-3">51.2</td><td class="rank-3">75.5</td><td class="rank-2">55.7</td><td class="rank-3">79.3</td><td class="rank-3">74.8</td><td class="rank-3">0.664</td></tr>
<tr><td>IDSplat2 w/o learned interp.</td><td class="rank-1">56.8</td><td class="rank-2">82.5</td><td class="rank-1">62.1</td><td class="rank-2">86.8</td><td class="rank-1">84.4</td><td class="rank-1">0.755</td></tr>
<tr><td><strong>IDSplat2 (ours)</strong></td><td class="rank-2"><strong>56.7</strong></td><td class="rank-1"><strong>82.7</strong></td><td class="rank-1"><strong>62.1</strong></td><td class="rank-1"><strong>87.2</strong></td><td class="rank-2"><strong>84.3</strong></td><td class="rank-2"><strong>0.754</strong></td></tr>
<tr class="sep-above"><td colspan="7"><em>33% of frames for training</em></td></tr>
<tr><td>Real</td><td>68.3</td><td>—</td><td>75.1</td><td>—</td><td>95.2</td><td>0.880</td></tr>
<tr><td>UnIRe</td><td class="rank-3">48.8</td><td>71.7</td><td class="rank-3">53.5</td><td>76.7</td><td>72.7</td><td>0.642</td></tr>
<tr><td>IDSplat</td><td class="rank-2">51.2</td><td class="rank-3">74.9</td><td class="rank-2">56.3</td><td class="rank-3">79.0</td><td class="rank-3">74.9</td><td class="rank-3">0.671</td></tr>
<tr><td>IDSplat2 w/o learned interp.</td><td class="rank-1">55.4</td><td class="rank-2">80.3</td><td class="rank-1">60.9</td><td class="rank-2">83.8</td><td class="rank-2">81.7</td><td class="rank-2">0.733</td></tr>
<tr><td><strong>IDSplat2 (ours)</strong></td><td class="rank-1"><strong>55.4</strong></td><td class="rank-1"><strong>81.0</strong></td><td class="rank-1"><strong>60.9</strong></td><td class="rank-1"><strong>84.9</strong></td><td class="rank-1"><strong>81.8</strong></td><td class="rank-1"><strong>0.735</strong></td></tr>
<tr class="sep-above"><td colspan="7"><em>25% of frames for training</em></td></tr>
<tr><td>Real</td><td>68.4</td><td>—</td><td>75.0</td><td>—</td><td>95.3</td><td>0.882</td></tr>
<tr><td>UnIRe</td><td>46.0</td><td>68.2</td><td class="rank-3">50.3</td><td>73.2</td><td>69.7</td><td>0.615</td></tr>
<tr><td>IDSplat</td><td class="rank-3">50.4</td><td class="rank-3">73.6</td><td class="rank-2">55.4</td><td class="rank-3">78.0</td><td class="rank-3">74.5</td><td class="rank-3">0.665</td></tr>
<tr><td>IDSplat2 w/o learned interp.</td><td class="rank-2">54.0</td><td class="rank-2">77.6</td><td class="rank-1">59.8</td><td class="rank-2">81.8</td><td class="rank-2">80.5</td><td class="rank-2">0.721</td></tr>
<tr><td><strong>IDSplat2 (ours)</strong></td><td class="rank-1"><strong>54.2</strong></td><td class="rank-1"><strong>79.1</strong></td><td class="rank-1"><strong>59.8</strong></td><td class="rank-1"><strong>83.7</strong></td><td class="rank-1"><strong>81.2</strong></td><td class="rank-1"><strong>0.727</strong></td></tr>
</tbody>
</table>
<p class="table-note">Pedestrian detection and pose estimation on rendered held-out frames of the OmniRe split, trained on 50%, 33% and 25% of the frames. AP50, DA and PCK in %. <span class="rank-1" style="padding:0 0.3em;">1st</span> <span class="rank-2" style="padding:0 0.3em;">2nd</span> <span class="rank-3" style="padding:0 0.3em;">3rd</span></p>
</div>

---

# BibTeX

```bibtex
@misc{rafidashti2026zeroshotinstancedecomposed3dgaussian,
      title={Zero-shot Instance-decomposed 3D Gaussian Splatting using a Parametric Body Model for Pedestrians}, 
      author={Mahan Rafidashti and Maryam Fatemi and Lars Hammarstrand},
      year={2026},
      eprint={2611.38675},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2611.38675}, 
}
```