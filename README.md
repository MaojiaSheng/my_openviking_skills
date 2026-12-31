# my_openviking_skills

Agent skills for maintaining my context in [OpenViking](https://github.com/volcengine/OpenViking): subject libraries, durable resources, and shared knowledge that outlive a single chat.

Each skill is self-contained under [`skills/`](skills/) and can be installed directly into OpenViking or published to [ClawHub](https://clawhub.ai/).

## Skills

| Skill | Version | What it does |
| --- | --- | --- |
| [`literature-library`](skills/literature-library/SKILL.md) | 3.2.4 | Builds and maintains a subject library of papers, books, standards, and industry reports. Matches material to an existing library, checks for duplicates and versions, adds missing full text with `ov add-resource`, and records provenance. |

### `literature-library` at a glance

- **Scoped libraries.** Uses the library you name, or the default personal/shared library for the installation. A new library is suggested from your research interests and created only after confirmation.
- **Duplicate-aware intake.** Checks the target library for the same version and readable full text before uploading. A bibliographic record without full text is an invitation to attach the text, not to create a duplicate.
- **Version and evidence tracking.** Distinguishes editions, translations, superseded standards, and revised statistics, and records what was verified rather than what was merely found.
- **Recoverable workflows.** Covers spreadsheet batch intake, cross-library reuse, topic reassignment, source provenance, and interrupted batches.
- **No script required.** The four-step intake flow is instructions for the agent. The optional [`check_plan.py`](skills/literature-library/scripts/check_plan.py) only validates a batch plan offline and read-only; it never searches for or uploads literature.

## Requirements

- An [OpenViking](https://github.com/volcengine/OpenViking) server and the `ov` CLI, authenticated for the libraries you want to read or update.
- An agent that can read the installed skill files and run `ov` commands.
- Optional: Python 3.9+ to run the plan validator's self-test or a batch plan check.

`literature-library` is written for OpenViking. It relies on OpenViking's `ov` CLI and `viking://` resource URIs; installing it without a configured OpenViking connection will not work.

## Installation

### OpenViking

Clone this repository, then add the skill to your OpenViking skill directory:

```bash
git clone https://github.com/MaojiaSheng/my_openviking_skills.git
ov skills add ./my_openviking_skills/skills/literature-library --wait
```

Verify the installed skill and read it back:

```bash
ov skills show literature-library -p viking://~/skills --format json
ov skills validate --strict ./my_openviking_skills/skills/literature-library
```

If you prefer shared storage for the skill, install it to `viking://agent/skills` instead. The skill uses the installation location to pick the default library root: private installs default to `viking://~/resources/papers/`, shared installs to `viking://resources/papers/`. An explicit library URI always wins.

### ClawHub

Releases are published from this repository through the [ClawHub skill-publish workflow](.github/workflows/clawhub-skills.yml). This repository does not assume a skill is already available on ClawHub; publishing begins after `CLAWHUB_TOKEN` is configured and a matching change reaches `main`.

Once published, install it with the ClawHub CLI using the publisher handle and the `literature-library` slug, for example:

```bash
clawhub install @MaojiaSheng/literature-library
```

Use the handle that actually owns the published skill. Installing from ClawHub still requires OpenViking as described above.

## Using `literature-library`

Ask your agent in ordinary language. Examples:

> Add this paper to my `viking://~/resources/papers/` library and check whether we already have it: https://example.org/paper

> Find a home for these three reports on grid storage. If no existing library fits, suggest a scope before creating one.

> Here is a spreadsheet of papers. Add the missing full texts to the appropriate library, tell me which rows are duplicates or lack enough evidence, and record the sources.

The skill deliberately stops for confirmation before creating a library, changing scope, or writing when identity or access is unclear. If you only want a preview, say so — no upload should happen during a dry run.

For the complete rules, read [`SKILL.md`](skills/literature-library/SKILL.md) and its references:

- [Library routing](skills/literature-library/references/library-routing.md)
- [Identity and versions](skills/literature-library/references/identity.md)
- [Spreadsheet intake](skills/literature-library/references/spreadsheet-intake.md)
- [Commit and recovery](skills/literature-library/references/commit.md)
- [Topics and handoff](skills/literature-library/references/topics.md)
- [Acceptance checks](skills/literature-library/references/checks.md)

## Repository layout

```text
my_openviking_skills/
├── skills/
│   └── literature-library/
│       ├── SKILL.md
│       ├── references/
│       │   ├── checks.md
│       │   ├── commit.md
│       │   ├── identity.md
│       │   ├── library-routing.md
│       │   ├── spreadsheet-intake.md
│       │   └── topics.md
│       └── scripts/
│           └── check_plan.py
├── .github/workflows/
│   └── clawhub-skills.yml
├── LICENSE
└── README.md
```

Only direct child directories of `skills/` are treated as published skills. Each one needs its own `SKILL.md`; supporting files live inside that skill directory so they ship with it.

## Adding or updating a skill

1. Create `skills/<skill-name>/SKILL.md` with a `name` matching the directory and a description that says when the skill should be used.
2. Keep reference material in `references/` and helper scripts in `scripts/` inside the skill directory. Use relative links only.
3. Validate the package before opening a pull request:

   ```bash
   ov skills validate --strict skills/<skill-name>
   ```

4. If the skill includes a self-test, run it. For `literature-library`:

   ```bash
   python3 -B skills/literature-library/scripts/check_plan.py --self-test
   ```

5. Open a pull request. The ClawHub preview job runs `skill publish --dry-run` against every changed skill, so you can see what would be published without using the token.

Keep pull requests focused on skill content. Do not commit credentials, personal library contents, downloaded papers, or local tool configuration.

## Publishing to ClawHub

The workflow mirrors the structure required by ClawHub's official reusable [skill-publish workflow](https://github.com/openclaw/clawhub/blob/main/.github/workflows/skill-publish.yml), pinned to the `v0.28.3` tag.

- **Pull requests** run a dry-run preview of all direct children of `skills/`. No secret is required.
- **Pushes to `main`** and **manual runs** publish changed skills after a small credential check confirms `CLAWHUB_TOKEN` is set. If the secret is missing, the publish job is skipped with a notice instead of failing.

### Enable live publishing

1. Install and authenticate the ClawHub CLI locally:

   ```bash
   npm i -g clawhub
   clawhub login
   clawhub whoami
   ```

2. Put the token into this repository's Actions secrets. This prompts for the value without writing it to the repository:

   ```bash
   gh secret set CLAWHUB_TOKEN
   ```

   `clawhub token` can show the stored token when you need to copy it into the prompt. Never commit the token or echo it into logs.

3. Push a change under `skills/` to `main`, or run **Publish skills to ClawHub** from the Actions tab. You can also test locally first:

   ```bash
   clawhub skill publish ./skills/literature-library --dry-run --json
   ```

By default the workflow publishes as the authenticated token owner. To publish under an organization, add `owner: <publisher-handle>` to both `preview` and `publish` jobs and make sure the token has publishing rights for that owner.

### What the automation does and does not do

- A new skill starts at `1.0.0`; later content changes publish the next patch version automatically. Unchanged skills are skipped. The reusable workflow has no version input; use the CLI with `--version` when you need an explicit major or minor release.
- Publishing is one-way from GitHub to ClawHub. Deleting a directory here does not remove the published skill; use `clawhub` to delete, hide, rename, or merge it explicitly.
- ClawHub runs metadata checks and security scanning after upload, so a new version may not appear in normal install listings immediately.
- The workflow publishes only skill directories, not this repository's other files. It does not publish the OpenClaw plugin package.

## License

This repository is licensed under the [Apache License 2.0](LICENSE). Skills published to ClawHub are provided there under MIT-0 according to ClawHub's publishing terms; confirm that is acceptable before enabling live publishing.
