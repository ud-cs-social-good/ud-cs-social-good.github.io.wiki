Development on this project is organized using github milestones, issues,
pull requests, and projects. This page outlines our work flow

## Issues
When a task needs to be completed, such as adding a new component, or fixing a
bug, a [new issue](https://github.com/ud-cs-social-good/ud-cs-social-good.github.io/issues/new/choose) should be opened. When you open the issue you should select
`Tasks` as the project for the issue.

If you know when this feature should be accomplished by, assign a milestone to
it. If your not sure if the feature is necessary, the leave the milestone
blank.

## `Tasks` Project Board
We use [this project board](https://github.com/ud-cs-social-good/ud-cs-social-good.github.io/projects/1) to track what tasks need to be completed. It has the
following categories:

+ **Proposed:** tasks that have been proposed, but have not been added to
  any milestone. This is for tasks that we are still not sure need to be done
+ **Approved:** tasks that we agree should get done at some point, but haven't
  been assigned to a sprint
+ **Done:** tasks for this sprint that we've completed. Should be cleared every
  sprint
+ **In Progress:** tasks that someone is currently working on
+ **Sprint x:** for tasks that have been assigned to specific sprints, but have
  not been completed and are not currently being worked on.

## Milestones
Issues are assigned to milestones which specify when we want the issue to be
resolved by

## Pull Requests
We generally make changes to project via pull requests. When you start working
on a feature or bug, make a branch for the feature:
```sh
git checkout -b feature-name
```

When you've finished implementing the feature or fixing the bug, push your
branch and open a pull request from your branch into the `master` branch. This
request should reference the issue requesting the feature or bug fix.

If you're a project owner you can then approve the request and merge into
master. If not you can request approval from a project owner.