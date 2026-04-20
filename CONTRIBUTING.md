# Contributing

## Submit a new case

1. Find a public X post where the author explicitly claims to have used GPT Image 2 (or an official variant / reverse-proxy) to generate the result.
2. Open a PR that adds one numbered entry to the `## Cases` section of `README.md`, matching the existing format:

```markdown
### N. Short title

<img src="images/NN.jpg" alt="brief alt" width="640" />

by [@handle](https://x.com/handle/status/...) · category: `text_rendering` · NNN likes / MM reposts

<details>
<summary>Prompt</summary>

```prompt
<verbatim prompt text>
```

</details>

---
```

3. Add the thumbnail to `images/NN.jpg` (max 400 KB, JPG or WebP, long edge ≤ 1600px).
4. Keep attribution intact. If you're the original author, note that in the PR.

## Quality gate

We keep quality over quantity. A case is accepted only if:

- The tweet URL resolves and the image loads
- The prompt text is **verbatim from the tweet** (not paraphrased, not translated)
- The category fits one of the enum values in README "Categories" section
- The case adds something the existing `N` cases don't already show

## Removal requests

If you are the author of a featured work and want it removed, email `support@gptimage2.design`. We process removals within 48 hours, no questions.
