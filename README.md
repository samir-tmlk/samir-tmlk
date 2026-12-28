### Hi, I'm Samir

I study statistics and machine learning at **ENSAE Paris (Institut Polytechnique de Paris)**. I build AI systems, then go looking for the ways they fail.

---

### Youtube4All: YouTube captions, signed by a 3D avatar

<p align="center">
  <a href="https://github.com/samir-tmlk/Youtube4All"><img src="assets/youtube4all.gif" width="800" alt="A 3D avatar signs three short sentences, with each sign highlighted as she performs it: I want to learn more. I understand the story. My friend is happy."></a>
</p>
<p align="center"><sub>Three sample sentences I chose, signed with my best method to date.</sub></p>

[**Youtube4All**](https://github.com/samir-tmlk/Youtube4All) is my prototype of a Chrome extension that turns YouTube captions into sign language.

**How do I test the signs?** I trained a model on videos of real people to recognize 2,301 signs, then made it watch the avatar copy 65 recordings it wasn't trained on. This is how often the right sign was in its five best guesses:

| | Right sign in the top 5 |
| :--- | :---: |
| Avatar, my first motion capture method | 74% |
| **Avatar, my current method** | **92%** |
| The original human videos | 97% |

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

---

### Work for clients

I also work as a freelance AI engineer. The client and the code stay private, but here is the kind of thing I build:

- An app that helps a small team draft, review and schedule its content with an LLM.
- A pipeline that generates short narrated videos with captions.
- A way to rank candidates by comparing them head to head, instead of relying only on an average score.

---

### Other questions I've worked on

- **Did going back to 90 km/h cost lives on French roads?** Not proven, and [we show why](https://github.com/heloisegonon/projet-80kmh). *(team project)*
- **What is the shortest route if you get tired on the way?** [Our A\* search](https://github.com/samir-tmlk/Shortest-Path-With-Fatigue) is 8 to 9× faster than Dijkstra when fatigue is high, and 7% slower when there is none. *(team of 2)*
- **Does step-by-step reasoning help small LLMs equally in every language?** In progress: 588 questions, 8 languages. *(ENSAE × Devoteam, team of 4)*

### Away from the keyboard

15 years of football (team captain). 10 years of judo. Chess. I speak French, English, Spanish and Arabic (more specifically Darija 🇲🇦).

<sub>Avatar motion on this page: captured with SAM 3D Body (Meta) and WiLoR from recordings in ASL Citizen (Microsoft Research), for non-commercial research. Avatar: modified Meta Momentum Human Rig (Apache 2.0).</sub>
