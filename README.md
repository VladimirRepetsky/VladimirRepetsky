# Vladimir Repetsky

I am learning Classic Machine Learning through a structured, self-built program:
15 modules from environment hygiene to production-ready ML projects.
Currently finished modules 00.1 (environment and tooling) and 00.2 (Git and
GitHub). Early stage, work in progress - I publish only what is done and verified.

## What to look at

- [ml-drills](https://github.com/VladimirRepetsky/ml-drills) - small runnable
  drills: a reproducible uv environment, a notebook that survives a full kernel
  restart, secrets hygiene, Git hygiene. Each drill has its own README with the
  task, the method and the result.

## How I work

- Python 3.12, uv with a lock file; one virtual environment per project
- Jupyter in VS Code; notebook outputs kept out of Git (nbstripout, nbdime)
- Git: short-lived branches, pull requests, squash merges, conventional commits
- Data and secrets never live in repositories
- Every README is verified by running its quickstart on a fresh clone

## Status

Program in progress. Next: engineering Python minimum (module 00.3), then data
work. Larger projects will appear as separate repositories as they are built.

## Contact

- GitHub: [@VladimirRepetsky](https://github.com/VladimirRepetsky)
