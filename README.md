<h1 align="center">CoReSplat: Coverage-Aware Scaffold Refinement<br>for Feed-Forward 3D Gaussian Splatting</h1>

<p align="center">
  <a href="https://zhroyn.github.io/coresplat_page"><img src="https://img.shields.io/badge/Project-red?logo=googlechrome&amp;logoColor=white" alt="Project"></a>
  <a href="https://arxiv.org/abs/2612.05662"><img src="https://img.shields.io/badge/Paper-blue?logo=arxiv&amp;logoColor=white" alt="Paper on arXiv"></a>
  <img src="https://img.shields.io/badge/Demo-Pending%20release-lightgrey" alt="Demo pending release">
  <img src="https://img.shields.io/badge/Weights-Pending%20release-lightgrey" alt="Weights pending release">
</p>

<p align="center">
  Haoren Zheng · Ruisi Zhao · Zechuan Zhang · Zongxin Yang<sup>†</sup> · Yi Yang<br>
  ReLER, CCAI, Zhejiang University<br>
  <sup>†</sup> Corresponding author
</p>

CoReSplat reconstructs a scene as 3D Gaussians from a few input photographs in a single forward pass. This initial release presents the method and its reconstruction results.

![Four-view reconstructions compared across methods, followed by input photographs and CoReSplat renderings of four scenes.](assets/teaser.png)

The top row compares CoReSplat with QuerySplat, LocusGS, and WorldMirror 2.0 using four input views. Below, the bedroom, garden, lounge, and exhibit use 2, 4, 12, and 4 input views, respectively. [Interactive gallery](https://zhroyn.github.io/coresplat_page/#gallery)

## How it works

With a fixed number of queries, their initial positions determine which parts of the scene receive reconstruction capacity. Angular Coverage Sampling back-projects depth estimates into 3D and selects scaffold points that fill gaps in the viewing directions covered by the current scaffold.

![Method diagram showing scaffold sampling, refinement of Gaussian geometry, and appearance prediction at the refined positions.](assets/method.png)

Geometry queries move the Gaussian centers by offsets scaled to the local scaffold spacing. Appearance queries then use the updated positions to gather image evidence for color and opacity. Both stages use Scene–Ray Geometric Attention to relate queries through their 3D positions and match them to image features through camera-local ray directions.

## Citation

```bibtex
@misc{zheng2026coresplat,
  author = {Zheng, Haoren and Zhao, Ruisi and Zhang, Zechuan and Yang, Zongxin and Yang, Yi},
  title  = {{CoReSplat}: Coverage-Aware Scaffold Refinement for Feed-Forward 3D Gaussian Splatting},
  year   = {2026},
  url    = {https://zhroyn.github.io/coresplat_page/}
}
```

See [LICENSE](LICENSE) and [NOTICE](NOTICE) for licensing and figure credits.
