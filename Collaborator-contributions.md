This document constitutes guidelines for developers working directly with the Science Museum on the project. It does not apply to contributions from outside sources.

      The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL
      NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED",  "MAY", and
      "OPTIONAL" in this document are to be interpreted as described in
      RFC 2119.

## Strict pull request/peer review policy

All work done on the project MUST be submitted as a pull request to the project. Commits MUST NOT be pushed directly to master. This means creating a branch, pushing the branch to Github, and submitting a PR to master.

The `master` branch is considered "stable", in that tests SHOULD pass and the project SHOULD build and run. Functionality SHOULD be working, except for features that are currently in progress.

## Pull requests

Pull requests MUST be reviewed by another developer and SHOULD NOT be merged by the developer who opened the pull request.

Titles MUST accurately describe the changes being made to the code base. Descriptions SHOULD contain more detailed information and for UI changes SHOULD also include screenshots of the changed interface to give further context.

Pull requests MUST reference a project issue and MAY automatically close the issue by prefixing it with the words "fixes" or "resolves".

Pull requests MUST contain tests for functionality being added unless in exceptional circumstances.

If a feature set is likely to take more than a single day to implement, multiple pull requests SHOULD be submitted to the project to implement a subset of the features to aid ease of reviewing.

If at the end of the day work is not ready to PR and merge then a developer SHOULD open a pull request _anyway_, and assign the "wip" label to it so that reviewers know that it is not ready to review/merge. Developers MUST remove the "wip" label from the PR when it is ready for review.

The developer who opened the pull request MUST make any agreed changes to the code base that arise from a code review. If the PR becomes in conflict with master the developer who opened the pull request SHOULD rebase the branch or MAY merge in changes from master to resolve the conflict.

## Commit messages

Commit messages MUST accurately describe the changes being made to the code base. A single commit SHOULD constitute a single unit of "completed" work. Note that "completed" does not necessarily mean finished or working, but it should be an appropriate point at which the focus of work changes.

Commits SHOULD be made often and SHOULD contain small chunks of changes.

## Reviewing pull requests

A reviewer SHOULD comment on a PR (with a 👓 emoji) to indicate that they are beginning a code review. Questions about implementations SHOULD be raised inline at the appropriate position in the code. Bugs or errors MUST be raised giving a reason for the problem.

It is RECOMMENDED that reviewers pull the branch locally and run the updated code to verify that changes work as expected.

## Issues

Each sprint SHOULD have a milestone and set of issues associated with it. When working on an issue, developers MUST add the label "In progress" and assign themselves to the issue so that other developers do not start work on the same one.
