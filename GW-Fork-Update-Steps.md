The following steps were used to update the forked repo with the latest version and to merge our changes on top of the latest version.

1. Click the Sync button in the forked repo main page on GitHub to sync the master branch from the original repo to the forked repo
2. Run the following command on your local machine to grab the latest tags: git fetch upstream --tags
3. Run the following command to push the latest tags to your local machine: git push origin --tags
4. Create a new custom version branch based off the latest tag version:  
   git checkout tags/v3.2.0  
   git branch v3.2.0-custom
5. Push the new branch up to GitHub - used GitHub desktop
6. Create a pull request in GitHub with the base set to the new custom branch (v3.2.0-custom) merging the old custom branch (v3.1.5-custom)
7. After opening the PR, if there are conflicts, view the conflicts in GitHub, and fix them in GitHub
8. After fixing any conflicts, squash and merge the commits into one commit
9. Test the GW install on a local environment before deleting old custom branch (v3.1.5-custom)