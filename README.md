<a href="https://leonhesthaug.com"><img src="assets/hero.jpg" alt="Leon Hesthaug: the lattice reservoir from my thesis, live" width="100%"></a>

<p align="center"><b>ML Engineer · Research · Builder</b> &nbsp;·&nbsp; MSc Computer Science & AI, NTNU<br>
<a href="https://leonhesthaug.com"><b>leonhesthaug.com ↗</b></a> &nbsp;·&nbsp; every project below runs live there, in 3D</p>

---

### 01 · Skavl &nbsp;<sub><i>Ski-touring route planner for Norway</i></sub>

<a href="https://leonhesthaug.com/#skavl"><img src="assets/skavl.jpg" alt="Skavl route to Pilan in Lofoten on 1 m terrain" width="100%"></a>

Pick a start and a summit, and it finds a route through 3D terrain that stays within your limits for steepness and avalanche exposure. iOS and Android.
1 m laser terrain in 3D · 41 000 snow observations train its powder model · daily snow cover from Sentinel-2.

[skavl.app](https://skavl.app) · [App Store](https://apps.apple.com/no/app/id6826615668) · [Google Play](https://play.google.com/store/apps/details?id=ski.anywhere.app)

### 02 · Byrr &nbsp;<sub><i>Weather forecasts for Norway</i></sub>

<a href="https://leonhesthaug.com/#byrr"><img src="assets/byrr.jpg" alt="Byrr forecast over Norway" width="100%"></a>

MET Norway's model plus ECMWF, GFS and AIFS, corrected by machine learning trained on 1 000+ weather stations.
**−30 %** temperature · **−30 %** wind · **−17 %** rain: less error than Yr over the next two days, measured at 1 000+ stations.

[byrr.cloud](https://byrr.cloud) · [Accuracy](https://byrr.cloud/compare) · [API](https://api.byrr.cloud/v1/forecast?lat=59.91&lon=10.75) · [App Store](https://apps.apple.com/no/app/byrr/id6838009261) · [Google Play](https://play.google.com/store/apps/details?id=app.skavl.vaer)

### 03 · Smart-Checkout at Astar &nbsp;<sub><i>Computer vision for self-checkout</i></sub>

<a href="https://leonhesthaug.com/#ngai"><img src="assets/smart-checkout.jpg" alt="Embedding space of one checkout" width="100%"></a>

Each product is detected, tracked through the frames and recognised by its embedding. The dots are the embedding space from one real checkout, with the five products on the receipt.

### 04 · SatGlobe &nbsp;<sub><i>Live 3D tracker for every satellite</i></sub>

<a href="https://leonhesthaug.com/#orbit"><img src="assets/satglobe.jpg" alt="SatGlobe: 16 000 tracked objects" width="100%"></a>

16 000 objects propagated with SGP4 over NASA and Sentinel-2 imagery, with spacecraft models.

[Open SatGlobe](https://satglobe.vercel.app/) · [Code](https://github.com/Leonhest/satglobe)

### 05 · Lattice reservoirs &nbsp;<sub><i>Master's thesis, NTNU, June 2026: how topology shapes computation</i></sub>

<a href="https://leonhesthaug.com/#thesis"><img src="assets/thesis.jpg" alt="The lattice reservoir from the thesis" width="100%"></a>

1. The balance of excitatory and inhibitory links decides how well the lattice performs; how many neighbours each node has matters far less.
2. Small 3×3 tiles, optimised with CMA-ES and replicated across the reservoir, carry over to other lattice sizes and tasks.
3. Alternating projections, a method I made to approach orthogonalisation, increase memory capacity while keeping the lattice sparse.

[Read the thesis (PDF)](https://leonhesthaug.com/assets/papers/hesthaug-2026-lattice-reservoirs.pdf) · [Code](https://github.com/Leonhest/lattice-reservoir-computing) · [Try the model live](https://leonhesthaug.com/#thesis)

### 06 · Estimating astaxanthin in *Haematococcus pluvialis* &nbsp;<sub><i>Paper, NTNU, 2023</i></sub>

<a href="https://leonhesthaug.com/#papers"><img src="assets/astaxanthin.jpg" alt="Microalgae cells, coloured by astaxanthin" width="100%"></a>

Predicts the astaxanthin concentration of a microalgae culture from microscope images. A Circular Hough Transform finds each alga, ResNet18 extracts features and an SVR predicts the concentration. **R² 0.92.**
N. H. Brand, L. E. Hesthaug, C. Gran, T. H. Gudvangen · data from FjordAlg · [PDF](https://leonhesthaug.com/assets/papers/astaxanthin-cnn-svr.pdf)

### 07 · Mesh routing for *disaster areas* &nbsp;<sub><i>Paper, NTNU, 2023</i></sub>

<a href="https://leonhesthaug.com/#papers"><img src="assets/mesh.jpg" alt="Phones forming a mesh network" width="100%"></a>

A comparison of three routing protocols, DSR, AODV and OLSR, for mobile wireless mesh networks that phones form when the regular network is down.
L. E. Hesthaug, T. H. Gudvangen · [PDF](https://leonhesthaug.com/assets/papers/mesh-routing-dsr-aodv-olsr.pdf)

### 08 · hivemind &nbsp;<sub><i>One shared plan for a team's coding agents</i></sub>

<a href="https://leonhesthaug.com/#hivemind"><img src="assets/hivemind.jpg" alt="hivemind: five agents around one shared plan" width="100%"></a>

When one agent changes something others build on, every other agent hears about it at its next tool call. It syncs through the git remote: no server, no account.

```
npx hivemind-agents install
```

[Code](https://github.com/Leonhest/hivemind)

---

**Also** &nbsp; [hand-scroll](https://github.com/Leonhest/hand-scroll): scroll web pages by pinching in front of the webcam (Chrome extension, MediaPipe, runs locally) · [hackathon-initializer](https://github.com/Leonhest/hackathon-initializer): an agent that claims every hackathon credit for you, in your own accounts.

**Contact** &nbsp; [leon.hesthaug@gmail.com](mailto:leon.hesthaug@gmail.com) · [LinkedIn](https://www.linkedin.com/in/leon-hesthaug-15a93b109/) · [X](https://x.com/leon_hesthaug) · [leonhesthaug.com](https://leonhesthaug.com)
