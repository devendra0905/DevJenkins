# JenkinsTestRepository

Sample Java Maven web application repository used for **Jenkins CI/CD** build and deployment practice, with automated **GitHub Pages (`gh-pages`)** release notes publishing.

## Repository Structure
- `src/main/webapp/` — Web application source files (`web.xml`, etc.)
- `pom.xml` — Maven project configuration and build dependencies
- `releasenotes.md` — Release notes automatically published to `gh-pages`
- `.github/workflows/` — Central reusable workflow for GitHub Pages deployment

## Live Release Notes
Deployed automatically via [`devendra0905/CentralGitHubWorkflow`](https://github.com/devendra0905/CentralGitHubWorkflow):
`https://devendra0905.github.io/DevJenkins/`
```[cite: 15]
