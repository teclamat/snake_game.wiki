1. Stage your changes and commit

        git commit -am "[SNAKE-###] Some commit message"

1. Check if there wasn't any changes in `master`

        git fetch origin
        git status

2. If git status says you're behind `origin/master` OR you and `origin/master` have diverged, rebase

        git rebase origin/master

3. If rebase has conflicts, resolve them

        git mergetool

4. When everything is ready, push your local branch to origin

        git push origin HEAD:snake/###/###

5. If task was finished, click on generated link in console to create merge request

        
