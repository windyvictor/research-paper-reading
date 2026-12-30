# research-paper-reading

English | [中文](README.cn.md) · [Research Skillbox](https://github.com/windyvictor/research-skillbox)

A skill for reading academic papers at two depths. Broad reading tells you what each paper is about and whether it deserves a close read. Deep reading explains the method, checks the proofs and experiments, and identifies the research gap, the paper's limitations, and directions for further work.

## How the depth is chosen

| What you ask for | Depth | What you get |
|---|---|---|
| "Skim these papers", "extract the key points", "is it worth reading" | Broad | What each paper does, what is new, and whether to read it closely; one reading order when there are several papers |
| "Read closely", "explain in full", "check the proof" | Deep | The six-part report below, 3,000–5,000 Chinese characters |
| No depth stated | Broad | Ends with one sentence on the part most worth a close read |
| One equation, theorem, or figure | That part and what it depends on | A direct answer |

## The six-part deep reading report

1. **Overall assessment**: what the paper does, whether its main conclusions hold, and its most serious problem.
2. **Problem and research gap**: how far earlier work went, what was missing, why it is hard, and which part this paper fills.
3. **Method and core mechanism**: the decisive equations or design choices, and what each term controls.
4. **Main results and their support**: conditions, conclusions, and proof ideas for theorems, plus the experimental numbers that support or weaken the claims.
5. **Verification findings**: errors and doubtful points, ordered by their effect on the conclusions.
6. **Limitations and research directions**: which assumption or equation causes each limitation, and where it could lead.

## Example requests

The skill instructions and trigger phrases are written in Chinese.

- “泛读这四篇论文，告诉我先读哪篇。” (Skim these four papers and tell me which to read first.)
- “精读这篇论文。” (Read this paper closely.)
- “检查定理 1 的证明是否成立。” (Check whether the proof of Theorem 1 holds.)

## Reading rules

- State at the start which parts were read and which were not.
- Separate what the authors report from what has been checked, and cite the location in the paper for important judgments.
- Before reporting an error, return to the original page, then confirm it by derivation or computation. Mark it as doubtful if it cannot be confirmed.
- Read only the papers the user provides. Searching other literature, developing full topic proposals, designing new methods, and running new experiments wait for a request.

Translation and copyediting belong to other skills. For Zettelkasten notes, use [zettelkasten-notes](https://github.com/windyvictor/zettelkasten-notes).

## Install

```bash
git clone https://github.com/windyvictor/research-paper-reading.git
mkdir -p ~/.agents/skills
ln -s "$PWD/research-paper-reading" ~/.agents/skills/research-paper-reading
```

This directory works for Codex. For other hosts, use their own skill directory. If `paper-deep-reading` is already installed, move it out of the skill directory so that the two skills do not compete for the same requests.

## Contents

- `SKILL.md`: depth selection, reading steps, and deliverables
- `references/checks.md`: checks used in deep reading, covering theorems and proofs, numerical examples, machine learning and data experiments, observational and empirical studies, and surveys and resources
- `agents/openai.yaml`: display name and invocation settings for Codex
- `CHANGELOG.md`: version history (in Chinese)

## Testing

During development, the skill was run 9 times in Codex CLI on four papers covering robust optimization, neurodynamic optimization, and multi-view clustering. All prompts were in Chinese and did not name the skill. All 8 reading requests triggered it, and 1 translation request did not.

Not yet tested: hosts other than Codex, English prompts, scanned PDFs, links or DOIs as input, empirical and survey papers, and questions about a single equation or figure.

## Origin

This skill merges and rewrites the deep and broad reading skills in [paper-deep-reading](https://github.com/windyvictor/research-skillbox/tree/5be0ff7/skills/paper-deep-reading). See that historical version for method sources and acknowledgments.

## License

MIT. Papers read with this skill remain the property of their authors and publishers.
