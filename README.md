# .vexflow

This is the VEX triage repository of the OpenVEX organization. It is run by
[vexflow](https://github.com/openvex/vexflow), which scans the projects of the
organization for known vulnerabilities in their dependencies and opens an issue
here for each one it finds. Maintainers assess in the issue whether the
vulnerability affects the project, and vexflow publishes the assessment as a
signed [OpenVEX](https://github.com/openvex/spec) statement.

There is no code here: the issues are the triage processes, and the VEX
statements are kept in the attestations store of this repository.

## Monitored projects

The `main` branch of each of these repositories is scanned:

- [openvex/go-vex](https://github.com/openvex/go-vex)
- [openvex/discovery](https://github.com/openvex/discovery)
- [openvex/vexctl](https://github.com/openvex/vexctl)
- [openvex/vexflow](https://github.com/openvex/vexflow)

To add a project, add its repository to the `repositories` list in
[.github/workflows/vexflow.yaml](.github/workflows/vexflow.yaml).

## How a triage works

1. vexflow finds a vulnerability in a dependency of a project and opens an
   issue. The title names the vulnerability and the project, and the issue is
   labeled with the project (`repo:go-vex`) and, when it is known, the severity
   (`severity/high`).
2. A maintainer listed in [OWNERS](OWNERS) decides if the project is affected
   and comments on the issue with a slash command (see below).
3. vexflow turns the comment into a VEX statement, signs it, publishes it and
   closes the issue.

If the dependency is updated before anyone assesses the vulnerability, vexflow
closes the issue on its next scan: there is nothing to assess anymore.

## Assessing a vulnerability

Comment on the triage issue with one of these commands in the first line:

| Command | Meaning |
| --- | --- |
| `/not_affected:component_not_present` | The vulnerable component is not in the project |
| `/not_affected:vulnerable_code_not_present` | The component is there, but not its vulnerable code |
| `/not_affected:vulnerable_code_not_in_execute_path` | The vulnerable code is never executed |
| `/not_affected:vulnerable_code_cannot_be_controlled_by_adversary` | The vulnerable code runs, but an attacker cannot reach it |
| `/not_affected:inline_mitigations_already_exist` | The project already protects against the vulnerability |
| `/affected` | The project is affected |
| `/under_investigation` | The assessment is underway; the issue stays open |
| `/fixed` | The vulnerability is fixed |

Any text after the first line is published with the statement: as the impact
statement of a `not_affected` assessment, or as the action statement (what
users should do) of an `affected` one. For example:

```
/not_affected:vulnerable_code_not_in_execute_path

go-vex does not use the precis package of golang.org/x/text.
```

Keep in mind when commenting:

- Only commands from the accounts under `approvers` in [OWNERS](OWNERS) count.
  The file lists GitHub logins: teams and aliases are not resolved.
- A command in a comment that was edited is ignored. To change an assessment,
  post a new comment.
- The statement is public and signed as soon as it is published. An assessment
  can be superseded by a later one, not withdrawn.

## When it runs

The [vexflow workflow](.github/workflows/vexflow.yaml) runs every day at 06:17
UTC, each time a slash command is posted in an issue, and on demand:

```
gh workflow run vexflow -R openvex/.vexflow
```

It calls the triage workflow of
[openvex/actions](https://github.com/openvex/actions), pinned to a commit. The
statements are signed with the identity of that workflow, so no tokens or keys
are kept in this repository.

## Using the VEX data

`vexflow assemble` gathers the statements that apply to the vulnerabilities
currently found in a branch into a single OpenVEX document:

```
export GITHUB_TOKEN=$(gh auth token)
vexflow assemble --repo openvex/go-vex --branch main
```

vexflow needs a GitHub token in `GITHUB_TOKEN` to read the statements. Any
token that can read this repository works.
