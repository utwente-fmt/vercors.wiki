# Workflow
_Below you can find a description of what a typical workflow looks like._

1. Determine what you want to fix.
2. If there is an issue for what you want to fix, assign yourself to the issue. This can be done by navigating to the specific page of the issue. Then on the right-hand side there is an "Assignees" header. Beneath this header click on "assign yourself".
3. Clone VerCors if you have not done this yet. The installation instructions can be found on the main Github page (https://github.com/utwente-fmt/vercors).
4. Navigate to the VerCors project on your computer in your terminal.
5. When you're inside the `vercors` directory, create a new branch by executing the following command: `git branch branch_name`. Replace `branch_name` by the name for your branch. This name can reflect what you will fix. For example if you are going to fix issue 1, then you can name the branch "issue1". Or if you add support for automatic generation of invariants, then you can name the branch "automaticInvariants".
6. Then switch to the new branch using the command `git checkout branch_name`.
7. You can now start working on your problem!
8. When you are done with your fix, **commit and push** your changed files to the branch. To push to your new branch you can use the following command:`git push origin branch_name`. 
9. Navigate to the main GitHub page of VerCors (https://github.com/utwente-fmt/vercors/).
10. Click on the **"New pull request"** button which is situated just above all files of the VerCors project.
11. Fill in the form which includes a title and a text field where you can describe what issue this will fix.
12. Click on the green **"Create pull request"** button in order to submit your pull request.
13. As soon as this pull request has been reviewed by at least one person, and is accepted, then your fix can be merged into the master branch. _Congratulations you're done with this PR (Pull Request)!_

# Review guidelines
_Below you can find a list of things to take into account when reviewing a pull request. Note that these are also things that you can take into account __before__ submitting a pull request._

* Are all newly added pieces of code/methods documented?
* Are there no hardcoded Strings/integers/etc.?
* Are pieces of code not repeated? 
* Can all (correct) examples (in the examples directory) still be verified without errors?

All questions above should typically be answered with "Yes". If not, then you may want to request changes on the pull request before accepting the changes.