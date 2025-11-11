# 🍌 nanoBanana Prompts

A curated collection of high-impact prompts for **nanoBanana**, organized by use case and difficulty level.
Use this repo to quickly find reliable prompts for experimenting, benchmarking, or building on top of nanoBanana.

---

## ✨ What is this repo?

This repository collects:

- **Battle-tested prompts** that consistently produce strong results.
- **Themed prompt sets** for coding, writing, analysis, productivity, and more.
- **Prompt patterns** (templates) you can adapt to your own projects.
- **Usage examples** so you can see expected inputs and outputs before you run them.

> ⚠️ Note: This repo is *not* affiliated with the creators of nanoBanana (unless you are 😉). It’s just a community-style collection.

---

## 📁 Repository structure

```text
.
├── prompts/
│   ├── general.md
│   ├── coding.md
│   ├── writing.md
│   ├── analysis.md
│   └── experimental.md
├── examples/
│   ├── coding-examples.md
│   ├── writing-examples.md
│   └── chains-and-workflows.md
├── CONTRIBUTING.md
└── LICENSE
```

- `prompts/` – The main prompt library, grouped by category.
- `examples/` – Example conversations, workflows, or chained prompts.
- `CONTRIBUTING.md` – Guidelines for submitting prompts.
- `LICENSE` – MIT License for the repo.

---

## 🧠 How prompts are formatted

Each prompt follows a simple, consistent format:

```markdown
## Prompt Name

**Category:** coding / writing / analysis / system / other  
**Difficulty:** easy / medium / advanced  
**Goal:** Short description of what this prompt is meant to achieve.

**Prompt:**

```text
[Put the actual prompt here – including any instructions, roles, or constraints.]
```

**Tips:**
- [Optional] Notes on how to tweak or extend the prompt.
- [Optional] Known limitations or gotchas.
```

This keeps prompts easy to read, compare, and search.

---

## 🚀 Getting started

1. **Clone the repo**

   ```bash
   git clone https://github.com/<your-username>/Best-NanoBanana-Prompts.git
   cd Best-NanoBanana-Prompts
   ```

2. **Browse prompts**
   Open the `prompts/` directory and copy any prompt into your nanoBanana interface (CLI, web UI, API client, etc.).

3. **Adapt to your workflow**
   Customize examples with your domain, style, or constraints. Combine multiple prompts into a workflow for complex tasks.

---

## 🤝 Contributing

Contributions are welcome! You can help by:

- Adding new high-quality prompts.
- Improving descriptions, structure, or examples.
- Translating prompts into other languages (while keeping intent intact).

### Basic guidelines

- One prompt (or focused set) per pull request is ideal.
- Follow the formatting template in the **How prompts are formatted** section.
- Test prompts with nanoBanana at least once and document notable behavior.
- Avoid including sensitive or private data.

For more detail, read [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 📊 Roadmap ideas

- Add prompt benchmarking results across different tasks.
- Create JSON/YAML exports for programmatic prompt loading.
- Add community-curated prompt packs for specific industries.

If you have ideas, open an issue or submit a PR!
