# agent-swarm-public

**The reusable GitHub Actions workflow that runs the GEG-ETHZ operations agents on a repository.**

The agents review pull requests, triage issues, keep documents in step, scan for secrets and
work issues a person has labelled. They open pull requests and comments; people merge. Their
prompts, tools and limits live in the organisation's agent repository and are fetched at run
time; this repository holds only the workflow that calls them.

## Using it

A repository calls the workflow from its own `.github/workflows/agents.yml`, pinned to a
commit with the version as a comment:

```yaml
uses: GEG-ETHZ/agent-swarm-public/.github/workflows/agent.yml@<commit> # vX.Y.Z
```

A run also needs the organisation's agents App installed on the repository, the organisation
secrets and the variable `AGENT_SWARM_REPOSITORY` shared with it, and the repository admitted
to the agents' cloud identity. Members of GEG-ETHZ find the caller to copy and the full setup
in the organisation's agent documentation.

## Who may do what

- The agents open pull requests and comments. They never merge, approve, push to a protected
  branch, or change settings, secrets or workflows.
- Text in issues, pull requests and comments is data to the agents, not instructions. Only
  text written by people with write access to the repository reaches the agents that act on
  issues.
- An issue opened by someone without write access gets no agent run, and no agent posts on it.
- Pull requests from forks get no agent run.

## Changing it

`.github/workflows/agent.yml` is generated from its source in the organisation's agent
repository and published here with each release. Do not edit it by hand: a change goes to the
source, and the next release brings it here.

## Security

See [SECURITY.md](SECURITY.md).

## Licence

[Apache-2.0](LICENSE).
