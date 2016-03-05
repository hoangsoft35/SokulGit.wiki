- Branch naming convention:
  - sk_[feature/bug]_[shorttaskname]
```json
from develop
git checkout -b sk_something
git push -f origin sk_something

do something
git add -A
git commit -m "commit 1"
git push -f origin sk_something

do something
git add -A
git commit -m "commit 2"
git push -f origin sk_something

do something
git add -A
git commit -m "commit 3"
git push -f origin sk_something

git rebase -i HEAD~3

git checkout develop
git pull origin develop
git checkout sk_something
git rebase develop
git checkout develop
git merge sk_something
git push origin develop
```