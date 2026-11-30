# Git Strategy

## Tag Conventions

`init` : first commit

`feat` : new feature

`fix` : fix bugs or errors

`docs` : edit README, templates and documents

`setting` : Project settings

`add` : add photos, assets and libraries

`refactor` : edit or refactor codes

`chore` : not important edit

## Commit Conventions

- Tags are required.
- Write commit messages in Korean.
- Keep the title under 50 characters, short and in the imperative mood. If more explanation is needed, add it in the description.

```markdown
[feat] 로그인 기능 구현
```

## Branch Conventions

tag/#issue_number- working_files or directory

```markdown
feat/#1-loginUI
```

## Branch Strategy

- `main`: Branch used for releases.
  - This is the default branch. All completed work must be merged into `main`
  - When you finish working on your branch, first merge `main` into your branch, then open a pull request to `main`.
  - Before merging, merge the latest `main` into your current branch and run a build to make sure there are no conflicts or build errors.

- `feature`: Refers to all tagged branches. All feature development, bug fixes, etc. must be done on these branches.

## Auto Commit

- After implementing and verifying a major feature (the feature builds and works as intended), automatically create a git commit for it without waiting for a separate request.
- Stage only the files related to that feature — never use `git add -A` or `git add .`.
- Follow the Commit Conventions above (tag required, Korean message, imperative title under 50 characters).
- Do not auto-commit partial or broken work. If the feature isn't fully working yet, wait until it is.
- Never auto-push. Pushing to a remote still requires an explicit request.



&nbsp;

&nbsp;