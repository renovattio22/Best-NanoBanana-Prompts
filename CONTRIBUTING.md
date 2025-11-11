# Contributing Guide

Thanks for helping make nanoBanana prompts better for everyone! Follow these guidelines to keep the library consistent and high quality.

## Workflow

1. **Discuss (optional):** Open an issue if you want feedback before submitting a prompt or example.
2. **Fork & branch:** Work on a feature branch named after your contribution (`prompt/add-decision-matrix`).
3. **Add prompts/examples:** Place prompts in the correct category file. Add supporting examples in `examples/` when helpful.
4. **Test:** Run the prompt with nanoBanana at least once. Note any surprising behavior in the PR description.
5. **Submit a PR:** Include context, why the prompt is valuable, and any follow-up ideas.

## Prompt checklist

- [ ] Uses the standard format (`Category`, `Difficulty`, `Goal`, `Prompt`, `Tips`).
- [ ] Focused on a single workflow or concept.
- [ ] Contains clear instructions and expected outputs.
- [ ] Avoids sensitive, private, or proprietary data.
- [ ] Provides optional tips, limitations, or variants when useful.

## Style notes

- Keep prompts self-contained so they can be pasted directly into nanoBanana.
- Prefer concrete verbs over vague instructions (e.g., "list", "compare", "rank").
- Limit prompts to ~200 words unless longer context is essential.
- For examples, include the user input, notable nanoBanana output, and key learnings.

## License

By contributing, you agree that your submissions are licensed under the repository's [MIT License](LICENSE).
