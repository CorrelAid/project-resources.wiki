Welcome to the project resources wiki!

Here you can find info on how to set up and contribute code to the project:

- [[First time setup of git and Github|1-First-time-setup]]
- [[Github workflow to contribute code|2-Github-workflow]]
- [[Review contributions of others|3-Review-pull-requests]]
- [[Coding guidelines for the project|4-Coding-guidelines]]

If you have any questions or problems that are not covered here, just ask Selina on Slack or [via Email](mailto:selina.baldauf@fu-berlin.de).

# Add this wiki to your new repository

⚠️ this will potentially overwrite existing content in your wiki ⚠️ See note on step 5. 

1. create the first page of your own wiki by going to the wiki tab of _your_ repository and adding the default "Home" page that GitHub suggests
2. clone the project resources wiki locally

```
git clone https://github.com/CorrelAid/project-resources.wiki.git [YOUR REPOSITORY NAME]-wiki
```

3. change into the directory 

```
cd [YOUR REPOSITORY NAME]-wiki
```

4. set the git remote to the wiki of _your_ repository

```
git remote set-url origin https://github.com/CorrelAid/[YOUR REPOSITORY NAME].wiki.git
```

5. pull the existing commit(s) of your wiki: there should only be the one initial commit. 

```
git pull --allow-unrelated-histories -X ours
```

`-allow-unrelated-histories` allows us to pull the commit from your wiki into the commit history of the project resources wiki. 
`-X ours` means that we always take the content of the project resources wiki in case of merge conflicts. If you have already content in your wiki, you can omit this option and fix potential merge conflicts to keep your own content. 


6. add content of project resources wiki and push

```
git add . && git commit -m 'content from project resources wiki'
git push
```
