Sure, here's a more structured and presentable format for your README:

```markdown
# Definition of Done (DoD)

Our DoD has 4 aspects:

## Codebase

- [x] Clean Code
- [x] Unit Tests
- [x] Changes Reviewed
- [x] All components are created/refactored and documented inside the Storybook.

## Tests & Validation

- [x] Exploratory Tests Done
- [x] Responsive Tests Are Done
- [x] Integration Tests
- [x] Test Worst Case Scenarios (especially Data, wired user behavior)

## Deployment & Releasing

- [x] Post-deployment validation and monitoring

## Documentation

- [x] Spikes Documentation
- [x] Test Cases Writing and Management

> Note: the DoD is a living artifact, it should be under the “inspect and adapt” loop

# Rules Of the Game

## US Development Process

1. Create a branch related to the US or the task
2. Commit regularly in your branch (at least one commit per day)
3. Optionally, you can create a draft PR to share the direction/code design, and even get the support of other team members.

> Please check the pipeline if failed before assigning the task to review. When the pipeline fails, check the logs to know what’s the problem and fix it. There is no meaning in having multiple branches for the same tasks.

## Checklist Before Having the PR Ready for Review

- [x] The PR includes pictures or attachments demoing the behavior of the changes
- [x] The PR explains what are the changes and their scope
- [x] The branch is merged using the fast-forward strategy
- [x] If the feature is completed, the branch is closed after it is merged
- [x] Commits are squashed into a single commit before merging
- [x] Unit tests are created/updated according to the changes made
```
This format should make your README more readable and organized. 😊