# MEP Skill Kit: rules for Claude

Standalone project by Dimitar Bidzhekov, separate from the HowToAI app and from the planned MEP website.

## Check your work
- Build and validate: `pip install pyyaml && python build.py`. It must end with `ALL OK`.

## Gotchas
- `skills/*/references/` is generated. Edit the originals in `shared/` or `examples/`, then build.
- The build writes to `dist/`, which Git ignores. Copy each changed `dist/mep-<skill>.zip` over the
  one in `install/`, because that is what delegates download.
- `docs/skill-instructions/` holds readable copies of the skills. Update the copy when a `SKILL.md` changes.

## Rules
- Every change gets an entry in `CHANGELOG.md` in the same commit.
- Label every claim about Bulgaria's position as stated, policy record or inferred. Never invent one.
- Work on a branch and open a pull request. This repository is public: no contact lists or personal data.
