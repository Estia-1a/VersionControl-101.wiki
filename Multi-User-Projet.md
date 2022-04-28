# Version Control System - Activity 2 
## The Problem



## Objectives

- Team based Project : Create and manage a small project as a team, use tools provided by github to help you
- Learn about advanced concepts in git and github that help you manage your project. 
- Learn by doing : Explore concepts and try to use them in the project. 



## Example of a Planning 

Time | Activity
-----|---------
5min | Group Activity : Create team <br> Individual Activity : Follow the link on moodle to register your account on classroom.github.com
15min| Group Activity : Organize your team
15min| Individual Activity : List concepts that are relevant to explore
15min| Group Activity : Organize your team: Divide the work among the team members
60min| Individual Activity : Work on your assigned concepts
5min| Group Activity : Reflect on Day 1
End of Day 1| --
15min| Group Activity : Organize your team: Divide the remaining work among the team members
60min| Individual Activity : Work on your assigned concepts
30min| Group Activity : Final Debriefing

## Tasks

Create a small website that will list and explain git commands (e.g., push, rebase, amend, pull request, etc).
Basically, you should obtain one or more webpages (with only one style sheet) with:
* the name of the concept
* a brief explanation with your own words
* a tutorial on when and how to do it (or your own git client)
* A figure explaining what is happening (e.g., a graph, branch visualization, etc)

> You can have one main page and then one page per command/concept, or one page per categories of commands (e.g., branches, repositories, etc), complexity (basic /advanced concepts), or even one page with everything alphabetically ordered and a main menu. 
> Basically, the task is only here for you to manipulate files and collaborate with others. Do not hesitate to have conflicts by working on the same files! **The goal is for you to see how git and github can help you to work on common and shared content**.

**Advice**: You can start by listing all commands you know (or heard of) and create an issue per command in your remote repository (`issue` tab on GitHub).
You can then assign issues to specific members, close issues that are done, etc. It can be useful for team members to track the progress of what has been done and what remains to be done.


During this activity, you will learn how to work collaboratively with Git and Github. You will have to deal with git conflicts, but remember: conflicts are OK with git.
1. One group member create the repository with a HTML file with a basic skeleton (see below), and an empty stylesheet file (.css), commit it, and push it.
```html
<!DOCTYPE html>
<html lang="fr" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title> </title>
    <link href="style.css" rel="stylesheet" type="text/css">
  </head>
  <body>
    
  </body>
</html>
```
2. All the other group members clone this repository.
![](https://github.com/Estia-1a/VersionControl-101/blob/main/ressources/clone_img.png)
3. All group members remember class content and list git commands : you may create git issues for each of them and assign them to group members.
4. All group members work on their assign git commands: don't forget to commit regularly ! If a commit resolve an issue (i.e. you finished all tasks for a git command), include the issue number in commit message (ex. "resolve #12" where 12 is the number of the resolved issue) the associated issue is automatically closed when changes are pushed. Don't forget to style the git command page you are working on with the stylesheet file!
5. When a group member is satisfied with the work done and want to share with the other ones, they push their changes. During this step, you may have to manage conflicts. Check difference (diff) with master and merge. Check your course or call the teacher if there are any problems.
6. When there are no more issue, congrats ! Activity 2 is finished. 
