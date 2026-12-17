<!--
TEMPLATE — como usar:
1. Copiar este ficheiro para a raiz do projeto novo.
2. Substituir tudo o que está entre {{chaves}}.
3. Apagar as secções que não se aplicam (marcadas "opcional") e todos os comentários.
4. Cada secção é um <details open>: o leitor pode recolher o que não interessa.
   Para uma secção longa começar fechada, tirar o `open`.
Regra: quem clona o projeto deve conseguir correr "Start Project" sem perguntar nada.
-->

# {{Project name}}

<!-- opcional: badges -->
[![code style: prettier](https://img.shields.io/badge/code_style-prettier-ff69b4.svg?style=flat-square)](https://github.com/prettier/prettier)

<details open>
<summary><h2> :scroll: Overview </h2></summary>

{{One or two sentences: what it does and for whom.}}

**Live demo:** {{https://...}} <!-- opcional -->

<!-- opcional: ![Screenshot](docs/screenshot.png) -->

</details>

<details open>
<summary><h2> :sparkles: Features </h2></summary>

- {{Feature 1}}
- {{Feature 2}}
- {{Feature 3}}

</details>

<details open>
<summary><h2> :desktop_computer: Start Project </h2></summary>

Requires {{Node.js 24 (see `.nvmrc`) / Docker / PHP 8.4}}.

First clone the project:

```bash
git clone https://github.com/walternascimentobarroso/{{repo}}.git
cd {{repo}}
```

Create the environment file:

_:bulb: NOTE: Before the next step, check the variables in the `.env` file_

```bash
cp .env.example .env
```

Build and run:

```bash
{{make build}}
```

_:bulb: NOTE: If the project is already built, just run `{{make up}}`_

Open {{http://localhost:3000}}.

</details>

<details open>
<summary><h2> :key: Environment Variables </h2></summary> <!-- opcional -->

| Variable      | Description        | Required |
| ------------- | ------------------ | -------- |
| `{{API_KEY}}` | {{What it is for}} | yes      |

</details>

<details open>
<summary><h2> :keyboard: Commands </h2></summary>

| Command      | Description          |
| ------------ | -------------------- |
| `make dev`   | {{Start dev server}} |
| `make test`  | {{Run tests}}        |
| `make build` | {{Production build}} |

Run `make` to list every command.

</details>

<details open>
<summary><h2> :octocat: GitFlow </h2></summary> <!-- opcional -->

```bash
git flow init
```

After init with git flow, use feature for new features:

```bash
git flow feature start new-feature
```

Now, start committing on your feature. When done, use:

```bash
git flow feature finish new-feature
```

</details>

<details open>
<summary><h2> :hammer_and_pick: Tools </h2></summary>

- [GIT](https://git-scm.com/)
  - [GitHub Action](https://github.com/features/actions/)
- [{{Tool}}]({{https://...}})
- [EditorConfig](https://editorconfig.org/)
- [VSCode](https://code.visualstudio.com/)
  - [{{Extension}}]({{https://marketplace.visualstudio.com/items?itemName=...}})

</details>

<details open>
<summary><h2> :rocket: Deploy </h2></summary> <!-- opcional -->

{{How and where it is deployed (e.g. GitHub Pages via GitHub Actions on push to `main`).}}

```bash
{{deploy commands, if manual}}
```

</details>

<details open>
<summary><h2> :roller_coaster: Pages and Components </h2></summary> <!-- opcional -->

| **Description** | **Type**              |
| --------------- | --------------------- |
| {{Button}}      | {{Component / Page}}  |

</details>

<details open>
<summary><h2> :open_file_folder: Folder Structure </h2></summary>

```
.
├── .editorconfig
├── .env.example
├── .gitignore
├── LICENSE
├── Makefile
├── README.md
└── {{src/}}
```

</details>

<details open>
<summary><h2> :books: Documentation </h2></summary> <!-- opcional -->

- [{{Architecture}}](docs/architecture.md)
- [{{Decisions (ADR)}}](docs/adr/)

</details>

<details open>
<summary><h2> :world_map: Roadmap </h2></summary> <!-- opcional -->

- [ ] {{Next thing}}

</details>

<details open>
<summary><h2> :memo: License </h2></summary>

The [MIT License](LICENSE) (MIT)

</details>

<details open>
<summary><h2> :smiley_cat: Author </h2></summary>

- [@walternascimentobarroso](https://walternascimentobarroso.github.io/)

</details>

---

Made with &nbsp;❤️&nbsp;
