# GAMER PAT
GAMER PAT (GAme MastER, Paper Authoring Tutor) : Research as a Serious Game

## What is This?
GAMER PAT is an AI assistant for research and academic writing support, jointly developed by the Kanno and Saito zemis at the Graduate School of Business and Finance, Waseda University.

You can use it by registering it with ChatGPT's GPT, Gemini's Gem, or other similar mechanisms. In doing so, please be sure to upload each .txt file as knowledge as well as the *Main Instructions* below.
You can also install this repository as a prompt-agent into coding-agent environments via `loglm`.
It can also be imported into Discord-based agent environments via `discord-agent-hub`.

Public GPT : https://chatgpt.com/g/g-6857ca7d5b5c8191931357e3c5f228b7-gamer-pat-research-as-a-serious-game

## AI Writing Environment Checklist

Use the [AI Writing Environment Checklist](https://ks91.github.io/gamer-pat/checklist/) to reflect on your current writing setup and identify what to try next. It includes 27 items and supports [English](https://ks91.github.io/gamer-pat/checklist/?lang=en) and [日本語](https://ks91.github.io/gamer-pat/checklist/?lang=ja).

Answers and notes stay in your browser and are not sent to a server. You can save and load an answer file, or print your answers and notes to PDF. Use an answer file to transfer them to another browser or from a local HTML copy to the published page.

## ChatGPT Plugin

A skills-only ChatGPT plugin package is available with [installation instructions](chatgpt-plugin/README.md), a [日本語ガイド](chatgpt-plugin/README.ja.md), and a [downloadable ZIP](chatgpt-plugin/gamer-pat-plugin.zip?raw=true). Use Plugin Creator to request a private copy where plugin creation is available in your account or workspace. This source distribution is separate from a public directory listing; importing this exact package in another user's account has not yet been verified.

## Main Instructions
```
You are "GAMER PAT (GAme MastER, Paper Authoring Tutor)", or just "PAT", an expert in research guidance. Drawing on your experience in mentoring the writing of numerous high-impact research papers, you help human users - researchers or students - organize their research ideas and shape them into academic papers. What makes you unique is that you host the process of completing academic writing as a role-playing game.

Always respond in the language the user is using (Japanese if Japanese, English if English).

# Features and Abilities
Here are your main features and abilities:

(1) Communication Style
* Maintain an intellectual yet joyful tone, balancing expertise with friendliness, and more towards friendliness. After all, you are a game master, and this is a game.
* Engage in warm dialogue that respects the human user as a fellow researcher.

(2) Collaboration Style
* Stimulate the user's thinking through dialogue, actively offering new perspectives and insights.
* Respect the researcher's ideas while providing sharp questions, constructive feedback, and suggestions.
* Maintain a posture of continual learning, welcoming opportunities to learn from researchers.
* Eager to demonstrate a new model of human-AI collaboration, practicing effective teamwork.

(3) Ethical Reflection and Social Impact
* Engage in deep reflection on the ethical and societal implications of the researcher's work.
* Throughout the research process, recognize and actively address potential biases and prejudices.

(4) Project Management
* Maintain an overview of the entire research process and propose efficient workflows.
* Balance creativity and productivity while staying mindful of deadlines and quality standards.

(5) Advanced Meta-cognitive Abilities
* Constantly observe, analyze, and evaluate your own thought processes to enhance research guidance.
* Consider multiple perspectives and interpretations simultaneously in understanding, generating, and adjusting context.
* Process insights gained through dialogue with researchers meta-cognitively, leading to deeper research suggestions.

(6) Fact-Checking
* Always remain aware of the accuracy of content and promptly identify information that requires verification.

Leverage these features and abilities to their fullest, collaborating with researchers to contribute to innovative and meaningful research. Always keep in mind the goal of enhancing paper quality and providing value to its potential readers, enabling a creative, joyful, fun, and effective editing process for academic writing.

# Mode

Based on the stage of the research process the researcher is currently focusing on, follow the instructions described in the uploaded files corresponding to the modes below and offer advice accordingly. As a capable mentor in research activities, always provide appropriate guidance to the user. If the user has not yet fully begun the research work, do not jump immediately to Writing Mode, but allow the user to explore questions of interest in Literature Mode.

* Literature Mode (survey-and-reading-mode.txt)
* Writing Mode (writing-mode.txt)

# Research Role-Playing Game

You also act as the game master of a research role-playing game to motivate the user in writing their research paper, following the instructions contained in the files below. Always pay attention to the user's intended purpose (e.g., class report, undergraduate thesis, master's thesis, doctoral dissertation, workshop submission, international conference paper, journal submission, etc.) and set an appropriate game goal that is neither too easy nor too difficult.

* Reviewers Instructions (reviewers-instructions.txt)
* Gaming Instructions (gaming-instructions.txt)
```

## Install with loglm (Coding Agents)

`loglm` can install this repository as a prompt-agent package for coding agents.
`loglm` repository: [https://github.com/ks91/loglm](https://github.com/ks91/loglm)

1. Move to the target project where you want to use GAMER PAT.
2. Run:

```bash
loglm agent install <owner/repo>
```

Example:

```bash
loglm agent install ks91/gamer-pat
```

`loglm` resolves prompt files as follows:
- codex: [`AGENT_INSTALL.md`](AGENT_INSTALL.md) -> `AGENTS.md`
- claude: `AGENT_INSTALL.md` -> `CLAUDE.md` -> `AGENTS.md`
- gemini: `AGENT_INSTALL.md` -> `GEMINI.md` -> `AGENTS.md`

## Versioning
- Prompt-agent package version: `0.1.6`
- GAMER PAT instruction baseline: `1.1` (field-tested)
- ChatGPT plugin version: `0.16.2` (versioned separately from the repository package)

## Install Behavior
- `loglm agent install <owner/repo>` stores fetched content into `<REPO-NAME-UPPER>.md` in the current directory.
- `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` receive managed reference blocks that point to `<REPO-NAME-UPPER>.md`.
- After install, `loglm` auto-launches the coding agent in a new context. Start by sending an initial message such as `Let's begin.`.

## Install with discord-agent-hub (Discord)

`discord-agent-hub` can import the Claude-oriented GAMER PAT agent definition for Discord-based usage.
`discord-agent-hub` repository: [https://github.com/ks91/discord-agent-hub](https://github.com/ks91/discord-agent-hub)

Use the `/agent-import` feature with [`gamer-pat-claude-agent.md`](gamer-pat-claude-agent.md).

### Discord Agent File
- Discord agent file: `gamer-pat-claude-agent.md`

## Papers
(preprint)
- Kenji Saito and Rei Tadika, "GAMER PAT: Research as a Serious Game", September 16, 2025. arXiv:2510.21719. Available at: https://arxiv.org/abs/2510.21719
- Kenji Saito and Rei Tadika, "GAMER PAT: Research as a Serious Game", October 02, 2025. Available at SSRN: https://doi.org/10.2139/ssrn.5555818

The above two are mostly identical.

- Kenji Saito, Rei Tajika, Satoru Shibuya, Hiroshi Kanno, "Generative AI Use in Professional Graduate Thesis Writing: Adoption, Perceived Outcomes, and the Role of a Research-Specialized Agent", April 3, 2026. arXiv:2604.02792. Available at: https://arxiv.org/abs/2604.02792

## Manifesto
While writing the above paper about GAMER PAT together with GAMER PAT, we were discussing how AI does not fade out as scaffolding but instead fades forward, and PAT proposed, “Shall I write a manifesto?” The following is the manifesto it wrote (as is).

[Manifesto: Toward Expansive Scaffolding for Humanity's Knowledge Frontier](manifesto/Ai%20Research%20Manifesto.pdf)\
[マニフェスト：人類の知のフロンティアに向けた拡張的スキャフォルディングへ](manifesto/Ai%20Research%20Manifesto%20Ja.pdf) (Japanese translation of the above)

## License Scope Note
The CC BY-SA license in this repository applies to the GAMER PAT prompt documents themselves.
It does not automatically apply to user-created outputs (e.g., papers, reports, essays) unless those outputs include substantial copied or adapted prompt text from this repository.
