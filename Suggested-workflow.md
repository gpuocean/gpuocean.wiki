This is the suggested workflow, using private forks, short-lived branches, and pull requests.

## Setup
1. Start by forking the main repository to your own github user (button to the top right on github.com). This creates a copy of the whole repository, and will be your personal repository that you push to. Important: never push to the metno/gpuocean repository.

2. Clone your own repository to your computer using the following git command

    ```git clone git@github.com:<YOUR-GITHUB-USER>/gpuocean/gpuocean.git```

3. Add the upstream (READ ONLY!) to your remotes using

    ```
    git remote add upstream git@github.com:gpuocean/gpuocean.git
    git remote set-url --push upstream no-pushing-allowed
    ```

## Workflow 
1. Make sure you are on main

    ```git checkout main```

2. Make sure you are up-to-date with upstream/main

    ```git pull upstream main```

3. Create your new branch and check it out.

    ```git checkout -b <new_development_description>```

4. Do your changes. Commit often, and use descriptive commit messages. Try to only do one thing per commit (i.e., refactor, optimize, new development, etc. This should actually be per branch)

```
    git add ...
    git commit -m "Description here"
```

5. Push your branch with changes to your origin (NOT TO UPSTREAM!)

    ```git push origin <new_develpment_description>```

6. Create a pull request on Github.com with a descriptive message of what the pull request is for. Feel free to use phrases like ```@<username>: could you look at this?```, which for most people ends up with an email to their inbox.

7. Optional: To delete the feature/development-branch (AFTER PULL REQUEST HAS BEEN ACCEPTED!) use

    ```git push origin --delete <new_develpment_description>```

    To delete only the local branch use
    
    ```git branch -d <new_develpment_description>```

## On editing Pull Requests (from others)
https://help.github.com/articles/allowing-changes-to-a-pull-request-branch-created-from-a-fork/
https://coderwall.com/p/ffacww/editing-incoming-pull-requests
