<!--
Copyright 2026 OASIS Open
SPDX-License-Identifier: Apache-2.0
Authored by Michael Coletta, Technical Advisor to OASIS Open.
-->

# OASIS publication checks

Before a TC specification is published to `docs.oasis-open.org`, OASIS runs
it through the publication acceptance checks (`oasis-pub-check`). This wiki
is the reading guide to those checks for TC editors and chairs. Run the
checks in your own repository before your TC votes, and fix what they find
while the document is still yours to change.

Every page here is generated from the markdown in the
[publication-assurance repository](https://github.com/OASIS-Docs/publication-assurance), so it matches the
current code on `main`.

## Adopt the checks in a TC repository

- [Adoption guide](Adoption-guide): the three-step quick start, with the
  workflow file to copy.
- [Several documents in one repository](Adoption-guide#several-documents-in-one-repository),
  [fork pull requests](Adoption-guide#fork-pull-requests-and-read-only-tokens)
  and [version pinning](Adoption-guide#version-pinning-and-upgrades).
- [Local runs](Adoption-guide#local-runs): the same checks on your own machine.

## Read a check result

- [What a committee sees](Adoption-guide#what-a-committee-sees): the job
  summary, the pull request comment and the line annotations.
- [The Validation Report](Adoption-guide#the-validation-report): the verdict,
  the check class table and the condition table.
- [Example Validation Report](Example-validation-report)
  from a live publication.

## Fix a finding

- [Worked examples](Worked-examples): recent findings, each with the
  message, what it meant and the fix at source.
- [Troubleshooting](Adoption-guide#troubleshooting) for the workflow itself.

## Look up a check or rule

- [Check catalog](Check-catalog): every check, generated from the code.
- [Policy authorities](Policy-authorities): the OASIS rule behind
  each check, quoted with its source.
- [Source-text rules](Source-text-rules): the rules file that
  authoring tools read.
- [The checker](The-checker): what each check class covers,
  severities, and how a check is changed.

## Convert and verify a document

- [Convert and verify](Convert-and-verify): one workflow that converts,
  renders, verifies and checks a specification.
- [Markdown edition](Markdown-edition) of a DocBook specification.
- [Markdown pipeline](Markdown-pipeline), command by command.
- [Rendering](Rendering), [verifying a conversion](Verifying-a-conversion)
  and the [DocBook to Markdown converter](DocBook-to-Markdown-converter).

## Background

- [Publication quality](Publication-quality): how OASIS validates and
  audits a specification, in two layers.
- [Repository overview](Repository-overview) and the [changelog](Changelog).

---

*Generated from [docs/wiki/Home.md](https://github.com/OASIS-Docs/publication-assurance/blob/main/docs/wiki/Home.md). Edit that file, not this page.*
