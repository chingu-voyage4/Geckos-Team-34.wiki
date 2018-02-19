# Feature Branching Workflow
### Steps to Follow:    
1. Start with an updated local development branch -- by checking out the dev branch and pulling changes:    
`git checkout development`  
`git pull origin development`  
  
2. Create and checkout a feature branch:   
`git checkout -b feature/fancy-branch-name`

3. Do work in your feature branch, committing early and often:    
`git commit -m "comment about the commit"`  

4. Rebase frequently to incorporate upstream changes:  
`git fetch origin development`  
`git rebase origin/development`    

- or -  
`git checkout development`  
`git pull`  
`git checkout feature/fancy-branch-name`  
`git rebase development`    

5. Optional: Perform an interactive rebase (squash) your commits before pushing the branch:  
`git fetch origin development`  
`git rebase -i origin/development` 
*Note: only do this if you know what you're doing, otherwise leave your commits unsquashed*   
  
6. Once you have reviewed your changes and verified formatting and indentation, push your changes upstream to origin:   
`git push -u origin feature/fancy-branch-name` 

## Once you're ready to submit a pull request
1. Navigate to your feature branch on the GitHub repo.
2. Select `New pull request`
3. Select the `development` branch as the base, and your feature branch as the compare.
4. Explain the goal of your merge in the title.
5. Write up a very descriptive summary of why you're making this merge. (use bullet points to explain in more detail the features you're adding)
6. Assign one of your team members as a reviewer.
*Note: your code must be reviewed by one other team member before the merge can take place*