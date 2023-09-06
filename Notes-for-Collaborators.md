# A collaboration style guide

If you are a collaborator on the project, please read [this blog post](https://damoncroberts.com/blog/posts/style_guide/collaboration_style_guide) first! 

The blog post should provide most details and information about making sure that we are all on the same page about our code, documentation, and organization of the files for the project. Hopefully, this will make our collaboration more efficient, better documented, and more reproducible! If there are alternatives to what is covered here based on the project or the collaborator, then see the information documenting those adjustments in the following sections.

# Github workflow (because of a need to update the blog post)

Everything in the linked blog post above applies. The adjustment that I am making here is one that I mean to update in the blog post. 

We can use GitHub to help keep track of open issues/tasks or to-do's that need to be completed. Thankfully Github has some really useful built-in functions that allow this to occur.

1. When there is something that needs to be changed with a particular file, whether that is for new drafts, new files we are adding, and/or adjustments to the code or documentation of the repository, we can create an "[Issue](https://github.com/DamonCharlesRoberts/elite_norms_mass_polarization/issues)" by going to the tab at the top of the repository's page. You will also want to look to a right sidebar on the page that lets you "Assign" a particular collaborator to solve an issue. Please mark that so we all know who needs to complete the task. If it is just a general "this task needs to be completed by one of us, but I'm not sure who," then you can indicate that in the details of the issue and then just mark everyone in as an Assignee. Then we can figure out who has the bandwidth or is the best person to complete that task by commenting on the issue.

2. Once we have created this issue, we can go to our local version of the repository on our computer and make sure that the files we have there are up-to-date by making sure that are on the `main` branch of the repository can do this by running `git checkout main` and then do `git pull` in our Terminal when set to the working directory for this repository. 

3. Once we have done that, we will create a new "development" or "draft" branch by typing `git checkout -b initials-issue#` in our Terminal. So for example, if I created a new issue and that issue was listed as the first issue for the GitHub repo (Github automatically assigns numbers to issues), then I would type "git checkout -b dcr-1`.

4. Make my changes to address the issue. Commit and push the changes that I am making until I am ready to "resolve the issue" or to mark the task as complete.

5. Once ready to resolve the open task as complete, make sure to push the changes that you have made on your draft or development branch to the remote repository. Once done, go to the repository's page on GitHub. You'll often see that Github has told you that there were recent updates to the draft branch and to see if you want to compare to the main branch and to initialize a pull request. Click on that. You can also go to the "Pull Requests" tab and click "Create new pull request"

6. Give the pull request a useful title. Maybe just copy and paste the title of the "Issue" that you have resolved. Then in the main box, provide details about the changes you made as well as any other notes that might be useful. Click on "Complete Pull Request"

7. Wait for the other collaborator(s) on the project to "Review and Approve the pull request". There may be some questions I will have or some more details needed to understand what changes were made. We want to make sure during the review stage of a pull request that there aren't any changes that are going to break things that already work.

8. Once the pull request has been approved and has been successfully merged to the main branch, then we will want to click on "Delete Branch" for the "development" or "draft" branch that we had been using. That will delete the branch on the remote repository, but you can also delete it locally by going back to your terminal on your computer and typing,  `git branch -d initials-issue#` (so, for example `git branch -d dcr-1`). We will only do these things once the pull request has been completed.

9. Once the pull request has been closed, the local and remote "development" or "draft" branch has been deleted, then we will go back to our "Issues" tab, find the issue that we just resolved, then we will indicate that the task has been completed, and then paste the link to the completed pull request so that we've got good documentation telling us when each task was complete if we need it later. Then once we have done that, we can click on "Close issue with comment". An example can be found [here](https://github.com/DamonCharlesRoberts/elite_norms_mass_polarization/issues/1).

Hopefully, this is all useful and ensures that we have consistent, good, and efficient documentation for the repository to help us work quicker on the project as well as ensure our project is reproducible! If you have questions about this documentation, then create an "Issue" and let me know what your questions are so I can update this documentation!