# Publish Docker Images

_Learn how to build and publish Docker images using GitHub Actions, progressing from basic commands to advanced automation with specialized Docker actions._

## Welcome

- **Who is this for**: Developers and DevOps engineers interested in automating Docker image creation and publication.
- **What you'll learn**: How to build and publish Docker images using GitHub Actions with automated versioning and lifecycle management.
- **What you'll build**: A GitHub Actions workflow that automatically builds and publishes Docker images to GitHub Container Registry.
- **Prerequisites**:
  - [Hello GitHub Actions](https://github.com/skills/hello-github-actions) exercise level of familiarity with GitHub Actions workflows
  - Basic familiarity with containerization and [Docker](https://docs.docker.com/get-started/docker-overview/)

- **How long**: This exercise takes less than 1 hour to complete.

In this exercise, you will:

1. Set up a development environment and create a basic Docker workflow for building and publishing to GitHub Container Registry
1. Enhance the workflow with specialized Docker actions for improved performance
1. Implement dynamic tagging for automated versioning based on Git context
1. Practice a complete development lifecycle by creating features, pull requests, and releases with proper container versioning

## Develop and publish

Open the repository in a dev container or Codespace to use Docker and `actionlint`. To run the game locally:

```sh
docker build -t stackoverflown:local .
docker run --rm -p 8080:80 stackoverflown:local
```

Open `http://localhost:8080`. The included `.github/workflows/docker-publish.yml` is a completed example; the exercise lessons walk through building it in stages.

The workflow builds Linux AMD64 and ARM64 images at `ghcr.io/<owner>/<repository>/stackoverflown` (the image name is lowercase). It uses the built-in `GITHUB_TOKEN` with package write permission; ensure GitHub Actions can write packages and that the package is linked to this repository.

| Event | Image tags |
| --- | --- |
| Push to `main` | `main` |
| Pull request to `main` | `pr-<number>` |
| Push a stable semantic version tag, e.g. `v1.2.3` | `v1.2.3`, `latest` |
| Push a prerelease tag, e.g. `v1.2.3-rc.1` | `v1.2.3-rc.1` |
| Manual run | Selected branch or semantic version tag |

Pull requests from the same repository publish their PR image; forked pull requests build without logging in or publishing. To practice the lifecycle, create a feature branch and pull request, check its build, merge it into `main`, and publish a GitHub release with a new `v`-prefixed semantic version tag. Check the Actions run and the repository's Packages page after each publishing event. Package visibility and access may need to be configured separately.

### How to start this exercise

Simply copy the exercise to your account, then give your favorite Octocat (Mona) **about 20 seconds** to prepare the first lesson, then **refresh the page**.

[![](https://img.shields.io/badge/Copy%20Exercise-%E2%86%92-1f883d?style=for-the-badge&logo=github&labelColor=197935)](https://github.com/new?template_owner=skills&template_name=publish-docker-images&owner=%40me&name=skills-publish-docker-images&description=Exercise:+Publish+Docker+Images&visibility=public)

<details>
<summary>Having trouble? 🤷</summary><br/>

When copying the exercise, we recommend the following settings:

- For owner, choose your personal account or an organization to host the repository.

- We recommend creating a public repository, since private repositories will use Actions minutes.

If the exercise isn't ready in 20 seconds, please check the [Actions](../../actions) tab.

- Check to see if a job is running. Sometimes it simply takes a bit longer.

- If the page shows a failed job, please submit an issue. Nice, you found a bug! 🐛

</details>

---

&copy; 2026 GitHub &bull; [Code of Conduct](https://www.contributor-covenant.org/version/2/1/code_of_conduct/code_of_conduct.md) &bull; [MIT License](https://gh.io/mit)
