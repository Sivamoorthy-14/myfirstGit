# Git Team Demo

This is a simple project for learning Git and GitHub with a real team-style workflow.

## What to do

1. Open the folder in VS Code:
   ```bash
   cd D:\GIT\git-team-demo
   code .
   ```

2. Initialize Git if needed:
   ```bash
   git init
   ```

3. Create a branch for your work:
   ```bash
   git checkout -b feature/update-demo-page
   ```

4. Edit `index.html` and save it.

5. Check the status:
   ```bash
   git status
   ```

6. Stage the file:
   ```bash
   git add index.html
   ```

7. Commit the change:
   ```bash
   git commit -m "Update demo page content"
   ```

8. Push the branch to GitHub:
   ```bash
   git push -u origin feature/update-demo-page
   ```

9. Open GitHub, create a Pull Request from `feature/update-demo-page` into `main`, review, and merge.

10. Update your local `main`:
    ```bash
    git checkout main
    git pull
    ```

11. Delete the branch when done:
    ```bash
    git branch -d feature/update-demo-page
    ```

## Notes
- Use a separate branch for each new task.
- Always pull latest `main` before starting your branch.
- Use clear commit messages.
- Pull Requests are how teams review and merge work.
