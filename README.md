# method-skills

Installable agent skills for facilitation methods, one per method, generated from the public [Open Facilitation Library method-spec registry](https://github.com/Open-Facilitation-Library/method-specs).

**Nothing is published here yet.** The generator that builds these skills is being designed in [method-specs#58](https://github.com/Open-Facilitation-Library/method-specs/issues/58).

## How it will work

- Each skill is built from one method spec (`method.md`) by CI in the method-specs repo, which pushes the result here.
- **Don't edit files in this repo.** Changes belong in the spec, and the next build overwrites anything changed here.
- Only specs that pass the registry's publish gate appear here: an allowed licence, no hold, and a source method that isn't proprietary.
- Each skill carries its spec's licence and attribution. Most are CC0; some are CC BY-SA or CC BY-NC, and those terms apply to the skill too.
- Each skill says what it is: a draft spec, which stages have evals, and that an adaptation is untested unless its evals say otherwise.
- You install one method at a time. Installing one doesn't pull in the rest.
