# Hi, I'm Samir

I study statistics and machine learning at **ENSAE Paris (Institut Polytechnique de Paris)**. I build AI systems, then go looking for the ways they fail.

[**Connect with me on LinkedIn →**](https://www.linkedin.com/in/samir-tamlakoutan) &nbsp;·&nbsp; [**samir.tmlk@gmail.com**](mailto:samir.tmlk@gmail.com)

<p>
  <img src="https://img.shields.io/badge/Python-1f6feb?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-3f60e6?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/ONNX-5b50e0?style=flat-square&logo=onnx&logoColor=white" alt="ONNX">
  <img src="https://img.shields.io/badge/FastAPI-8250df?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/TypeScript-a63fb8?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Three.js-bf3989?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js">
</p>

<img src="assets/line.svg" width="100%" alt="Illustration: a line separates blue dots from pink squares, and the four on the wrong side are circled.">
<p align="center"><sub>A model draws its line. The circled ones are where it fails, and where I start looking.</sub></p>

## <img src="assets/icon-play.svg" width="26" align="absmiddle" alt=""> Youtube4All: YouTube captions, signed by a 3D avatar

<p align="center">
  <a href="https://github.com/samir-tmlk/Youtube4All"><img src="assets/youtube4all.gif" width="800" alt="A 3D avatar signs three short sentences, with each sign highlighted as she performs it: I want to learn more. I understand the story. My friend is happy."></a>
</p>
<p align="center"><sub>Three sample sentences I chose, signed with my best method to date.</sub></p>

[**Youtube4All**](https://github.com/samir-tmlk/Youtube4All) is my prototype of a Chrome extension that turns YouTube captions into sign language. What I built:

- <img src="https://img.shields.io/badge/Machine_learning-1f6feb?style=flat-square" alt="Machine learning" align="absmiddle"> a model that recognizes 2,301 signs. On 32,756 videos of 11 people it had never seen, the right sign is in its five best guesses 88% of the time.
- <img src="https://img.shields.io/badge/Computer_vision-8250df?style=flat-square" alt="Computer vision" align="absmiddle"> a pipeline that copies a sign from a video of a real signer onto the 3D avatar.
- <img src="https://img.shields.io/badge/Software-bf3989?style=flat-square" alt="Software" align="absmiddle"> the Chrome extension, the 3D avatar player, and the API that translates captions with an LLM.

**How do I test the signs?** I made that same model watch the avatar copy 65 recordings it wasn't trained on. This is how often the right sign was in its five best guesses:

| | | Right sign in the top 5 |
| :--- | :--- | :---: |
| Avatar, my first motion capture method | <img src="assets/bar-first.svg" width="240" alt=""> | 74% |
| **Avatar, my current method** | <img src="assets/bar-current.svg" width="240" alt=""> | **92%** |
| The original human videos | <img src="assets/bar-human.svg" width="240" alt=""> | 97% |

The avatar on this page uses the current method. Those signs aren't in the download, because the dataset they are copied from can't be redistributed. The ones you can download come from the first method, or were written in code.

### Your turn: can you read these two?

| Sign 1 | Sign 2 |
| :---: | :---: |
| <img src="assets/sign-1.gif" width="380" alt="A 3D avatar performs one ASL sign. The answer is below."> | <img src="assets/sign-2.gif" width="380" alt="A 3D avatar performs another ASL sign. The answer is below."> |

<details>
<summary><b>Show the answers, and what my model said</b></summary>

<br>

1. **ELEPHANT.** A smaller model I trained on 250 signs said ELEPHANT. ✅
2. **THANK YOU.** The same model said EVERY, with 68% confidence. ❌

Do you sign? If anything here looked wrong to you, [please tell me](https://github.com/samir-tmlk/Youtube4All/issues/new?title=Sign%20feedback). A model can't replace that.

</details>

## <img src="assets/icon-search.svg" width="26" align="absmiddle" alt=""> Other questions I've worked on

- **Did going back to 90 km/h cost lives on French roads?** Not proven, and [we show why](https://github.com/heloisegonon/projet-80kmh). *(team project)*<br><img src="https://img.shields.io/badge/natural_experiment-1f6feb?style=flat-square" alt="natural experiment"> <img src="https://img.shields.io/badge/difference--in--differences-1f6feb?style=flat-square" alt="difference-in-differences"> <img src="https://img.shields.io/badge/data_validation-1f6feb?style=flat-square" alt="data validation">
- **What is the shortest route if you get tired on the way?** [Our A\* search](https://github.com/samir-tmlk/Shortest-Path-With-Fatigue) is 8 to 9× faster than Dijkstra when fatigue is high, and 7% slower when there is none. *(team of 2)*<br><img src="https://img.shields.io/badge/graph_algorithms-8250df?style=flat-square" alt="graph algorithms"> <img src="https://img.shields.io/badge/A%2A-8250df?style=flat-square" alt="A*"> <img src="https://img.shields.io/badge/benchmarking-8250df?style=flat-square" alt="benchmarking"><br><br><img src="assets/race.svg" width="100%" alt="Illustration: a pink traveller takes the short, steep road and slows down; a blue one takes a longer, flat road and arrives first."><br><sub>Pink takes the short, steep road and gets tired. Blue takes the long way round and still arrives first.</sub>
- **Does step-by-step reasoning help small LLMs equally in every language?** In progress: 588 questions, 8 languages. *(ENSAE × Devoteam, team of 4)*<br><img src="https://img.shields.io/badge/LLM_evaluation-bf3989?style=flat-square" alt="LLM evaluation"> <img src="https://img.shields.io/badge/multilingual-bf3989?style=flat-square" alt="multilingual">

## <img src="assets/icon-work.svg" width="26" align="absmiddle" alt=""> Work for clients

I also work as a freelance AI engineer. The client and the code stay private, but here is the kind of thing I build:

- An app that helps a small team draft, review and schedule its content with an LLM.
- A pipeline that generates short narrated videos with captions.
- A way to rank candidates by comparing them head to head, instead of relying only on an average score.

## <img src="assets/icon-ball.svg" width="26" align="absmiddle" alt=""> Away from the keyboard

15 years of football (team captain). 10 years of judo. Chess. I speak French, English, Spanish and Arabic (more specifically Darija 🇲🇦).

<sub>Avatar motion on this page: captured with SAM 3D Body (Meta) and WiLoR from recordings in ASL Citizen (Microsoft Research), for non-commercial research. Avatar: modified Meta Momentum Human Rig (Apache 2.0).</sub>
