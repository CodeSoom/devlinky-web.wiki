# Github
### Wiki 작성팁
https://gist.github.com/ihoneymon/652be052a0727ad59601


### Push
```
$ git push --set-upstream origin <branch_name>
```

### upstream 원격 저장소와 origin 원격 저장소간의 Sync 맞추기
```
$ git remote add upstream <url>

$ git checkout master
Switched to branch 'master'
Your branch is up to date with 'origin/master'.

$ git fetch upstream master
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0
Unpacking objects: 100% (1/1), 779 bytes | 77.00 KiB/s, done.
From https://github.com/CodeSoom/project-react-1-daadaadaah
 * branch            master     -> FETCH_HEAD
 * [new branch]      master     -> upstream/master

$ git rebase upstream/master
Successfully rebased and updated refs/heads/master.

$ git push

```

### upstream 원격 저장소의 PR 가져오기
```
$ git pull upstream pull/<PR_NUMBER>/head:pr-<PR_NUMBER> 
From https://github.com/codesoom/project-react-1-daadaadaah
 * [new ref]         refs/pull/20/head -> pr-20
Merge made by the 'recursive' strategy.
 README.md              | 29 ++++++++++++++++++++---------
 test/home_page_test.js |  2 --
 2 files changed, 20 insertions(+), 11 deletions(-)

# ex) $ git pull upstream pull/20/head:pr-20
```
