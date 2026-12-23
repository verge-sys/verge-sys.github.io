# verge-sys.github.io

Static research landing page for **Verge Systems** (`verge-sys`), served at `https://lab.syal.site`.

## Contents

- `index.html` — Single-file static research brief (zero external CDNs, tracking scripts, or third-party assets; inline CSS and vector SVG architecture diagrams).
- `CNAME` — GitHub Pages custom domain binding (`lab.syal.site`).
- `org-profile/README.md` — Draft profile README for `verge-sys/.github/profile/README.md`.

## Research Scope

Verge Systems is an independent systems and autonomous evaluation research group focused on **EvoForge**: a vendor-neutral harness for long-horizon autonomous kernel optimization under deterministic correctness, static compliance, and anti-cheat gates.

## Local Preview

```bash
python3 -m http.server 8080 --directory .
```

Open `http://localhost:8080/index.html`. No build step or dependency installation is required.

## Evidence Boundary

- All empirical telemetry reported on the page is redacted aggregate data from prior evaluation runs on non-CUDA heterogeneous AI accelerators, paired with offline unit and static gate verification (`296/296` tests passing).
- CUDA (NVIDIA V100 / Ampere+) and ROCm/HIP (AMD MI50 / CDNA) target packs are listed as planned public reference suites. No benchmark results are claimed on those GPUs.

## Contact

- Email: `research@syal.site`
- GitHub: `https://github.com/verge-sys`
