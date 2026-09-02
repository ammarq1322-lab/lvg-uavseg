# LVG-UAVSeg

Lightweight Vision–Language Guidance for UAV Semantic Segmentation

Research materials: [Paper](https://ieeexplore.ieee.org/document/11769228) · [BibTeX](citation.bib)

Small objects and visually similar classes make aerial segmentation difficult for compact visual models. LVG-UAVSeg augments SegFormer-B0 with frozen language representations: 24 class prompts produce 512-dimensional CLIP embeddings, which support pixel–text similarity and semantic-context fusion. Visual, guided and similarity logits combine into a segmentation map.

<img src="docs/figures/architecture.png" alt="LVG-UAVSeg visual and frozen language branches, similarity and guided-fusion paths, and final segmentation output." width="460">

V2 warm-starts its visual branch from the trained SegFormer baseline. A fixed fusion gate, **`g = 0.5`**, is selected on validation data. Adaptive fusion, fixed-gate prediction and component ablations use the same trained V2 checkpoint.

## Accuracy and computational cost

Reported evaluation on 400 public Semantic Drone Dataset images: **280 training / 60 validation / 60 test**, seed 42, **512 × 512** inputs.

| Configuration | Test mIoU | Mean accuracy | Macro F1 | ms/image ↓ |
|---|---:|---:|---:|---:|
| SegFormer-B0 | 0.3795 | 0.4386 | 0.4522 | **51.13** |
| Adaptive LVG-UAVSeg V2 | 0.4061 | 0.4766 | 0.4791 | 71.24 |
| Fixed gate, `g = 0.5` | **0.4087** | **0.4887** | **0.4847** | 71.23 |

The fixed gate improves mIoU by **2.92 percentage points (7.70% relative)**. Latency increases, trainable parameters rise from 3.72M to 4.19M, and macro precision decreases from 0.7882 to 0.7543. The findings cover one fixed split and 60 test images.
