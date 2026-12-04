# Security

The workflow in this repository runs agents that act on a repository with a GitHub App token
and call models in the cloud. A security problem is anything that lets an agent do more than
the README's "Who may do what" allows, or lets a token or a repository's content reach
somewhere it should not.

## What counts

- A way for an agent run to merge, approve, push to a protected branch, or change settings,
  secrets, rulesets or workflows.
- A step that prints a token, a credential file or the runner's environment.
- Text in an issue, pull request, comment or dependency that makes an agent act on it.
- A secret in this repository or its history.

## How to report

Use GitHub's private vulnerability reporting on this repository (Security, Report a
vulnerability). Do not open a public issue, and do not put a token value or a working exploit
in the report; the class of problem, the file and the step are enough. Reports are read by the
code owners in `.github/CODEOWNERS`.

## What happens then

The agents can be stopped at once. A confirmed problem gets a fix through a pull request and a
release. An exposed token is rotated before anything else.

## Not in scope

The repositories the agents work on, and the models' own behaviour. Report those where they
live.
