# Supercov Mutation Testing

Mutation testing on pull requests, in one step.

It mutates the code your pull request changed (an `===` made `!==`, a condition made `false`, a block emptied), runs only the tests that reach each mutant, and comments with the mutation score and every mutant no test caught. Each survivor's line is marked in the diff with the change no test noticed.

Mutants are made as each language's established tool makes them: StrykerJS for JavaScript and TypeScript, cargo-mutants for Rust, PIT for Java and Kotlin, mutmut for Python (Go and Ruby in preview). Nothing to install or configure: no Stryker or PIT setup, no config file.

```yaml
on: pull_request

permissions:
  contents: read
  pull-requests: write

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6
      - run: npm ci
      - uses: supercorp-ai/supercov-mutation-testing@v1
        with:
          command: npm test
```

| Input | Default | |
| --- | --- | --- |
| `command` | what `supercov test` finds | The test command. |
| `scope` | `changed` | `all` tests every mutant, not only the changed lines'. |
| `budget` | none | Stop after this many seconds, keeping the verdicts reached. |
| `fail-on` | none | Fail on these verdicts: `survived`, `timeout`, `no-coverage`, `error`. |
| `working-directory`, `base`, `title`, `comment`, `annotate` | | As in the [full list](https://supercov.com/docs/github-action). |

Outputs: `score`, `mutants`, `killed`, `survived`, `run-id`.

This action is [`supercorp-ai/supercov/mutants@v4`](https://github.com/supercorp-ai/supercov) with its inputs: the same comment works for every language Supercov measures (JavaScript, TypeScript, Python, Rust, Go, Java, Kotlin, Ruby). Guide: [supercov.com/docs/github-action](https://supercov.com/docs/github-action).

MIT licensed. Supported by [Supercorp](https://supercorp.ai).
