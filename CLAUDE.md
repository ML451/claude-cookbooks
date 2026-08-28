# CLAUDE.md — Claude Cookbooks

Fork of Anthropic's Claude Cookbooks: runnable Jupyter notebooks showing how to build with
the Claude API, organised so a developer can copy a snippet straight into their own project.
**Notebooks are the product.** Almost every change here is a notebook change, and the
tooling exists to keep notebooks honest.

```
anthropic_cookbook/  capabilities/  claude_agent_sdk/  coding/  extended_thinking/
finetuning/  misc/  multimodal/  observability/  patterns/  skills/  third_party/
tool_evaluation/  tool_use/            scripts/ — notebook validators
```

## Hard rules for notebooks

1. **No hardcoded API keys, ever.** Read them: `os.getenv("ANTHROPIC_API_KEY")`. The
   `.env.example` at the root shows the expected names. A key committed in a cell — or in a
   cell *output* — is a leak, and outputs are the easier one to miss.
2. **No error outputs in committed cells.** `scripts/validate_notebooks.py` fails the build
   on any cell whose output is `output_type: error`, and on empty cells. A notebook that
   ships a traceback teaches the traceback.
3. **Model IDs must be current public models.** This is what `/model-check` exists for — it
   fetches the live list from
   `https://docs.claude.com/en/docs/about-claude/models/overview.md` and checks the diff
   against it. **Never write a model ID from memory**; a cookbook naming a retired model
   fails for every reader who runs it.
4. **Cells run top to bottom in a fresh kernel.** A notebook that only works because of state
   left behind by an earlier run is broken for its actual audience.

## Toolchain

`uv` for environments, `ruff` for lint and format (line length 100, target py311, notebooks
included via `extend-include`), `pytest` + `nbval` for execution tests, `pre-commit` wiring
it together. Python is pinned `>=3.11,<3.13`.

```bash
uv sync --all-extras                    # exactly what CI does (with --frozen)
uv run ruff check --fix .               # notebooks are linted too
uv run ruff format .
python scripts/validate_notebooks.py    # structure: empty cells, error outputs
pre-commit run --all-files
```

Notebook lint is deliberately looser than module lint —
`per-file-ignores` allows `E402` (imports mid-file), `E501`, `F401` and `F811` in `*.ipynb`,
because notebooks legitimately import next to the prose that explains the import. Don't
"fix" a notebook to satisfy module-style rules that were explicitly waived for it.

`pre-commit` runs `ruff` with `--fix` and `ruff-format` over python/pyi/jupyter, then
`scripts/validate_notebooks.py` over changed `.ipynb` files. Install the hooks rather than
finding out in CI.

## CI, and the three review commands

Five workflows. `notebook-quality.yml` and `links.yml` are ordinary checks;
`claude-notebook-review.yml`, `claude-link-review.yml` and `claude-model-check.yml` run the
three slash commands defined in `.claude/commands/` against PR diffs:

| Command | Checks |
|---|---|
| `/notebook-review` | PEP 8, error handling, variable naming, no hardcoded keys |
| `/link-review` | broken, malformed, outdated or suspicious links |
| `/model-check` | every model reference against the current public model list |

Each is declared with `allowed-tools` limited to `gh pr comment`, `gh pr diff` and
`gh pr view` — they read a diff and comment, nothing more. **`gh` is not available in this
environment**; use the GitHub MCP tools for PR work here, and don't widen a command's
`allowed-tools` to route around the difference.

Note `notebook-quality.yml` runs the ruff step with `|| true` — lint findings are advisory
there, so a green check does not mean lint is clean. Read the step output rather than
trusting the tick.

## Sharp edges

- **`scripts/validate_notebooks.py` globs `**/*.ipynb` from the working directory**, skipping
  hidden directories and `test_outputs`. Run it from the repo root or it validates nothing
  and exits happily.
- Two validators exist — `validate_notebooks.py` (the pre-commit and CI one) and
  `validate_all_notebooks.py`. Check which one a workflow calls before assuming a change to
  one is enforced.
- `[tool.hatch.build.targets.wheel]` points at a dummy `anthropic_cookbook` package that
  exists only to satisfy the build backend. It is not a library — don't add modules to it
  expecting them to be importable by readers.
- `third_party/` holds integrations owned by other projects; changes there generally belong
  upstream with that project, not here.

## This is a fork

Upstream is `anthropics/claude-cookbooks`. Content fixes usually belong upstream — check
before adding a local patch that quietly desyncs this copy. Local `.claude/` configuration
and anything genuinely specific to this fork are the parts that stay here.
