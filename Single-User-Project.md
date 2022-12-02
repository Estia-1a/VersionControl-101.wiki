# Version Control System - Activity 1 
## Setup

### GitHub account creation 
*Note*: If you already have a personal GitHub account you can use it, you can link it with your Estia address to get the [benefits](https://education.github.com/pack#offers) of being a student 
1. Go to [github.com](https://github.com/signup) and create an account using your **estia email address** 
2. You can select student and add your estia id card to get the benefits or skip this step and register later on [github education](https://education.github.com/)
[![Video explaining how to create a student account on github](https://github.com/Estia-1a/VersionControl-101/blob/main/ressources/GithubRegistration.gif)](https://github.com/Estia-1a/VersionControl-101/raw/main/ressources/GithubRegistration.m4v)

This email address will be used to sign your commits, if you use it on public repository it will be visible. Github offers you the possibility to have a private email  associated with your commits (you can't use it to receive mails.)
#### Get a private email address 
1. In the upper-right corner of any page, click your profile photo, then click **Settings**.
2. In the "Access" section of the sidebar, click  **Emails**.
3. To keep your email address private when performing web-based Git operations, click **Keep my email addresses private**.![Image of checkbox to keep your email address private](https://docs.github.com/assets/cb-31265/images/help/settings/email_privacy.png)
4. Copy the email address (number-name@users.noreply.github.com) when you need to configure your git client. 
### Git Client Installation

If you are already using a specific git client, you can continue using this one. Otherwise, we invite you to use Smartgit. 

#### Instructions

If Smartgit is not installed start at step 1, otherwise launch smartgit and start at step 4. 

1. **Download:** the [portable bundle](https://www.syntevo.com/downloads/smartgit/smartgit-portable-21_2_2.7z)
2. **Unpack:**   unzip the downloaded 7z file into an arbitrary directory of your choice (depending on the available space on your computer, you may prefer `C:/programs/`)
 3. **Start**: Once unzipped : launch `smartgit.exe` in the `bin`  folder 
 4. **License**: Select the **First Option**, click continue anyway. You have a 30-day license, for longer use you can apply for an [academic licence](https://www.syntevo.com/register-non-commercial/#academic) with your net.estia.fr or etu.estia.fr adresse. 
 5. **User Info:** 
    - *User Name* will be used to sign your commits: Type your name or alias. Remember that this is what teachers will see when you commit. (And the rest of the world  on public project). 
    - *Email address* Use the email address of your [github account]. Prefer your estia address or the private address provided by github as it will help keep track of your production when submitting the Projet Génie Info. 
 6. **ssh client:**  Use smartGit as SSH client
 7. **Style:** Commits (Log History)
 8. **Privacy:** Choose what you want to send. 
 9. **What do you want to do** : Go to the next item in this activity : First Project 
[![Video explaining how to install smartgit](https://github.com/Estia-1a/VersionControl-101/blob/main/ressources/TutoSmartGit.gif)](https://github.com/Estia-1a/VersionControl-101/raw/main/ressources/tutoSmartGit.m4v)

## First Project - your GitHub page 
Your first project will be to create your personal page on GitHub. We invite you to create your public profile, you are free to select the content and the design your page as you wish. However, this page will be public, and you are producing it in the context of a class. **Stay classy**

> The aim of the project is to try hands-on the concepts seen in class: 
    - Staging modifications
    - Creating Commits
    - Creating Branches
    - Merging Branches


1. You will start **locally** by iteratively modifying your page: **the goal is to make small changes and commits regularly to handle the concepts,** not creating the page in one go. 
2. You will then work with a remote repository on GitHub. This repository will have a *specific name*  if you want it to work as your public page.

### Start from scratch 
1. Create an empty folder named `githubPage` in your preferred directory (where you want your projects to be stored, maybe `document/1a/info/`)
2. In the menu: Repository > Add or Create - Select the folder you created 

#### Your first commit 
Your first commit will be a README file. 
A README is a text file that introduces and explains a project. It contains information that is commonly required to understand what the project is about. 
It should explain how to install, use or contribute to your project. 

It should be the first file you create on a project as it will give you the habit of documenting your projects. READMEs are usually written in a format called [markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) that allows you to easily write formatted text with a text editor. 

Today, we will use it to mark what we have to do for this activity. 

```markdown 
# My page
This will be my home page

## ToDo list
 - [ ] 1. Local Repository 
  - [ ] 1.1) Create your first commit with this Readme
  - [ ] 1.2) Amend the previous commit to check the first and second box.
- [ ] 2. Linear History 
  - [ ] 2.1) First Commits: index.html
  - [ ] 2.1.1) Create a bare index.html (just the basic structure with no content)
  - [ ] 2.1.2) Add and commit some elements about you (Your name, a short bio)
  - [ ] 2.1.3) Add and commit some more elements about you (Formation, Experience ... )
- [ ] 3. Nonlinear History 
  - [ ] 3.1) First Branch: Style
    - [ ] 3.1.1) Create a branch name style and check it out
    - [ ] 3.1.2) Create an empty style.css file and commit it
    - [ ] 3.1.3) Add some style to your page and commit them
  - [ ] 3.2) First fast-forward Merge
    - [ ] 3.2.1) Go back to the main Branch
    - [ ] 3.2.2) Merge Style into main ( fast-forward )
    - [ ] 3.2.3) Include the CSS into your HTML
    - [ ] 3.2.4) Commit the new index.html
  - [ ] 3.3. First Merge-Commit
    - [ ] 3.3.1) checkout the branch style
    - [ ] 3.3.2) Add some more style and commit
    - [ ] 3.3.3) checkout the branch main
    - [ ] 3.3.4) Merge the change from style
 - [ ] 4. Remote Repository
```
Create the file Readme with .md extension.

### Local Repository
- Stage the Readme.md file
- Commit it with a meaningful comment, e.g. ( *docs: Add a readme* ) 
- Modify your Readme file to check the first and second boxes (add an x between the [])
- Stage the file 
- Amend the last Commit (check the checkbox *amend last commit* to add these modifications to the last commit) 

### Linear History 
You will learn to make changes and commit them regularly. Commits will follow one another in a linear way.

#### Create an empty webpage
- Create an empty file called index.html
- Stage the newly created file `index.html`
- Commit the staged modification, give this commit a meaningful comment ( e.g. *feat: Add and index.html* ) 

#### Create the webpage 
- Add a basic HTML skeleton 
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
- Stage and commit this last modification 

[![](https://mermaid.ink/img/pako:eNo1j81qw0AMhF9F6GRDUhpCQ2tCwCE5tKdCetyLvCvHS_cnrLW0IeTdu3bbm2b0jQbdUEfD2GDv4pceKAnsP1QAgNdgpXra9LRZbbu0m6QlBzp6b6WG5XIHbfW8eqFu3h_9Ra7wTmee1FseBSgAz64Nhr8fBvGunk-3c3pf6cd-zTN_-mTHEsM0t8awgTF6ho5Gq2EKwigpa8mJQSLIwL-uiTp7DlLjAj0nT9aUX25Ti8JCeVbYlNFwT9mJQhXuBc0XQ8JHYyUmbHpyIy-QssTTNWhsShX_QwdL50T-j7r_AMqAZsg)](https://mermaid.live/edit#pako:eNo1j81qw0AMhF9F6GRDUhpCQ2tCwCE5tKdCetyLvCvHS_cnrLW0IeTdu3bbm2b0jQbdUEfD2GDv4pceKAnsP1QAgNdgpXra9LRZbbu0m6QlBzp6b6WG5XIHbfW8eqFu3h_9Ra7wTmee1FseBSgAz64Nhr8fBvGunk-3c3pf6cd-zTN_-mTHEsM0t8awgTF6ho5Gq2EKwigpa8mJQSLIwL-uiTp7DlLjAj0nT9aUX25Ti8JCeVbYlNFwT9mJQhXuBc0XQ8JHYyUmbHpyIy-QssTTNWhsShX_QwdL50T-j7r_AMqAZsg)
#### Linear History: Add some content and commit regularly 
- Add some content about you (Personal Info like name, age, class, and a photo if you want - Formation - Professional Experience - Other things about you like your hobbies for example)
- **Stage** and **Commit** regularly (every commit should have a meaningful name)
- Repeat until you have something similar to (it would ideally have more commits):

[![](https://mermaid.ink/img/pako:eNo1kFtrAjEQhf_KkKcVtFRKpV1E8LKChYJgH_dlTGY1NBdJJlQR_3uz2fZt5jtnDjNzF9IrErXojP-RZwwMq6_WAcDOaa5eZx3OpvNjWPStRgPSW6t5BJPJApbV2_Qdj0Vv7IVvsMcT9d1HigzogArVTtH16czWjEr0skyvKvncvVDxH77JEHvX10ulSEH0luCIUUvoByFySJJTIGAPfKaBKi-TJcdD7qrkrqs9hehdXnbnOj9I6yJtqq0PFll7N-BNwU3VXC8UNDlJA28K31afOkoyBp1PMStiLCzlAK3yx-69sxV5F0utqHOpqMNkuBWte2RruihkapRmH0TdoYk0FpjYH25OijofRP-mjcZTQPvnevwCVDqElA)](https://mermaid.live/edit#pako:eNo1kFtrAjEQhf_KkKcVtFRKpV1E8LKChYJgH_dlTGY1NBdJJlQR_3uz2fZt5jtnDjNzF9IrErXojP-RZwwMq6_WAcDOaa5eZx3OpvNjWPStRgPSW6t5BJPJApbV2_Qdj0Vv7IVvsMcT9d1HigzogArVTtH16czWjEr0skyvKvncvVDxH77JEHvX10ulSEH0luCIUUvoByFySJJTIGAPfKaBKi-TJcdD7qrkrqs9hehdXnbnOj9I6yJtqq0PFll7N-BNwU3VXC8UNDlJA28K31afOkoyBp1PMStiLCzlAK3yx-69sxV5F0utqHOpqMNkuBWte2RruihkapRmH0TdoYk0FpjYH25OijofRP-mjcZTQPvnevwCVDqElA)

### Nonlinear History 
#### Branch and fast forward
[![](https://mermaid.ink/img/pako:eNpdkm9r2zAQxr_KoVFwRzJWxsrmrYEkdpqOFcqyl94LWTrFYvoTpDNtKf3ulWWNwPTGuud393Cn8wsTXiKrmTL-UQw8EPz81TlIJ479MfDTAMJbqynOqtQBBWnvYPMbZunOaao-Xyt-ffW9D6sp1NyUsktYLlewrr5cfeV95q090TM88CNO0Y8xEnAHmFXtJD59GMiay9l7ncs3lfioPmEuOPxFg-TddF9LiRKitwg9j1rAVAmRwihoDAjkgQacVenFaNFRMd5k4231gCF6l9q9c8oXts2sqXY-WD7NWvQm623VPp0waHQCC2gz2FX3Ogo0hjs_xoIuLmCX6W01D749HM7oNqN9tcndnxE6-d8S-sCdGLBsYTqWR8Kwus-f93_g5ia1cMbJXcS4Sp4z2meUjTsnDI-xOMC-XTffitagyjEo72j5iPo4UN17IzEslDamfqek6hxbMIvpcbRMv87L5Nyx9NIWO1anq0TFR0Md69xrSh1PkhO2UpMPrFbcRFwwPpI_PDvB6rQu_JfUaJ7mtSXr9Q249tNO)](https://mermaid.live/edit#pako:eNpdkm9r2zAQxr_KoVFwRzJWxsrmrYEkdpqOFcqyl94LWTrFYvoTpDNtKf3ulWWNwPTGuud393Cn8wsTXiKrmTL-UQw8EPz81TlIJ479MfDTAMJbqynOqtQBBWnvYPMbZunOaao-Xyt-ffW9D6sp1NyUsktYLlewrr5cfeV95q090TM88CNO0Y8xEnAHmFXtJD59GMiay9l7ncs3lfioPmEuOPxFg-TddF9LiRKitwg9j1rAVAmRwihoDAjkgQacVenFaNFRMd5k4231gCF6l9q9c8oXts2sqXY-WD7NWvQm623VPp0waHQCC2gz2FX3Ogo0hjs_xoIuLmCX6W01D749HM7oNqN9tcndnxE6-d8S-sCdGLBsYTqWR8Kwus-f93_g5ia1cMbJXcS4Sp4z2meUjTsnDI-xOMC-XTffitagyjEo72j5iPo4UN17IzEslDamfqek6hxbMIvpcbRMv87L5Nyx9NIWO1anq0TFR0Md69xrSh1PkhO2UpMPrFbcRFwwPpI_PDvB6rQu_JfUaJ7mtSXr9Q249tNO)
*Commit graph with the main branch, the star indicate the HEAD*
- Create a branch named "CSS"
- Checkout that branch (Double-click on "CSS" branch in the "Branches view" and confirm the Check Out dialog that comes up)
[![](https://mermaid.ink/img/pako:eNpdkm9r2zAQxr_KoVFwRzJWxsrqrYEkdtqOFcqyl94LWTrFYvoTpDNtKf3uk2WVjOmNdc_v7uFO5xcmvERWM2X8oxh4IPjxs3OQThz7Q-DHAYS3VlOcVakDCtLeweYXzNKd01R9vlT88uJbH1ZTqLkpZeewXK5gXX25uOJ95q090jM88ANO0fcxEnAHmFXtJD59GMia89l7ncs3lfioPmEu2P9Bg-TddF9LiRKitwg9j1rAVAmRwihoDAjkgQacVenFaNFRMd5k4231gCF6l9q9c8oXts2sqXY-WD7NWvQm623VPh0xaHQCC2gz2FX3Ogo0hjs_xoLOzmCX6U01D77d70_oJqPbapO7PyF08r8l9IE7MWDZwnQsj4RhdZ8_73_D9XVq4YRFjKtk-K-eXTsnDI9x4nDbrpuvRWhQ5RiUd7R8RH0YqO69kRgWShtTv1NSdY4tmMX0LFqmn-Zlsu1YemOLHavTVaLio6GOde41pY5HyQlbqckHVituIi4YH8nvn51gdVoUviU1mqdJbcl6_QsaMNGf)](https://mermaid.live/edit#pako:eNpdkm9r2zAQxr_KoVFwRzJWxsrqrYEkdtqOFcqyl94LWTrFYvoTpDNtKf3uk2WVjOmNdc_v7uFO5xcmvERWM2X8oxh4IPjxs3OQThz7Q-DHAYS3VlOcVakDCtLeweYXzNKd01R9vlT88uJbH1ZTqLkpZeewXK5gXX25uOJ95q090jM88ANO0fcxEnAHmFXtJD59GMia89l7ncs3lfioPmEu2P9Bg-TddF9LiRKitwg9j1rAVAmRwihoDAjkgQacVenFaNFRMd5k4231gCF6l9q9c8oXts2sqXY-WD7NWvQm623VPh0xaHQCC2gz2FX3Ogo0hjs_xoLOzmCX6U01D77d70_oJqPbapO7PyF08r8l9IE7MWDZwnQsj4RhdZ8_73_D9XVq4YRFjKtk-K-eXTsnDI9x4nDbrpuvRWhQ5RiUd7R8RH0YqO69kRgWShtTv1NSdY4tmMX0LFqmn-Zlsu1YemOLHavTVaLio6GOde41pY5HyQlbqckHVituIi4YH8nvn51gdVoUviU1mqdJbcl6_QsaMNGf)
*Commit graph with two branches main and css pointing the same commit*
- Add a CSS file and commit ( *feat: Add a CSS page for style* ) 
- Add some CSS and commit
[![](https://mermaid.ink/img/pako:eNpdkm9r2zAQxr_Kob1xR1JWxsrqtYEkdpqOFsqyl94LWTrFYvoTpDNtKf3ulWWNwvTGut9z91h30isTXiKrmTL-SQw8ENz_6hykFcf-GPhpAOGt1RRnKnVAQdo72PyGGd05TdW3S8UvL677sJpCzU0pO4PlcgXr6vvFFe-z3toTvcAjP-IU_RwjAXeAmWon8fl8IGvOZu91Lt9U4ov6irng8BcNknfTfi0lSojeIvQ8agFTJUQKo6AxIJAHGnCm0ovRoqNivMnG2-oRQ_QuHffOKV-0bdaaaueD5VOvhTeZt1X7fMKg0QksQpuFXfWgo0BjuPNjLNIuS7fV3PX2cCj8NvN9tcnn_uDo5H_j7wN3YsAy_2lZHgnD6iF_Pv-Bm5v08w9ZxLhKhjPfZ55dOycMj3HSYd-umx8FNKhyDMo7Wj6hPg5U995IDAuljak_Kak6xxbMYhqIlum5vE62HUvTtdixOm0lKj4a6ljn3lLqeJKcsJWafGC14ibigvGR_OHFCVanK8J_SY3mqVNbst7eAXSC0M0)](https://mermaid.live/edit#pako:eNpdkm9r2zAQxr_Kob1xR1JWxsrqtYEkdpqOFsqyl94LWTrFYvoTpDNtKf3ulWWNwvTGut9z91h30isTXiKrmTL-SQw8ENz_6hykFcf-GPhpAOGt1RRnKnVAQdo72PyGGd05TdW3S8UvL677sJpCzU0pO4PlcgXr6vvFFe-z3toTvcAjP-IU_RwjAXeAmWon8fl8IGvOZu91Lt9U4ov6irng8BcNknfTfi0lSojeIvQ8agFTJUQKo6AxIJAHGnCm0ovRoqNivMnG2-oRQ_QuHffOKV-0bdaaaueD5VOvhTeZt1X7fMKg0QksQpuFXfWgo0BjuPNjLNIuS7fV3PX2cCj8NvN9tcnn_uDo5H_j7wN3YsAy_2lZHgnD6iF_Pv-Bm5v08w9ZxLhKhjPfZ55dOycMj3HSYd-umx8FNKhyDMo7Wj6hPg5U995IDAuljak_Kak6xxbMYhqIlum5vE62HUvTtdixOm0lKj4a6ljn3lLqeJKcsJWafGC14ibigvGR_OHFCVanK8J_SY3mqVNbst7eAXSC0M0)
*CSS branch is two commits in advance*
- Checkout the main/master branch (Double-click on the master branch in the "Branches view" and confirm the Check Out dialog that comes up)
- Merge the modifications from CSS into master 
- Include your CSS into your HTML
- Commit new index.html
[![](https://mermaid.ink/img/pako:eNpdkttq3DAQhl9lUG-cslsaSkPrJAu7a28ONBC6uXQuZGm0FtVhkcYkIeTdK8sqCdWNNN8_86MZ6ZUJL5HVTBn_JAYeCH797hykFcf-EPhxAOGt1RRnKnVAQdo72DzAjG6cpur7meJnpxd9WE2h5qaUncByuYJ19eP0J--z3tojvcA9P-AU3Y6RgDvATLWT-PxlIGtOZu91Lt9U4qv6hrlg_wcNknfTeS0lSojeIvQ8agFTJUQKo6AxIJAHGnCm0ovRoqNivMnG2-oeQ_QuXffGKV-0bdaaaueD5VOvhTeZt1X7fMSg0QksQpuFXXWno0BjuPNjLNIuS1fV3PV2vy_8KvPrapPv_c7Ryf_G3wfuxIBl_tOyPBKG1V3ePj_C5WVyepdFjKtk-JFn184Jw2Ms5XDdrpvzwhpUOQblHS2fUB8GqntvJIaF0sbUn5RUnWMLZjHNRMv0Y14n546lAVvsWJ2OEhUfDXWsc28pdTxKTthKTT6wWnETccH4SH7_4gSr0yvhv6RG89SsLVlvfwEOstIS)](https://mermaid.live/edit#pako:eNpdkttq3DAQhl9lUG-cslsaSkPrJAu7a28ONBC6uXQuZGm0FtVhkcYkIeTdK8sqCdWNNN8_86MZ6ZUJL5HVTBn_JAYeCH797hykFcf-EPhxAOGt1RRnKnVAQdo72DzAjG6cpur7meJnpxd9WE2h5qaUncByuYJ19eP0J--z3tojvcA9P-AU3Y6RgDvATLWT-PxlIGtOZu91Lt9U4qv6hrlg_wcNknfTeS0lSojeIvQ8agFTJUQKo6AxIJAHGnCm0ovRoqNivMnG2-oeQ_QuXffGKV-0bdaaaueD5VOvhTeZt1X7fMSg0QksQpuFXXWno0BjuPNjLNIuS1fV3PV2vy_8KvPrapPv_c7Ryf_G3wfuxIBl_tOyPBKG1V3ePj_C5WVyepdFjKtk-JFn184Jw2Ms5XDdrpvzwhpUOQblHS2fUB8GqntvJIaF0sbUn5RUnWMLZjHNRMv0Y14n546lAVvsWJ2OEhUfDXWsc28pdTxKTthKTT6wWnETccH4SH7_4gSr0yvhv6RG89SsLVlvfwEOstIS)
*Css was ahead from master it should result in a fastfoward*

#### Branch and merge commit 

- Check out CSS branch
- Modify your stylesheet (i.e. your CSS file) 
```CSS
h1 {
  font-size: 70px;
  color: green;
}
```
- Commit
[![](https://mermaid.ink/img/pako:eNpdkt1qGzEQhV9FqDdKsUtDaWi3jcH2rmOXGkLdy-2FVhp5RfVjpBFJCHn3aLUqgepmNd-ZOdJo9pkKL4E2VBn_IEYekPz81TuSV0zDOfDLSIS3VmOcqdQBBGrvyOY3mdHBaWSfbxS_uf4-hNUUam5q2RVZLldkzb5cf-VD0Tt7wSdyz88wRT9SRMIdgUK1k_D4YURrrmbvdSnfMPFRfYJScPoLBtC7ab-WEiSJ3gIZeNSCTJUkYkgCUwCCnuAIM5VeJAsOq_GmGG_ZPYToXb7uwSlftW3RWrbzwfKp18rbwjvWPV4gaHACqtAVYceOOgowhjufYpV2Rbpjc9fb06nyu8L3bFPu_cb3hR_Y0UutdO5ulmYRnPxvNkPgToxQhzMtyyNCWB3L5_0fcnubj3mTRYyrbDnzQ-HFtXfC8Bgnney7dfutghZUiYnyDpcPoM8jNoM3EsJCaWOad0qq3tEFtZBfS8v8Lz1Ptj3NT2-hp03eSlA8Gexp715yarpIjtBJjT7QRnETYUF5Qn96coI2eX7wL6nVPHdqa9bLK_qe2Mg)](https://mermaid.live/edit#pako:eNpdkt1qGzEQhV9FqDdKsUtDaWi3jcH2rmOXGkLdy-2FVhp5RfVjpBFJCHn3aLUqgepmNd-ZOdJo9pkKL4E2VBn_IEYekPz81TuSV0zDOfDLSIS3VmOcqdQBBGrvyOY3mdHBaWSfbxS_uf4-hNUUam5q2RVZLldkzb5cf-VD0Tt7wSdyz88wRT9SRMIdgUK1k_D4YURrrmbvdSnfMPFRfYJScPoLBtC7ab-WEiSJ3gIZeNSCTJUkYkgCUwCCnuAIM5VeJAsOq_GmGG_ZPYToXb7uwSlftW3RWrbzwfKp18rbwjvWPV4gaHACqtAVYceOOgowhjufYpV2Rbpjc9fb06nyu8L3bFPu_cb3hR_Y0UutdO5ulmYRnPxvNkPgToxQhzMtyyNCWB3L5_0fcnubj3mTRYyrbDnzQ-HFtXfC8Bgnney7dfutghZUiYnyDpcPoM8jNoM3EsJCaWOad0qq3tEFtZBfS8v8Lz1Ptj3NT2-hp03eSlA8Gexp715yarpIjtBJjT7QRnETYUF5Qn96coI2eX7wL6nVPHdqa9bLK_qe2Mg)
*CSS branch is one commit in advance*

- Check out master branch
- Modify your stylesheet (i.e. your CSS file)
```CSS
p {
  color: red;
}
```
- Commit
[![](https://mermaid.ink/img/pako:eNpdkl9r2zAUxb_KRXtRRzJWxsrmrgEndpqUBcrSR-9Blq5iMf0JkkxbSr_7ZFmjrHqR7u_ce9Cx_EK4E0gqIrV75APzEX7-6iykFcb-5Nl5AO6MUTHMVCiPPCpnYf0AM9pbFenXK8muLn_0fjWViukydgHL5Qpq-u3yO-uz3ppzfIZ7dsKpuhtDBGYBM1VW4NOnIRp9MXvXeXxN-Wf5BfPA8Q9qjM5O51oIFBCcQehZUBymSQjRjzyOHiE6iAPOVDg-GrSxGK-z8Ybeow_OpuvurXRF22StoVvnDZuyFt5k3tL26YxeoeVYhDYLW3pQgaPWzLoxFGmbpVs6p94cj4XfZr6j63zvN77LfE8PTiipUrr30h2trUupPJj_W-YmtOLd8_WeWT5geb9pGRYi-tUhbx9_w81Nsn2TeQirZDnzfebZtbNcsxDKOOzaurkurEGZa5DOxuUjqtMQq95pgX4hldbVBylkZ8mCGEzfVIn0x71Mzh1JUQx2pEpHgZKNOnaks6-pdTwLFrEVKjpPKsl0wAVhY3THZ8tJlV4Z_zU1iqWwpnS9_gXVVeRN)](https://mermaid.live/edit#pako:eNpdkl9r2zAUxb_KRXtRRzJWxsrmrgEndpqUBcrSR-9Blq5iMf0JkkxbSr_7ZFmjrHqR7u_ce9Cx_EK4E0gqIrV75APzEX7-6iykFcb-5Nl5AO6MUTHMVCiPPCpnYf0AM9pbFenXK8muLn_0fjWViukydgHL5Qpq-u3yO-uz3ppzfIZ7dsKpuhtDBGYBM1VW4NOnIRp9MXvXeXxN-Wf5BfPA8Q9qjM5O51oIFBCcQehZUBymSQjRjzyOHiE6iAPOVDg-GrSxGK-z8Ybeow_OpuvurXRF22StoVvnDZuyFt5k3tL26YxeoeVYhDYLW3pQgaPWzLoxFGmbpVs6p94cj4XfZr6j63zvN77LfE8PTiipUrr30h2trUupPJj_W-YmtOLd8_WeWT5geb9pGRYi-tUhbx9_w81Nsn2TeQirZDnzfebZtbNcsxDKOOzaurkurEGZa5DOxuUjqtMQq95pgX4hldbVBylkZ8mCGEzfVIn0x71Mzh1JUQx2pEpHgZKNOnaks6-pdTwLFrEVKjpPKsl0wAVhY3THZ8tJlV4Z_zU1iqWwpnS9_gXVVeRN)
*Master branch and CSS branch evolved at the same time*

- Merge the modification from CSS into master 
[![](https://mermaid.ink/img/pako:eNplkl9v2yAUxb8KYi90SqZV06rNWyPlj9MkW6pq2aP3gOESo8ElAqy0qvrdhzFVq44Xc3_n3iOO4ZEKJ4FWVBl3Fh33kfz81SBJK_Tt0fNTR4SzVscwUqk9iKgdksVvMqIt6sg-Xyl-dfm99bOh1NyUsQsync7InH25_MrbrNf2FB_IHT_CUO36EAlHAplqlHD_oYvWXIze8zy-YOKj-gR54PAXDESHw34uJUgSnAXS8qAFGSZJiL4XsfdAoiOxg5FKJ3oLGIvxIhsv2R344DAdd4vKFW2ZtRVbO2_5kLXwVeY1q-9P4DWggCLUWVizvQ4CjOHo-lCkdZZu2Jh6eTgUfpP5hi3yuV_4JvMt2zuplU7p3ko7NkeXUnli_2_Z5pYf7BbOr-hupA2OJaB8c8Ot5yg6KFc8LMtDBD_b58_7P-T6Ohs8yyKEWfJ_zbNrg8LwEMo42dTz1bfCVqByTZTDOD2DPnaxap2R4CdKG1O9U1I1SCfUQvrtWqZH-Tg4NzSltdDQKm0lKN6b2NAGn1Jrf5I8Qi11dJ5WipsAE8r76A4PKGiVHgI8N600T2Ft6Xr6B-HN7EE)](https://mermaid.live/edit#pako:eNplkl9v2yAUxb8KYi90SqZV06rNWyPlj9MkW6pq2aP3gOESo8ElAqy0qvrdhzFVq44Xc3_n3iOO4ZEKJ4FWVBl3Fh33kfz81SBJK_Tt0fNTR4SzVscwUqk9iKgdksVvMqIt6sg-Xyl-dfm99bOh1NyUsQsync7InH25_MrbrNf2FB_IHT_CUO36EAlHAplqlHD_oYvWXIze8zy-YOKj-gR54PAXDESHw34uJUgSnAXS8qAFGSZJiL4XsfdAoiOxg5FKJ3oLGIvxIhsv2R344DAdd4vKFW2ZtRVbO2_5kLXwVeY1q-9P4DWggCLUWVizvQ4CjOHo-lCkdZZu2Jh6eTgUfpP5hi3yuV_4JvMt2zuplU7p3ko7NkeXUnli_2_Z5pYf7BbOr-hupA2OJaB8c8Ot5yg6KFc8LMtDBD_b58_7P-T6Ohs8yyKEWfJ_zbNrg8LwEMo42dTz1bfCVqByTZTDOD2DPnaxap2R4CdKG1O9U1I1SCfUQvrtWqZH-Tg4NzSltdDQKm0lKN6b2NAGn1Jrf5I8Qi11dJ5WipsAE8r76A4PKGiVHgI8N600T2Ft6Xr6B-HN7EE)
*Result of a 3-way merge*

### Working with a Remote
For now, you only have a local project.
This step will explain how to `push` your project to a remote repository on GitHub.

#### Create an empty repository
1. Go to github.com
2. Create a new **public** repository named _username_.github.io, where _username_ is your username
  - Example: my username is dhmmasson, my repository is dhmmasson.github.io
  - The repository should be public 
  - The repository should be **empty** (do not initialize this repository)
3. Copy the resulting url: 
  - For the username dhmmasson, the url looks like that: https://github.com/dhmmasson/dhmmasson.github.io.git

#### Git Push
1. Go back to smartgit, in your local repository.
2. In the menu Remote > Add 

#### Git Token
GitHub prevents you from using a simple login/password workflow. You need to create a specific `access token`
1. On GitHub, go to settings (by clicking on your profile picture)
2. Go to `developer settings` (left menu, very bottom)
3. Click on `personal access token`
4. Click on generate a token (with a meaningful name). **Warning**: Make sure to check all permission(s) you want to grant!
5. Copy your token as you will need it during the next step. Careful, once you leave the page, the token won't be visible anymore. (But don't worry, you can perform these few steps again if necessary). 

#### Cloning 
1. Commit and push all your change.
    - If SmartGit asks for the login/password, use your access token (previous step) instead of your password.  
    - Click `save credentials` to make sure you do not have to worry about it anymore!  
2. Visit the repository on github (https://github.com/<USERNAME>/<USERNAME>.github.io) 
2. **Delete your local repository**
3. Clone the project back from github

## Collaborative work 

Git and Github are great to work on collaborative works, in this activity you will create a website in groups of two, first alternating modifying the documents and then working concurrently: 

### Create a shared repository  
1. Create a repository 
  - Create **ONE** new repository on Github, you can initialize it with a Readme and a License (e.g. MIT) 
  - In Settings > Access > Add the other member of the group as an admin of the repository 
2. Clone the repository (Both members)

### Contribute to the project 
3. Repeat the step of the single-user projects
  - One member creates an index.html, **stages**, **commits** and **pushes** his modification on the remote repository
  - The other members pull the modification and add a paragraph **stages**, **commits** and **pushes** his modification on the remote repository
  - Repeat several times (adding paragraph, CSS ...), before editing the files at same times. Commits and push as often as possible.