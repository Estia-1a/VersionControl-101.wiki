# Version Control System - Activity 1 
## Mise en place 

### Github account creation 
*note*: if you already have a personal github account you use it, you can link it with your estia address to get the [benefits](https://education.github.com/pack#offers) of being a students 
1. Go to [github.com](https://github.com/signup) and create an account using your **estia email address** 
2. You can select students

this email address will be used to sign your commits, if you use it on public repository it will be visible. Github offers you the possibility to have a private email  associated with your commits (you can't use it to receive mails.)
#### Get a private email address 
1.  In the upper-right corner of any page, click your profile photo, then click **Settings**.
2. In the "Access" section of the sidebar, click  **Emails**.
3. To keep your email address private when performing web-based Git operations, click **Keep my email addresses private**.![Image of checkbox to keep your email address private](https://docs.github.com/assets/cb-31265/images/help/settings/email_privacy.png)
4. Copy the email address (number-name@users.noreply.github.com) when you need to configure your git client. 
### Git Client Installation

If you are already using a specific git client, you can continue using this one. Otherwise we invite you to use smartgit. 

#### Instruction 
1. **Download:** the [portable bundle](https://www.syntevo.com/downloads/smartgit/smartgit-portable-21_2_2.7z)
2. **Unpack:**   unzip the downloaded 7z file into an arbitrary directory of your choice (depending on the available space on your computer, you may prefere `C:/programs/`)
 3. **Start**: Once unzipped : launch `smartgit.exe` in the `bin`  folder 
 4. **License**: Select the non commercial use only (third option). Wait 10 seconds, confirm and agree
 5. **User Info:** 
    - *User Name* will be used to sign your commits : Type your name or alias. Remember that this is what teachers will see when you commit. (And the rest of the world  on public project). 
    - *Email address* Use the email address of your [github account]. Prefer your estia address or the private address provided by github as it will help keep track of your production when submitting the Projet Génie Info. 
6. **ssh client:** 
  

## First Project - your github page 

Your first project will be to create you personal page on Github. We invite you to create your public profile, you are free to select the content and the design your page as you wish. However this page will be public and you are producing it in the context of a class. **Stay classy**

> The aim of the project is to try hands on the concepts seen in class : 
    - Staging modifications
    - Creating Commits
    - Creating Branches
    - Merging Branches

1. You will start **locally** by iteratively modifying your page : **the goal is to make small change and commits regularly to handle the concepts,** not creating the page in one go. 
2. You will then work with a remote repository on Github. This repository will have a *specific name*  if you want it to work as your public page.

### Start from scratch 
1. Create an empty folder named `githubPage` in your preferred directory (where you want your projects to be stored, maybe document/1a/info/)
2. Select a folder 

#### Your first commit 
Your first commit will be a readme file. 
A README is a text file that introduces and explains a project. It contains information that is commonly required to understand what the project is about. 
It should explain how to install, use or contribute to your project. 

It should be the first file you create on a project as it will give you the habit of documenting your projects. Readme are usually written in a format call [markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) that allows you to easily write formatted text with a text editor. 

Today, we will use it to mark what we have to do for this activity. 

```markdown 
# My page
This will be my home page

## ToDo list
- [ ] README
  - [ ] Create your first commit with this Readme
  - [ ] Amend the previous commit to check the first and second box.
- [ ] First Commits : Index.html
  - [ ] Create a bare index.html (just the basic structure with no content)
  - [ ] Add and commit some elements about you (Your name, a short bio)
  - [ ] Add and commit some more elements about you (Your name, a short bio)
- [ ] First Branch : Style
  - [ ] Create a branch name style and check it out
  - [ ] Create an empty style.css file and commit it.
  - [ ] Add some style to your page and commit them
- [ ] First fast-forward Merge
  - [ ] Go back to the main Branch
  - [ ] Merge Style into main ( fast-forward )
  - [ ] include the css into your html
  - [ ] Commit the new index.html
- [ ] First Merge-Commit
  - [ ] checkout the branch style
  - [ ] Add some more style and commit
  - [ ] checkout the branch main
  - [ ] Merge the change from style
```
### Linear History 
#### Create an empty webpage
- Create an empty file called index.html
- Stage the newly created file `index.html`
- Commit the staged modification, give this commit a meaningful comment 
- 
#### Create the webpage 
- Add a basic html skeleton 
```html
<!DOCTYPE html>
<html lang="fr" dir="ltr">
  <head>
    <meta charset="utf-8">
    <title> </title>
  </head>
  <body>
    
  </body>
</html>
```
- Stage and commit this modification 

```mermaid
flowchart BT
   Init(56fa61<br>Initial commit) --> A(819ab1<br>Empty Page<br>Just an empty index.html)
   A --> B(c0f3ee<br>Skeleton<br>Added some basic html structure to the html document)
```
#### Linear History : Add some content and commit regularly 
- Add some content about you ( Personal Info, Formation, Experience, )
- Stage 
- Commit 
- Repeat until you have 

![](https://mermaid.ink/img/pako:eNo1kNtqAjEQhl9lyNUKWiql0i4ieFjBQkGwl3szJrMamoMkE6qI795str2b-f4Dk9yF9IpELTrjf-QZA8Pqq3UAsHOaq9dZh7Pp_BgW_arRgPTWah7BZLKAZfU2fcdj0Rt74Rvs8UT99pEiAzqgQrVTdH06szWjUr0s6VUln7sXKv7DNxli7_p5qRQpiN4SHDFqCX0QIockOQUC9sBnGqjyMllyPPSuSu-62lOI3uVjd67zg7Qu0qba-mCRtXcD3hTcVM31QkGTkzTwpvBt9amjJGPQ-RRHYiws5bhW-b_uva8V-RJLrajzqKjDZLgVrXtka7ooZGqUZh9E3aGJNBaY2B9uToo6P4f-TRuNp4D2z_X4BUD9g8o)
%%
```mermaid
flowchart BT
   Init(56fa61<br>Initial commit) --> A(819ab1<br>Empty Page<br>Just an empty index.html)
   A --> B(c0f3ee<br>Skeleton<br>Added some basic html structure to the html document)
   B --> C(Personal Info)
   C --> D(Formation)
   D --> E(Experience)
   E --> F(Miscellanous)
```
%%

Things to try : 
- modify a commit message : Come back to your commits and add more information to your commits message 
- amend a commit : Check your last commit and 
### Unlinear History 
#### Branches 
![](https://mermaid.ink/img/pako:eNo1kFtrAjEQhf_KkKcVtFRKpZUqeFnBgiC0j9uHMZnV0FwkmVBF_O_NZtunzHznzGEmNyG9IjEVrfE_8oSBYfnZOADYOs3V86TFyfjtEOZdq9GA9NZqHsBoNIdF9TJ-xUPRa3vmK-zxSF33niIDOqBCtVN0eTixNYMSvSjTy0o-tk9U_B_fZIi96-qFUqQgektwwKgldIMQOSTJKRCwBz5RT5WXyZLjPndZclfVnkL0Li-7da3vpVWR1tXGB4usvevxuuC6qi9nCpqcpJ7XhW-qnY6SjEHnU-wVi5EpzHfl-YLZLNsaJ4bCUk7WKn_lrTM2Ii9pqRHTXCpqMRluROPu2ZrOCplqpdkHMW3RRBoKTOw_rk6Kab6U_k1rjceA9s91_wVtsYyP)
*Commit graph with the main branch, the star indicate the HEAD*
%%
```mermaid
flowchart BT
   Init(56fa61<br>Initial commit) --> A(819ab1<br>Empty Page<br>Just an empty index.html)
   A --> B(c0f3ee<br>Skeleton<br>Added some basic html structure to the html document)
   B --> C(Personal Info)
   C --> D(Formation)
   D --> E(Experience)
   E --> F(Miscellanous)
   master>Master] ==> F
```
%%

- Create a branch named CSS 
- Checkout that branch
![](https://mermaid.ink/img/pako:eNpdkdtKAzEQhl9lyNUKrVhE0aKFHragKIjt5Xoxm8x2g5ukJBOsiO9uNl3xkJtkvn9mMvnzIaRTJKai6dybbNEzPDxXFtIKsd553LcgnTGaw5Eq7UmydhYWWziiO6u5uLhs8HJyU_tZH2rshrITGI9nMC-uJtdYZ700e36HJ9xRH93HwIAWKFNtFR1OWzbdybH3PJcvCnnWnFMu2LxSR-xsf54rRQqCMwQ1Bi2hr4TAPkqOnoAdcEtHqpyMhiwPjRe58bJ4Ih-cTePe2cYN2jJrq2LtvMH-rQNfZV4W5WFPXpOVNAhlFtbFow6Sug6ti2GQyKp_dtYerWxp8POvp9sF_GCDgcnPHvP2Are36YofVYYwW242v3m6S4yEoTS1VulPP3paiWSBoUpM01FRg7HjSlT2M6XGvUKmUml2Xkwb7AKNBEZ2m3crxTT5SN9JK41pfDNkfX4BkpCz9A) 
*Commit graph with two branches main and css pointing the same commit*
- Add a CSS file and commit
- Add some CSS and commit

![](https://mermaid.ink/img/pako:eNpdkdtKJDEQhl-lyFUEXRRZWYd1YA49HlAQZy_bi-qk2g52kiGpoCK--6bTWYTNTZLvr_pTVfkUymsSC9GP_k0NGBjun1oHecXUvQQ8DKC8tYbjTLUJpNh4B-s_MKNbZ1j-vOjx4ux3F5bT1eBY047g5GQJK_nr7BK7ojf2wB_wiC803e5SZEAHVKhxmt5_DGzHo9l7VdLXUp3251QS9q80Ens3nVdak4boLUGH0SiYMiFySIpTIGAPPNBMtVfJkuNqvC7GG_lIIXqXy711va_apmhbufPB4tRr5dvCG9m8HygYcoqq0BRhJx9MVDSO6HyKVdoV6VrOXW_2-8qvC7-R61L3Nyen_xt_F9Cpger8p2UxMoXlQ9me4eoqv_2tqhiX2W_mN4VnU3EsLOV2jM6f_TnRVuTZWGrFIh819ZhGbkXrvnJoOmhkarRhH8SixzHSscDEfv_hlFjkAdO_oK3BXKetUV9_AWqLuZo)
CSS branch is two commits in advance
%%
```mermaid
flowchart BT
   Init(56fa61<br>Initial commit) --> A(819ab1<br>Empty Page<br>Just an empty index.html)
   A --> B(c0f3ee<br>Skeleton<br>Added some basic html structure to the html document)
   B --> C(Personal Info)
   C --> D(Formation)
   D --> E(Experience)
   E --> F(Miscellanous)
   master>Master] ==> F
```
%%

- Checkout the main/master branch






### Create an Empty project on Github
#### Git Push

#### Readme
 If you have correctly created your README.md file at the top of your repository, Github will display it when you open your repository on github.com. 

#### Cloning 
1. Commit and push all your change. 
2. **Delete your local repository**
3. Clone the project back from github


