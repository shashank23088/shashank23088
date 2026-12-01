![Shashank G. Sharma: spiking neural networks and neuromorphic hardware](./header.svg)

> Most neural networks compute on every input, all the time. Brains spend energy only when something changes.
> I work on making silicon behave more like the second kind.

**Researcher, Neuromorphic Computing Lab @ TCS Research** · Kolkata, India
M.Tech CS (AI), IIIT-Delhi

[![Website](https://img.shields.io/badge/site-shashankgsharma.github.io-0d1117?style=flat-square&logo=githubpages&logoColor=white)](https://shashankgsharma.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-shashankgsharma-0d1117?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shashankgsharma)
[![Email](https://img.shields.io/badge/email-shashank.0901sharma%40gmail.com-0d1117?style=flat-square&logo=gmail&logoColor=white)](mailto:shashank.0901sharma@gmail.com)

---

## ⚡ The problem I'm working on

An SNN trained in one framework rarely behaves the same on another chip. Each SDK and each piece of hardware has its own neuron dynamics, quantization and timing, so accuracy leaks at every port.

I'm building a **framework-agnostic deployment pipeline**. It exports trained models through [NIR](https://github.com/neuromorphs/NIR) and applies each target's native calibration, so the model that leaves training is the model that runs on silicon.

```mermaid
flowchart LR
    A["Trained SNN<br/>snnTorch · Sinabs"] --> N(("NIR"))
    N --> L["Lava<br/>Loihi 2"]
    N --> R["Rockpool<br/>Xylo"]
    N --> S["Sinabs<br/>Speck"]
    L --> C{{"per-platform<br/>calibration"}}
    R --> C
    S --> C
    C --> O["Matched accuracy<br/>on hardware"]
```

## 🧠 Membrane state

| | |
|---|---|
| **Now** | Hardware-portable SNN middleware · deploying SNNs on SynSense Xylo |
| **Contributing** | [Open Neuromorphic](https://open-neuromorphic.org) · [`rockpool`](https://github.com/synsense/rockpool) |
| **Previously** | SNNs for EEG motor-imagery classification · image/video processing for crowd energy quantification (published) |
| **Interested in** | spiking networks · neuromorphic hardware · hardware-aware training · EEG-based BCI |

## 🔧 Stack

[![Stack](https://skillicons.dev/icons?i=python,pytorch,cpp,linux,git&theme=dark)](https://skillicons.dev)

`snnTorch` · `Lava` · `Rockpool` · `Sinabs` · `NIR` · `Xylo`

---

<sub>The header is a live spike raster: each row is a neuron and each tick a spike. The amber trace is a leaky integrate-and-fire membrane charging to threshold and resetting.</sub>
