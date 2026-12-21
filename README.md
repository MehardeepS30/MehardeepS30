<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/handwriting-dark.svg">
    <img src="assets/handwriting-light.svg" alt="Handwritten: print(&quot;O KIVE AA SINGH??!&quot;)" width="420">
  </picture>
</p>

<h1 align="center">Mehardeep Singh</h1>

<p align="center">
  Computer Engineering at Thapar Institute of Engineering and Technology &nbsp;·&nbsp; B.E. 2028<br>
  I build machine-learning models and LLM agents, and I care most about whether their results can be trusted.
</p>

<p align="center">
  <a href="https://mehardeeps30.github.io/apex/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-apex-dark.svg"><img src="assets/button-apex-light.svg" alt="Play with Apex in your browser" height="40"></picture></a>
  &nbsp;
  <a href="https://leetcode.com/u/MannuKid/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/button-leetcode-dark.svg"><img src="assets/button-leetcode-light.svg" alt="LeetCode: MannuKid" height="40"></picture></a>
</p>

<br>

**Machine learning** &nbsp; Medical imaging and sensor time series, with Grad-CAM and SHAP treated as part of evaluation.<br>
**LLM engineering** &nbsp; An MCP server, tool-calling agents and a multi-agent pipeline, built on typed and validated tool interfaces.<br>
**Foundations** &nbsp; Data structures and algorithms in C++, databases and computer networks.

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MehardeepS30/apex"><img src="assets/cover-apex.webp" alt="Apex: a car that learned to drive from sensors and from pixels" width="100%"></a>
      <h3><a href="https://github.com/MehardeepS30/apex">Apex</a></h3>
      A 2D car that teaches itself to race: first a 210-weight network evolved by a genetic algorithm, then PPO agents that drive from nine distance sensors or straight from camera pixels.
      <br><br>
      <b>100%</b> of 78 drives on tracks it never trained on, and a browser playground where you draw the track.
      <br><br>
      <code>Python</code> <code>PyTorch</code> <code>PPO</code> <code>Neuroevolution</code> <code>JavaScript</code>
      <br><br>
      <a href="https://github.com/MehardeepS30/apex">Code</a> &nbsp;·&nbsp; <a href="https://mehardeeps30.github.io/apex/">Live playground</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MehardeepS30/brain-tumor-mri-classification"><img src="assets/cover-mri.webp" alt="Brain tumour MRI classifier with Grad-CAM overlays for glioma, meningioma, no tumour and pituitary" width="100%"></a>
      <h3><a href="https://github.com/MehardeepS30/brain-tumor-mri-classification">Brain tumour MRI classification</a></h3>
      A scratch CNN against a fine-tuned EfficientNet-B0, on a leakage-free split built with perceptual hashing and group-aware stratification.
      <br><br>
      Macro recall <b>0.803 → 0.916</b> on 612 untouched test images; Grad-CAM exposed a real resolution shortcut.
      <br><br>
      <code>Python</code> <code>PyTorch</code> <code>EfficientNet</code> <code>Grad-CAM</code> <code>pytest</code>
      <br><br>
      <a href="https://github.com/MehardeepS30/brain-tumor-mri-classification">Code</a> &nbsp;·&nbsp; <a href="https://github.com/MehardeepS30/brain-tumor-mri-classification/releases/tag/v1.0.0">v1.0.0 release</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/MehardeepS30/nyayatrack"><img src="assets/cover-nyayatrack.webp" alt="NyayaTrack dashboard: the case register" width="100%"></a>
      <h3><a href="https://github.com/MehardeepS30/nyayatrack">NyayaTrack</a></h3>
      A judiciary case-management desktop app on a 12-table Oracle database: case registration, hearings, verdicts, priority ranking and delay analytics.
      <br><br>
      Plain JDBC with PL/SQL procedures and a trigger, no frameworks, and <b>96</b> JUnit tests.
      <br><br>
      <code>Java</code> <code>JavaFX</code> <code>JDBC</code> <code>Oracle</code> <code>PL/SQL</code>
      <br><br>
      <a href="https://github.com/MehardeepS30/nyayatrack">Code</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/MehardeepS30/archer"><img src="assets/cover-archer.webp" alt="ARCHER flags an admin route that lacks the authorization its peer routes have" width="100%"></a>
      <h3><a href="https://github.com/MehardeepS30/archer">ARCHER</a></h3>
      A team research prototype that statically analyses Actix-Web apps, groups comparable routes and flags the ones missing authorization their peers have.
      <br><br>
      Cross-file handler resolution with evidence for every finding, in terminal or JSON reports.
      <br><br>
      <code>Rust</code> <code>syn</code> <code>clap</code> <code>serde</code>
      <br><br>
      <a href="https://github.com/MehardeepS30/archer">Code</a>
    </td>
  </tr>
</table>

## Also built

| Project | What it does | Built with |
|---|---|---|
| **GitHub MCP server** | 49 typed tools for issues, pull requests, reviews, branches and CI, with human confirmation before destructive writes; 373 tests on three operating systems | Python · MCP · REST · GraphQL |
| **Multi-agent research pipeline** | Planning → parallel retrieval → synthesis → delivery, with Pydantic-validated hand-offs between agents | Python · Pydantic · async |
| **Task-planning agent** | An agent loop written directly on the Chat Completions API, with no framework | Python · JSON Schema |
| **Turbofan remaining-life prediction** | Seven sequence models benchmarked on NASA C-MAPSS; BiGRU best at RMSE 16.87, explained with SHAP | Deep learning · SHAP |

## Tech stack

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
    <img src="assets/stack-light.svg" alt="Core stack: Python, C++, Java, Rust, PyTorch, scikit-learn, NumPy, pandas, Pydantic, MCP, GraphQL, Git, GitHub Actions, pytest" width="640">
  </picture>
</p>

<p align="center">
  <sub><b>Also:</b> C · SQL and PL/SQL · JavaScript · Node.js · Express · MongoDB · XGBoost · Hugging Face · Streamlit</sub><br>
  <sub><b>Learning now:</b> retrieval-augmented generation with FAISS · LangGraph</sub>
</p>

## Arcade

<p align="center">
  <a href="https://leetcode.com/u/MannuKid/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://leetcard.jacoblin.cool/MannuKid?theme=dark&font=Inter&radius=10">
      <img src="https://leetcard.jacoblin.cool/MannuKid?theme=light&font=Inter&radius=10" alt="LeetCode stats for MannuKid: problems solved by difficulty and global rank" width="420">
    </picture>
  </a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MehardeepS30/MehardeepS30/output/leetcode-breakout-dark.svg">
    <img src="https://raw.githubusercontent.com/MehardeepS30/MehardeepS30/output/leetcode-breakout.svg" alt="Breakout played on the MannuKid LeetCode submission calendar" width="100%">
  </picture>
  <sub>Breakout, played on my LeetCode submission calendar</sub>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/MehardeepS30/MehardeepS30/output/pacman-contribution-graph-dark.svg">
    <img src="https://raw.githubusercontent.com/MehardeepS30/MehardeepS30/output/pacman-contribution-graph.svg" alt="Pac-Man eating through the MehardeepS30 contribution graph" width="100%">
  </picture>
  <sub>Pac-Man, played on my GitHub contributions</sub>
</p>

<!--
### Contact

[LinkedIn](https://www.linkedin.com/in/YOUR-HANDLE) &nbsp;·&nbsp; [Email](mailto:YOUR-EMAIL)
-->
