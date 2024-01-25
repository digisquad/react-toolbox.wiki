Our DoD has 4 aspects :

codebase

✅ CLEAN CODE 

✅ UNITS TESTS

✅ CHANGES REVIEWED 

✅ All COMPONENTS ARE CREATED/REFACTORED AND DOCUMENTED INSIDE THE STORYBOOK.

tests & validation

EXPLORATORY TESTS DONE 
RESPONSIVE TESTS ARE DONE 
Integration tests
TEST WORST CASE SCENARIOS (specially Data, wired user behaviour)



deployment & releasing

 Post-deployment validation and monitoring 


documentation

 Spikes documentation
Test cases writing and management



Note: the DoD is a living artifact, it should be under the “inspect and adapt” loop



Rules Of the Game:

US development Process : 
Step 1: Create a branch related to the US or the task
Step 2: commit regularly in your branch (at least one commit per day)
Step 3: Optionally you can create a draft PR to share the direction/code design, and even get the support of other team members.

Please check the pipeline if failed before assigning the task to review

when the pipeline fails check the logs to know what’s the problem and fix it 

There is no meaning in having multiple branches for the same tasks


Reminder regarding the checklist before having the PR ready for review: 


The PR includes pictures or attachments demoing the behavior of the changes

The PR explains what are the changes and their scope

The branch is merged using the fast-forward strategy

If the feature is completed, the branch is closed after it is merged

Commits are squashed into a single commit before merging

Unit tests are created/updated according to the changes made