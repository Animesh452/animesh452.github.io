# Portfolio site — animesh452.github.io

Personal portfolio for Animesh Kumar, built with Jekyll on GitHub Pages.

@.claude/framing.md

## How the site deploys
- GitHub Pages builds and deploys automatically on every push to `main`. There is no build step to run locally.
- After pushing, the deploy usually takes 1–3 minutes. If the `deploy` job fails while `build` passes, that is a GitHub-side issue: re-run it or push an empty commit. Don't change files to "fix" it.

## Site structure
| File | What it is |
|------|------------|
| `_config.yml` | Site settings, navbar links, social links, theme (remote theme: beautiful-jekyll) |
| `index.md` | Home page: hero, 3 featured projects, short narrative, publications line |
| `project.md` | Projects listing page (permalink `/projects/`), grouped into sections |
| `projects/<slug>.md` | One detail page per project, permalink `/projects/<slug>/` |
| `aboutme.md` | Education, experience, skills, awards |
| `publications.md` | Papers with venue and DOI |
| `contact.md` | Contact details and links |
| `assets/` | Images and styles |

## Conventions for project pages
- Front matter: `layout: page`, `title`, `permalink: /projects/<slug>/`.
- Order of sections: links (live demo, GitHub, etc.) at the top, then Overview, Architecture, Features or How It Works, Key Design Decisions, Tech Stack table, Results, and a one-line tech stack footer.
- Every link in the listing page and home page must point to a permalink that exists. Check this after any rename.

## Keeping pages consistent
A change to one project often touches more than one file. When a project changes, check all of these:
1. `projects/<slug>.md` (the detail page)
2. `project.md` (its card on the listing page)
3. `index.md` (if it is one of the 3 featured projects)
4. `aboutme.md` (if it changes skills, experience, or awards)

## Workflow for any change
1. Read what the user dropped in (pasted text, or files in `inbox/`).
2. Say which files you plan to change and what changes, in a short list. Wait for approval.
3. Make the edits.
4. Check that all internal links still resolve to existing permalinks.
5. Give the user the git commands to commit and push, with a short commit message. Don't push unless asked.

## Never commit
- `inbox/` and `.claude/framing.md` are gitignored on purpose. Never remove them from `.gitignore` or copy their contents into published pages verbatim.