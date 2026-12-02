<p align="center">
  <img src="vantage-mark.svg" width="88" height="88" alt="Vantage">
</p>

<h3 align="center">Vantage</h3>

<p align="center">Pickleball match review from one phone camera.</p>

<p align="center">
  <a href="https://vantage-landing.fly.dev">Website</a> ·
  <a href="https://github.com/nebula-vantage/vantage#try-the-sample-game">Try the sample game</a> ·
  <a href="https://github.com/nebula-vantage/vantage/blob/main/ios/README.md">iPhone app</a> ·
  <a href="https://github.com/nebula-vantage/vantage/blob/main/CONTRIBUTING.md">Contribute</a>
</p>

---

Vantage follows the players and the ball through a match filmed with one fixed
phone, projects them onto a calibrated court to estimate shots, rallies and
landing spots, and pairs the film with an AI coach. Analysis runs on the iPhone
with Core ML, or on a desktop with Python.

### Repositories

| Repository | What's in it |
| --- | --- |
| **[vantage](https://github.com/nebula-vantage/vantage)** | The product: the SwiftUI iPhone app and its VantageKit package, the Python tracking pipeline and local web app, detector training and evaluation, the Core ML tooling, and the TestFlight rollout dashboard. |
| **[website](https://github.com/nebula-vantage/website)** | The landing page at [vantage-landing.fly.dev](https://vantage-landing.fly.dev): a static site served by Caddy on Fly.io, deployed from `main` once its HTML, browser and accessibility checks pass. |
| **[marketing](https://github.com/nebula-vantage/marketing)** | Launch content: social posts and carousels, the 3D reel and explainer, and printable posters. |
| **[.github](https://github.com/nebula-vantage/.github)** | This profile and the default community files every repository inherits. |

### How we work

- **Trunk-based.** Short-lived branches and pull requests into `main`, squash-merged
  with [Conventional Commits](https://www.conventionalcommits.org) titles.
- **Checked before merge.** `main` only takes pull requests that pass the required
  checks: type checking (mypy, strict TypeScript), lint (Ruff, ESLint, SwiftLint,
  pre-commit), unit, parity, browser and accessibility tests, the iOS build with
  warnings as errors, container smoke tests, CodeQL and dependency review.
- **Secure by default.** Secret scanning with push protection, Dependabot updates,
  private vulnerability reporting and a weekly OpenSSF Scorecard.
- **Measured claims.** Accuracy figures name their clip, labels and threshold;
  see the [model card](https://github.com/nebula-vantage/vantage/blob/main/ml/models/pickleball-v1.json).
- **Security.** Report vulnerabilities privately from the affected repository's
  Security tab, as our [security policy](https://github.com/nebula-vantage/.github/blob/main/SECURITY.md) explains.

### Team

Built by Team Nebula at the University of Waterloo: Muneeb Farrukh, Faseeh Irfan,
Derek Li, Peter Wang and Jacob Zhou.
