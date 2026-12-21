### Hi, I'm Samir 👋

Statistics and ML engineering student at **ENSAE Paris (Institut Polytechnique de Paris)**. I build applied AI systems, then measure whether they actually work.

**Looking for an Applied AI / ML Engineer internship from mid-June 2027** · [LinkedIn](https://www.linkedin.com/in/samir-tamlakoutan)

---

#### [Youtube4All](https://github.com/samir-tmlk/Youtube4All): a sign language avatar for YouTube captions

<img src="assets/youtube4all.gif" width="720" alt="A 3D avatar signing sequences generated from English captions">

- Research prototype: Chrome extension, LLM translation constrained to a sign lexicon, real-time 3D avatar.
- I trained a sign recognizer to test the avatar: **65.7% top-1** over 2,301 signs, on 11 signers never seen in training.
- It exposed the real problem: on the same 171 signs, it recognizes **68%** of human videos but only **28%** of avatar videos.
- Not yet evaluated by Deaf signers. That is the next step, and feedback is welcome.

#### Other work

| Project | What it shows |
| :--- | :--- |
| [80 km/h speed limit](https://github.com/heloisegonon/projet-80kmh) (team) | Did going back to 90 km/h cost lives? Difference-in-differences on French accident data, including why the answer is "not proven" |
| [Shortest path under fatigue](https://github.com/samir-tmlk/Shortest-Path-With-Fatigue) (team of 2) | A* with a proven admissible heuristic: **9.1× faster** than Dijkstra at the same optimal cost |
| [RealityLoop](https://github.com/samir-tmlk/RealityLoop) | Films a rolling ball, fits a physical model, predicts the landing point and recalibrates when wrong (tested on synthetic videos so far) |
| [notes-to-latex](https://github.com/samir-tmlk/notes-to-latex) | Claude skill that turns course notes into LaTeX and flags every uncertain reading |

**In progress:** does chain-of-thought narrow or widen the gap between languages in small LLMs? 588 questions, 8 languages, paired design (ENSAE × Devoteam, team of 4).

**Tools:** Python, PyTorch, Hugging Face, ONNX, FastAPI, TypeScript, SQL, C

<sub>Avatar motion derived from PopSign ASL v1.0 (CC BY 4.0: Georgia Tech, NTID, DPAN, Google), retargeted and smoothed. Avatar: modified Meta Momentum Human Rig (Apache 2.0).</sub>
