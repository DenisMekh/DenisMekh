<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/header-dark-still.svg">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/header-light-still.svg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg">
    <img src="./assets/header-light.svg" width="880" alt="Denis Mekhnetsov — AI-Native Engineer">
  </picture>
</p>

**I’m an AI Engineer building tools that let agents check their work.** My latest project, [Only Studio](https://github.com/DenisMekh/Only-Studio), lets an agent direct a 3D scene, revise a shot and verify the exported film.

I build backend services and internal developer tools at **T-Bank** and study computer science at **HSE University**.

[**Talk to me about AI engineering roles or collaborations ↗**](https://t.me/DenisMekhnetsov) · [All repositories](https://github.com/DenisMekh?tab=repositories)

## [Only Studio 9.0](https://github.com/DenisMekh/Only-Studio) · 3D filmmaking in Codex

<p align="center">
  <a href="https://raw.githubusercontent.com/DenisMekh/Only-Studio/media/only-studio-9.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/DenisMekh/Only-Studio/media/only-studio-9.jpg">
      <img src="https://raw.githubusercontent.com/DenisMekh/Only-Studio/media/only-studio-9.webp" width="880" alt="Only Studio 9. The camera moves through the 9 to a watch crown. An eclipse crosses the dial, then the case opens to reveal the movement.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/DenisMekh/Only-Studio/media/only-studio-9.mp4"><b>Download the film with sound ↓</b></a> · 12 s · MP4 · <a href="https://github.com/DenisMekh/Only-Studio/blob/main/docs/english.md#one-frame-two-lighting-setups">Compare two lighting setups</a>
</p>

For this film, I combined UMBRA shots with a WebGL preview of First Light. [Studio 9.0](https://github.com/DenisMekh/Only-Studio/releases/tag/v9.0.0) synthesized the music and sound effects locally. Listen for the 18-frame pause in the score as the crown clicks.

**What if the crown turns eight frames later?** The [timing test](https://github.com/DenisMekh/Only-Studio/blob/v9.0.0/tests/test_workflow9.py#L72-L92) checks that the click and the pause in the music move with it while the original timeline stays intact. The [export test](https://github.com/DenisMekh/Only-Studio/blob/v9.0.0/tests/test_workflow9.py#L242-L269) checks the MP4 and its audio tracks, then confirms that an identical request reuses the same file.

<p align="center">
  <a href="https://github.com/DenisMekh/Only-Studio/blob/main/docs/english.md#standalone-mode"><img src="./assets/only-studio/scenes.webp" width="880" alt="Frames from three Only Studio demos. LUMEN, a perfume bottle in widescreen. TONE, headphones in portrait. ORBIT, a square kinetic sculpture."></a>
</p>

<p align="center">
  <a href="https://github.com/DenisMekh/Only-Studio/blob/main/docs/english.md#install-in-codex"><b>Install in Codex</b></a> · <a href="https://github.com/DenisMekh/Only-Studio/blob/main/docs/english.md#standalone-mode">Try TONE</a> · <a href="https://github.com/DenisMekh/Only-Studio/blob/main/plugins/only-studio/skills/only-studio/references/catalog.md">89 MCP tools</a> · <a href="https://github.com/DenisMekh/Only-Studio/blob/main/LICENSE">Personal use license</a>
</p>

## More projects

<p align="center">
  <a href="https://github.com/DenisMekh/BrandRadar"><img src="./assets/BrandRadar.svg" width="378" alt="BrandRadar — NLP and brand monitoring with ruBERT, SBERT and DBSCAN"></a>
  <a href="https://github.com/DenisMekh/Lotty-A-B-testing-platform"><img src="./assets/Lotty.svg" width="378" alt="Lotty — A/B testing with Go, PostgreSQL and Grafana"></a>
</p>

**BrandRadar · Is one story spreading, or are there dozens of incidents?**  
BrandRadar groups similar posts across news sites, RSS feeds and Telegram using SBERT embeddings and DBSCAN. Two ruBERT models check whether each mention is relevant and how it portrays the brand. [Inspect the models ↗](https://github.com/DenisMekh/BrandRadar#ml-models)

**Lotty · Will the same user see the same variant tomorrow?**  
Lotty assigns users deterministically, links events to the variant they saw, and monitors safety thresholds during an experiment. [Run the test scenarios ↗](https://github.com/DenisMekh/Lotty-A-B-testing-platform/blob/main/demo/MANUAL_REQUIRED.md) · [Architecture](https://github.com/DenisMekh/Lotty-A-B-testing-platform/tree/main/docs/architecture)

## Engineering stack

<img src="./assets/agents.svg" width="18" align="absmiddle" alt=""> **Agents** · Claude, OpenAI API, Codex, MCP, agent harnesses and tool calling

<img src="./assets/retrieve.svg" width="18" align="absmiddle" alt=""> **Retrieval & ML** · RAG, embeddings, semantic search, BERT, clustering

<img src="./assets/code.svg" width="18" align="absmiddle" alt=""> **Services** · Python, Go, Kotlin, Java, FastAPI, gRPC, REST

<img src="./assets/data.svg" width="18" align="absmiddle" alt=""> **Data** · PostgreSQL, ClickHouse, Redis, Kafka

<img src="./assets/ops.svg" width="18" align="absmiddle" alt=""> **Operations** · Docker, Kubernetes, CI/CD, Prometheus, Grafana

## GitHub activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/DenisMekh/DenisMekh/output/github-snake-dark.svg">
    <img src="https://raw.githubusercontent.com/DenisMekh/DenisMekh/output/github-snake.svg" width="880" alt="A year of GitHub contributions animated by a snake crossing the calendar">
  </picture>
</p>

<details>
<summary>Activity totals and languages in public repositories</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/stats-dark.svg">
    <img src="./profile/stats-light.svg" width="440" alt="Automatically updated GitHub activity statistics">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile/languages-dark.svg">
    <img src="./profile/languages-light.svg" width="360" alt="Languages in public, non-fork repositories">
  </picture>
</p>

<sub>Updated daily by GitHub Actions. Language shares reflect code in public, non-fork repositories. Contribution animation by <a href="https://github.com/Platane/snk">snk</a>.</sub>

</details>
