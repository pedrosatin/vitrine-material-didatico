# Teaching material showcase

One page with the labs, tools and exams I created for Software Engineering classes at UniCesumar. Every item was used in class and has public code or a live page.

**[Open the showcase](https://pedrosatin.github.io/vitrine-material-didatico/)**. The page is in Brazilian Portuguese.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/home-dark.png">
  <img src="docs/img/home-light.png" alt="Showcase page listing the class materials as cards">
</picture>
</p>

| Material | Open | Code |
|---|---|---|
| Software process with agents | | [processo-software-agentes](https://github.com/pedrosatin/processo-software-agentes) |
| Agent process lab in Dify | [Live page](https://pedrosatin.github.io/laboratorio-processo-agentes/) | [laboratorio-processo-agentes](https://github.com/pedrosatin/laboratorio-processo-agentes) |
| Tool calling runtime in the browser | [Live page](https://pedrosatin.github.io/runtime-tool-calling/) | [runtime-tool-calling](https://github.com/pedrosatin/runtime-tool-calling) |
| Prompt injection lab | [Live page](https://pedrosatin.github.io/laboratorio-prompt-injection/) | [laboratorio-prompt-injection](https://github.com/pedrosatin/laboratorio-prompt-injection) |
| Pull request diff extractor | [Live page](https://pedrosatin.github.io/pr-diff-extractor/) | [pr-diff-extractor](https://github.com/pedrosatin/pr-diff-extractor) |
| Course MCP servers | [Guitar Study](https://pedrosatin.github.io/guitar-study/), the journal's domain | [mcp-pokeapi](https://hub.docker.com/r/psatin/mcp-pokeapi) and [mcp-diario-violao](https://hub.docker.com/r/psatin/mcp-diario-violao) on Docker Hub |
| 2024 Web Programming exam | [Live page](https://pedrosatin.github.io/prova-ibge-noticias/) | [prova-ibge-noticias](https://github.com/pedrosatin/prova-ibge-noticias) |

<details>
<summary>How the page is built and published</summary>

`index.html` is the whole page: HTML and CSS in a single file, no JavaScript, no CDN, no
framework, and no external font. `og.png` is the 1200x630 share image used by the Open Graph tags. Light and dark themes follow `prefers-color-scheme`, in a
single column that adapts down to phone width.

There is no build step. Opening the file in a browser already shows the final result.

Public repository `pedrosatin/vitrine-material-didatico`, with GitHub Pages served from the
`main` branch, `/ (root)` folder, via the workflow in `.github/workflows/pages.yml`. The address
is `https://pedrosatin.github.io/vitrine-material-didatico/`. Committing and pushing to `main`
is enough; deployment is automatic.

</details>

<details>
<summary>Adding a new material</summary>

When publishing a new artifact, copy an existing `<section class="card">` block and keep the
same structure: teaching problem, what it is, stack, and links. The page states nothing that
isn't verifiable in the corresponding repository. No estimated metrics, no student counts, and
no unmeasured results.

</details>

## Contributing

Suggestions and corrections are welcome via
[issues](https://github.com/pedrosatin/vitrine-material-didatico/issues).

Made by [@pedrosatin](https://github.com/pedrosatin). MIT, see [LICENSE](LICENSE).
