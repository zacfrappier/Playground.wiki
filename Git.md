### Git Flow

1) Create a new branch and switch to it
```
git checkout -b <new branch name>
```

2) Add and commit changes to this new branch
```
git add <file1> <file2>
git commit -m "your commit message"
```

3) Push your branch
```
git push --set-upstream origin <new branch name>
```

4) Create a Pull Request on Github

5) Get your Pull Request approved and merge it on Github

6) Change back to main and pull your merged changes
```
git checkout main
git pull
```

### Useful commands

Whenever you want to see the status of your local environment (which files have been modified or staged)
```
git status
```

When you want to compare your local changes to HEAD
```
git diff filename.txt
```

When you want to compare your staged changes to HEAD
```
git diff --cached filename.txt
```