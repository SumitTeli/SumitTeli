<a href="mailto:teli.sumitme@gmail.com"><img src="assets/desktop.svg" width="100%" alt="An old black and white Mac desktop. Slipstream, my voice agent, opens my work on request: Regent, AICodingRound and my UCLA Health results."></a>

<p><sub>Drawn in code. The voice bar and the green cursor are <a href="https://github.com/SumitTeli/slipstream">Slipstream</a>, the Mac agent I built.</sub></p>

I'm Sumit, a software engineer who builds the whole product: the AI, the backend that keeps it running, and the screen people use.

Most recently I built software for three hospitals at **UCLA Health**. It made supply processing **60–70% faster**, cut item lookups from **3 seconds to 3 milliseconds**, and found **$22.9M** in reprocessable spend.

I'm finishing my M.S. in Computer Science at Cal State Long Beach and **looking for a full-time software or AI engineering job**, starting January 2027, anywhere in the US.

<a href="mailto:teli.sumitme@gmail.com"><img src="assets/email.svg" alt="Email me"></a>&nbsp;<a href="https://www.linkedin.com/in/telisumit"><img src="assets/linkedin.svg" alt="LinkedIn"></a>

<p><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/tools-dark.svg">
  <img src="assets/tools-light.svg" height="40" alt="Python, TypeScript, React, Next.js, FastAPI, PostgreSQL, Swift, Docker, Terraform">
</picture></p>

<br>

## [Regent](https://heyregent.com)

**AI that runs an Instagram account.** It plans the week, writes the scripts, then makes the video with your face and your voice.

<a href="https://heyregent.com"><img src="assets/regent.gif" width="100%" alt="Regent planning a week of posts, writing a script, then making a finished talking video with an AI avatar"></a>

The hard part: one graphics card has to serve every user fairly, and pick up where it left off after a crash.

<details>
<summary><b>How it works</b></summary>
<br>

```mermaid
flowchart LR
  A[Web app<br/>Next.js] --> B[Job queue<br/>PostgreSQL]
  B --> C[Gateway<br/>Fastify]
  C --> D{GPU scheduler<br/>Python}
  D --> E[Voice]
  D --> F[Video]
  D -. when busy .-> G[Cloud GPUs]
  E --> H[Finished reel]
  F --> H
  G --> H
  H --> I[Instagram]
```

- One heavy user can't block everyone else: each person has a limit, and short jobs get their own lane
- When the queue is long, a paid job also runs on a cloud GPU, and whichever finishes first wins
- Late or repeated payment events never charge someone twice

</details>

<br>

## [Slipstream](https://github.com/SumitTeli/slipstream)

**Talk to your Mac and it does the work.** Hold a key, say what you want, let go. Free and open source.

<a href="https://github.com/SumitTeli/slipstream"><img src="assets/slipstream.gif" width="100%" alt="Slipstream finding flights to Tokyo from a spoken request, then filtering to nonstop"></a>

The hard part: apps don't always do what you expect, so it checks every step and tries another way when one fails.

<details>
<summary><b>How it works</b></summary>
<br>

```mermaid
flowchart LR
  A[Your voice] --> B[Speech to text<br/>on the Mac]
  B --> C[Read the screen]
  C --> D[AI picks a step]
  D --> E{Risky?}
  E -- yes --> F[Ask you first]
  E -- no --> G[Click or type]
  F --> G
  G --> H{Did it work?}
  H -- no --> C
  H -- yes --> I[Done]
```

- Your audio never leaves the Mac
- It reads on-screen text instead of sending screenshots, which keeps it fast
- The safety rules live outside the AI, so a web page can't talk it out of them

</details>

<br>

## [AICodingRound](https://aicodinground.com)

**Practice for coding interviews that allow AI.** You get a real codebase, a real bug and an AI assistant, then a graded report.

<a href="https://aicodinground.com"><img src="assets/aicodinground.png" width="100%" alt="AICodingRound editor showing a double-charge bug, project files and the AI assistant"></a>

Built and launched in 12 days. A campus campaign brought 40 sign-ups in one day.

<br>

## Smaller things

- [**LLM request scheduler**](https://github.com/SumitTeli/accelerator-aware-llm-optimizer): sends each AI request to the worker likely to finish it first
- [**Transformer benchmarks**](https://github.com/SumitTeli/Benchmarking-Transformer-Layers): speed and memory on CPU, NVIDIA and Apple chips, with a paper

<br>

**Hiring?** [Send me an email](mailto:teli.sumitme@gmail.com). I'm happy to walk you through any of this.
