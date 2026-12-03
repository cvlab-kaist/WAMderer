<div align="center">

# WAMderer

### Spatially Grounded World–Action Model for Coherent Traversals

<a href="https://jinsy515.github.io/my-page/">Siyoon Jin</a><sup>1</sup> &nbsp;·&nbsp;
<a href="https://dhyun22.github.io/">Dahyun Chung</a><sup>1</sup> &nbsp;·&nbsp;
Deokhwa Kim<sup>2</sup> &nbsp;·&nbsp;
Kwonyoung Kim<sup>2</sup> &nbsp;·&nbsp;
<a href="https://cvlab.kaist.ac.kr/members/faculty">Seungryong Kim</a><sup>1,&dagger;</sup> &nbsp;·&nbsp;
Somi Jeong<sup>2,&dagger;</sup>

<sup>1</sup>KAIST AI &nbsp;&nbsp; <sup>2</sup>NAVER Labs &nbsp;&nbsp; <sup>&dagger;</sup>Co-corresponding authors

<a href="https://cvlab-kaist.github.io/WAMderer/"><img src="https://img.shields.io/badge/Project_Page-WAMderer-7048C8?style=for-the-badge" alt="Project page"></a>
<a href="https://arxiv.org/abs/2612.04359"><img src="https://img.shields.io/badge/arXiv-2612.04359-7048C8?style=for-the-badge" alt="arXiv"></a>
<a href="https://cvlab-kaist.github.io/WAMderer/demo.html"><img src="https://img.shields.io/badge/3D_Demo-Explore-7048C8?style=for-the-badge" alt="3D demo"></a>
<img src="https://img.shields.io/badge/Code-Coming_Soon-B9A6E8?style=for-the-badge" alt="Code, coming soon">

</div>

<p align="center">
  <img src="assets/rollout.gif" width="100%" alt="A long rollout on a held-out CARLA route with four goal images. Left: the 3D scene lifted from WAMderer's own predicted depth and camera grows as the video is generated, seen from a virtual camera following the predicted camera, which ends with an overview of the whole route coloured per goal. Right: the generated view and the four goals, the current one highlighted.">
</p>

<p align="center"><b>Left:</b> predicted camera path (one colour per goal) on 3D lifted from our own predicted depth and camera. <b>Right:</b> generated view and the four goal images.</p>

---

> **TL;DR.** Given a few egocentric history frames and a goal image, WAMderer jointly generates **where to move**
> (the camera trajectory) and **what to see** (the video), together with depth, so that the predicted camera and the
> viewpoint changes in the generated video describe the **same geometrically coherent traversal**.

---

## 📖 Abstract

Imagining traversals from sparse egocentric observations and a goal image requires predicting *where to move* and
*what to see*. Yet joint generation can produce camera trajectories that disagree with viewpoint changes in the
video. We introduce **WAMderer**, a spatially grounded world-action generation framework that jointly models camera
motion and visual observations using image-aligned camera-ray tokens and shared spatiotemporal positional encoding.
To capture 3D scene structure, we further introduce an auxiliary depth branch predicting depth from shared features.
We incorporate goal-relative supervision to encourage movement toward the destination, and develop a geometry-guided
residual consistency loss to promote coherent visual predictions across viewpoints. We construct a CARLA traversal
dataset with aligned RGB, depth, and camera poses, and evaluate video-action coherence by comparing predicted
trajectories with motion recovered from generated videos. Experiments on synthetic and unseen real-world benchmarks
demonstrate superior performance across evaluation metrics.

---

## 🧭 Method

<p align="center">
  <img src="assets/architecture.png" width="100%" alt="WAMderer architecture. (a) Visual and action tokens are denoised together by a shared DiT followed by a main DiT and a copy-initialized depth DiT, producing the video, camera-ray actions and depth. (b) Goal-relative direction and distance supervision. (c) Depth prediction loss. (d) Residual consistency loss with warping by ground-truth geometry.">
</p>

Given history frames, a start image and a goal image, WAMderer generates the RGB frames and the camera actions of the
traversal with one pretrained video diffusion transformer, without a predefined trajectory or scene geometry.

- **Spatially aligned world–action.** Camera actions are dense Plücker raymaps encoded with the same video VAE as the
  RGB frames. Camera-ray tokens share 3D RoPE coordinates with the visual tokens.
- **Goal-aware learning.** An auxiliary head on the camera-ray features predicts the egocentric direction and distance
  to the goal. During training the goal image is swapped for a different-weather image of the same pose.
- **Depth-guided geometric supervision.** A DPT head on intermediate DiT features predicts depth, and flow-matching
  residuals are warped across views with ground-truth depth and poses and matched on visible pixels.

Ground-truth geometry is used only during training.

---

## 🚀 Release Plan

- [x] Project page and precomputed 3D demo
- [x] Paper ([arXiv](https://arxiv.org/abs/2612.04359))
- [ ] Inference code and pretrained checkpoint
- [ ] Interactive demo
- [ ] CARLA traversal dataset and training code

---

## 📝 Citation

```bibtex
@article{jin2026wamderer,
  title   = {WAMderer: Spatially Grounded World-Action Model for Coherent Traversals},
  author  = {Jin, Siyoon and Chung, Dahyun and Kim, Deokhwa and Kim, Kwonyoung and Kim, Seungryong and Jeong, Somi},
  journal = {arXiv preprint arXiv:2612.04359},
  year    = {2026}
}
```
