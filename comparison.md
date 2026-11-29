# README.zh.md:7 — Before / After render comparison

Same page, same viewport (808 CSS px wide, card-style sections like GitHub's README container), same light theme, same font stack; the changed sentence is highlighted in yellow. Both blocks render the Markdown of the named revision.

**Before** — base of this PR, commit `cd85495`, `README.zh.md` blob `d799bdaf84`:

```html
它采用**一切皆插件**的架构，由 [Cordis](https://github.com/cordiverse/cordis) 驱动，其设计参见论文 [_A Programming Paradigm for Spatiotemporal Composability_](https://arxiv.org/abs/2608.25512)。
```

**After** — this branch, commit `047e827`:

```html
它采用**一切皆插件**的架构，由 [Cordis](https://github.com/cordiverse/cordis) 驱动。Cordis 的设计详见论文 [_A Programming Paradigm for Spatiotemporal Composability_](https://arxiv.org/abs/2608.25512)。
```

The sentence now names its subject instead of 「其」; the bold 「一切皆插件」, the Cordis link, the paper link and its italic title are unchanged, and the paragraph still breaks at the same point.

