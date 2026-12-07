# Next Stop Live Engine

**Public automation and delivery orchestration for Next Stop Live.**

Next Stop Live explores how concertgoers can find useful information before their next stop. This repository is the public workflow layer, not the full product or research dataset.

## Repository scope

The repository currently contains GitHub Actions workflows. The application source and research implementation are maintained separately in a private repository.

| Workflow | Responsibility |
| --- | --- |
| [Next Stop Live Engine](.github/workflows/nextstop-engine.yml) | Scheduled or manually triggered research-pipeline orchestration using a private checkout. |
| [Dashboard CI and Cloudflare Deploy](.github/workflows/dashboard-ci-deploy.yml) | Validate the dashboard from the private source and optionally deploy the validated revision to the existing production Cloudflare Worker. |

## Delivery architecture

```text
GitHub Actions
  → authorized private source checkout
  → research execution or dashboard validation
  → optional explicitly requested production deployment
  → cleanup of temporary checkout and logs
```

The dashboard workflow separates validation from deployment, requires an expected source commit for deployment, and includes a production smoke check. The engine workflow uses a scheduled/manual execution path and removes its temporary private checkout and logs.

## Public and private boundaries

- Public: workflow definitions and this architectural description.
- Private: product implementation, research data, internal configuration and credentials.
- Authentication values must be supplied through authorized secret configuration, never committed to the repository.
- This repository alone is not a standalone runnable application. The workflows require authorized access to the private source and appropriate environment configuration.

## Research status

The associated research pipeline is an evolving, human-reviewed exploration of public conversation signals. It is not an official social-platform integration or a guarantee of collection compliance. Data access, source permissions and deployment behavior require separate review.

This README describes the workflow definitions currently present; it does not assert that every scheduled run or deployment has succeeded.

Maintained by Gabriel Chung.
