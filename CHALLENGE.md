# AI Engineer internship: the challenge

This document is everything you need to know. No prior knowledge of Faber or CAD is assumed. Practical questions (access, budget, setup): hamza@faber.ai.

## About Faber

Faber builds artificial engineers: AI agents that carry out mechanical engineering tasks, so engineers can spend their time on design and judgment. CAD (computer-aided design) is how engineers create precise 3D models of parts. Python libraries such as CadQuery and build123d let an agent build these models with code. STEP is the standard file format for exchanging them between CAD tools.

## The problem

Most mechanical parts still reach a workshop as a 2D drawing, not as a 3D model. Someone has to remodel each one by hand before it can be machined. Your task is to build an agent that does it: a drawing in, a STEP part out. A model is only useful if you can tell when to trust it, and every model call costs money.

<table><tr><th width="50%">The input: an engineering drawing</th><th width="50%">The output: the part in 3D (reference CAD)</th></tr><tr><td><a href="cases/tier1/01/drawing.pdf"><img src="assets/drawing.png" alt="Dimensioned drawing of a flanged bushing — click to open the PDF" width="100%"></a></td><td><img src="assets/reconstruction.png" alt="Isometric view of the same flanged bushing reference STEP" width="100%"></td></tr></table>

## About coding agents

Use Claude Code, Codex or any coding agent as much as you like; we do. You could point a coding agent at this repository, ask it to solve the challenge, and get a good score without understanding much.

**So the score is not what we grade.** In the review we look at how you worked: the choices you made and why, what you trusted and what you checked, and what you think is wrong with your own solution. Above all, how you iterated: for each experiment you ran, what you expected, what you observed, what you concluded, and how that decided the next one.

To show us how you worked, keep a `JOURNAL.md`: the thread of your work with your coding agent, what you asked it, where it was wrong and how you noticed, and the decisions you made. The simplest way is to ask your agent to update it at the end of each session, then correct it yourself.

## What you deliver

1. **An agent that turns a drawing into a STEP part.** Start from `solve.py`, which makes one model call and stops at the first error. Make the agent more reliable: what it sees, the tools it has, how it checks its own result, when it retries and when it gives up. Your choices; justify them.
2. **An evaluation.** Measure your agent on tiers 1 to 3. Choose your metrics and say why they are the right ones. List the experiments you ran in order: for each one, the hypothesis, the result, and the conclusion you drew from it. Look at the failures, not only the average.
3. **A short write-up, as an HTML page,** presenting your work.
4. **Your `JOURNAL.md`.**

Optional, if you have time and want to: a simple interface, running a batch of drawings in parallel, tier 4. None of these is expected, and none makes up for a weak evaluation.

Keep the scope small. **A few hours is the target; do not spend more than a day.** **Quality over quantity.**

## What we provide

- `solve.py`: a minimal starter that calls a model once, runs its CadQuery script, and exports STEP and PNG. The [README](README.md) explains how to run it; change or replace any part of it.
- `cases/`: 32 engineering drawings with reference STEP parts: eight per tier in tiers 1–3, plus 8 CADGenBench cases in tier 4. Use every sheet of each PDF. We keep three more drawings aside for the review, one per tier in tiers 1–3.

## Practical

- **Budget and model.** We provide an OpenRouter key with **$10** of credit for development and final runs. That is not much on purpose: spend it where it teaches you something. Use only Claude Haiku 5.5 (`anthropic/claude-haiku-5.5`) for your agent, so that every candidate works with the same model.
- **Tools.** Prefer Python CAD libraries such as CadQuery or build123d; neither is required.
- **What to hand in.** Use this GitHub template and keep your repository private. Include instructions to run your agent on one drawing and to reproduce your evaluation. Send hamza@faber.ai a link with access granted, or an archive, the day before your review at the latest.

## The review

One hour with the team, in two parts:

1. **You present your work**: your agent, your evaluation, and how you iterated.
2. **We challenge it together**: we question your choices and your results, and discuss what could be improved and how.

## What we look at

- **Judgment.** The choices you made, the ones you rejected, and why.
- **Method.** How you used your coding agent and your budget, and how you went from a hypothesis to evidence.
- **Critical thinking.** Whether you know where your solution breaks and why, and whether you checked what your agent told you.
- **Understanding.** Whether you can explain clearly how your agent works. You do not need to know every line of code.
- **Communication.** Whether your write-up is clear and honest.

We do not grade the raw score, the size of the code, or polish.

Have fun.
