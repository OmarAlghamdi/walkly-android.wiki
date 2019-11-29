# Workflow
This is the workflow we are following based on the meeting on 28th of November

## Your tasks
- You will find the work assigned to use is always on github issues.
- The work is not completed until you satisfy the description
- Do not close the issue ticket until the work is done and has been integrated
- Make sure you read all the comments on your task and stay up to date
- Use comments (and others should also do) to add to the change the description (do not modify it directly. Let's keep history) 

## Creating issues (tickets)
- Create a new issue for the bug you encounter or work need to be done
- Use the right label
- Write meaningful description
- If you know you is responsible for the feature assign it to him

## Syncing your work
- Before you start working on a new feature make sure you have the latest master and branch from it
- Make small commits of your work as you go on
- Do not commit anything not related to the feature you are implementing. example (changes on other files for testing)
- Do not make large commits. If you changed many files take a second look at them and organize them in commits
- Write meaningful commit message. you should at least describe what the commit does
- You have to push your work at least once daily

## When you are done
- Make sure you did not break anything and you committed on the necessary changes
- Make a pull request to integrate your work
- Assign a reviewer to you work
- Write in the pull request message the summary of your work
- Mention the related issue ticket

## How to review
- Take a look at the changes  
- Make sure you understand what is going on and it won't break anything
- You may run it and try it yourself
- If there is any issue comment it on the related issue/ticket
- If every thing is fine, merge the branch
- If there is conflict and you do not know how to resolve it let @Omar know and I will do it
- Close the related ticket

## Dependencies
- If your task depends on other's or vice versa you need to agree on an interface
- Document your interface for future reference and for the other members
- The interface can be: 
    - the methods to be called and how
    - parameters
    - structure of the data
    - constructor parameters, 
    - etc
- Create a new github wiki page for it 