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

## [Only Studio](https://github.com/DenisMekh/Only-Studio) &nbsp; <a href="https://github.com/DenisMekh/Only-Studio/releases/latest"><img src="https://raw.githubusercontent.com/DenisMekh/Only-Studio/main/docs/release.svg" width="302" alt="Latest Only Studio release and MCP tool count"></a>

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

I combined the UMBRA watch scene with a WebGL preview of First Light for this **Studio 9** film. Listen for the click of the crown. The score drops out for 18 frames to make room for it.

**What if the crown turns eight frames later?** The [timing test](https://github.com/DenisMekh/Only-Studio/blob/v9.0.0/tests/test_workflow9.py#L72-L92) checks that the click and the pause in the music move with it while the original timeline stays intact. The [export test](https://github.com/DenisMekh/Only-Studio/blob/v9.0.0/tests/test_workflow9.py#L242-L269) checks the MP4 and its audio tracks, then confirms that an identical request reuses the same file.

<p align="center">
  <a href="https://github.com/DenisMekh/Only-Studio/blob/main/docs/english.md#five-product-scenes"><img src="https://raw.githubusercontent.com/DenisMekh/Only-Studio/media/collection.webp" width="880" alt="LUMEN in emerald glass, TONE in brushed aluminium and ORBIT in copper with a marbled core."></a>
</p>

<p align="center">
  <a href="https://github.com/DenisMekh/Only-Studio/blob/main/docs/english.md#install-in-codex"><b>Install in Codex</b></a> · <a href="https://github.com/DenisMekh/Only-Studio/blob/main/docs/english.md#standalone-mode">Try TONE</a> · <a href="https://github.com/DenisMekh/Only-Studio/blob/main/plugins/only-studio/skills/only-studio/references/catalog.md">MCP catalog</a> · <a href="https://github.com/DenisMekh/Only-Studio/blob/main/LICENSE">Personal use license</a>
</p>

## [BrandRadar](https://github.com/DenisMekh/BrandRadar) · Brand monitoring

<p align="center">
  <a href="https://raw.githubusercontent.com/DenisMekh/DenisMekh/1312a088c8105533ca7d3f164ea308ae73cfb096/brandradar.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/DenisMekh/DenisMekh/1312a088c8105533ca7d3f164ea308ae73cfb096/brandradar.jpg">
      <img src="https://raw.githubusercontent.com/DenisMekh/DenisMekh/1312a088c8105533ca7d3f164ea308ae73cfb096/brandradar.webp" width="880" alt="Three reports of a login failure converge into one story, then a spike triggers a Telegram alert.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/DenisMekh/DenisMekh/1312a088c8105533ca7d3f164ea308ae73cfb096/brandradar.mp4"><b>Download the film with sound ↓</b></a> · 12 s · MP4 · <a href="https://github.com/DenisMekh/BrandRadar#ml-models">Inspect the models</a>
</p>

**Three reports. How many incidents?** In this example, a web article, an RSS item and a Telegram post describe the same login outage. BrandRadar uses ruBERT to assess relevance and sentiment. SBERT and HDBSCAN group similar reports, while a separate detector looks for shifts in sentiment.

## [Lotty](https://github.com/DenisMekh/Lotty-A-B-testing-platform) · A/B testing

<p align="center">
  <a href="https://raw.githubusercontent.com/DenisMekh/DenisMekh/fc321607ccff61a9949b673403b43ccad898f071/lotty.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/DenisMekh/DenisMekh/fc321607ccff61a9949b673403b43ccad898f071/lotty.jpg">
      <img src="https://raw.githubusercontent.com/DenisMekh/DenisMekh/fc321607ccff61a9949b673403b43ccad898f071/lotty.webp" width="880" alt="One visitor follows path A twice while the experiment settings stay the same.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://raw.githubusercontent.com/DenisMekh/DenisMekh/fc321607ccff61a9949b673403b43ccad898f071/lotty.mp4"><b>Download the film with sound ↓</b></a> · 12 s · MP4 · <a href="https://github.com/DenisMekh/Lotty-A-B-testing-platform/tree/main/docs/architecture">Explore the architecture</a>
</p>

**What will a returning visitor see?** With the same user ID and experiment settings, Lotty assigns the same variant on both visits. The platform links events to that decision and monitors safety thresholds. [Run the test scenarios ↗](https://github.com/DenisMekh/Lotty-A-B-testing-platform/blob/main/demo/MANUAL_REQUIRED.md)

<sub>Both films use illustrative data to show how the systems work.</sub>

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
