# HappyWan: Unified 45-Second Native Audio-Visual Video Generation Model

[![Release](https://img.shields.io/badge/Release-December%202026-blue.svg)](https://happywana.io)
[![Architecture](https://img.shields.io/badge/Architecture-Unified%20DiT-orange.svg)](https://happy-horse.art/happywan)
[![Resolution](https://img.shields.io/badge/Native%20Output-45s%20%40%201080p-green.svg)](https://kling3.io/happywan)
[![Benchmark](https://img.shields.io/badge/Blind%20Eval-%231%20vs%20Seedance%202.5-brightgreen.svg)](https://seedream-5.io/happywan)

**[HappyWan](https://happywana.io)** is Alibaba Cloud's next-generation flagship AI video generation model, engineered through the full architectural unification of the **Wan** (photorealistic rendering & motion physics) and **HappyHorse** (cinematic lighting & aesthetic composition) research lines.

Designed to eliminate the traditional tradeoff between sequence duration and visual fidelity, HappyWan models a continuous **45-second latent window at 1080p** alongside frame-accurate audio-visual synchronization—outperforming Seedance 2.5 across independent blind VFX benchmarks.

---

## Key Capabilities & Highlights

* **Native 45-Second Single-Shot Synthesis:** Generates continuous, coherent 1080p sequences in a single pass without autoregressive frame-chaining drift, with partner inference pipelines supporting up to **90-second extended output** and **8K upscaling**.
* **Unified Diffusion Transformer (DiT) Architecture:** Combines physical motion priors with filmic lighting control via a redesigned temporal attention module, reducing motion artifacts by **38%** and improving 30s+ subject retention by **27%**. You can explore detailed architectural comparisons and workflow integrations on the [HappyWan Model Hub](https://happy-horse.art/happywan).
* **50-Asset Multimodal Conditioning:** Accepts simultaneous inputs across text prompts, reference images, video clips, and audio tracks to lock character identity, wardrobe, scene geometry, and camera trajectories across long shots.
* **Joint Audio-Visual Generation:** Co-generates multilingual lip-sync speech and frame-aligned foley effects within the same denoising schedule—available for interactive testing via the [HappyWan Video Studio](https://kling3.io/happywan).

---

## Independent Blind Benchmark (n = 250+ VFX & Video Practitioners)

In a double-blind pairwise evaluation conducted by an independent AI benchmarking institute across complex narrative prompts, evaluators scored unlabeled outputs across four core production metrics:

| Evaluation Metric | HappyWan | Seedance 2.5 | Key Improvement |
| :--- | :---: | :---: | :--- |
| **Overall Preference (30s+ Sequences)** | **64%** | 45% | **+19% lead** in long-form storytelling |
| **Motion Coherence & Physics** | **#1** | #2 | **38% fewer** motion & collision artifacts |
| **Subject & Scene Consistency** | **#1** | #2 | **27% higher** identity retention over 30s+ |
| **Cinematic Lighting & Fidelity** | **#1** | #2 | Studio-grade dynamic range & framing |

For side-by-side prompt comparisons, multi-reference workflows, and visual quality breakdowns, check out the [HappyWan Creative Showcase](https://seedream-5.io/happywan).

---

## Quickstart: Inference API Example

HappyWan will be accessible globally via **Alibaba Cloud Model Studio** starting mid-December 2026. Below is a minimal Python example demonstrating multimodal reference locking and native 45-second audio-video generation:

```python
import os
from happywan import HappyWanClient

# Initialize client
client = HappyWanClient(api_key=os.environ.get("HAPPYWAN_API_KEY"))

# Generate a 45-second 1080p native audio-visual clip
response = client.videos.generate(
    model="happywan-v1-pro",
    prompt=(
        "A cinematic tracking shot following a detective walking through a rain-slicked "
        "neon alleyway at night, stopping under a streetlamp to inspect a glowing pocket watch, "
        "realistic rain physics, shallow depth of field, 35mm anamorphic lens."
    ),
    duration=45,                  # Native single-shot duration (2s - 45s)
    resolution="1080p",           # Supports 720p, 1080p (8K via partner upscalers)
    audio_sync=True,              # Enable native foley & lip-sync generation
    reference_assets=[            # Up to 50 multimodal reference assets supported
        {"type": "image", "url": "[https://example.com/assets/detective_ref.png](https://example.com/assets/detective_ref.png)", "weight": 0.9},
        {"type": "audio", "url": "[https://example.com/assets/rain_ambience.wav](https://example.com/assets/rain_ambience.wav)"}
    ]
)

print(f"Task ID: {response.id} | Video URL: {response.output_url}")
