# Research Flow

## Setup
```
$ brew install git-flow
```

## Flow
1. Issueを作る
2. Projectに入れる
3. Milestoneに入れる
4. 終わったらIssueをcloseする

## Github flow
- コーディングが伴うIssueの場合
1. git flow
```
$ git checkout -b feature/<ISSUE_NUMBER>
$ git add
$ git commit
$ git push origin feature/<ISSUE_NUMBER>
```
2. Make Pull Request
3. Check
4. Merge to develop
5. Delete Branch
6. 
```
$ git checkout develop
$ git pull origin develop
```

## Etc
- commit|pull request comment に `close #ISSUE_NUMBER`を使うと楽。mergeされたときに自動でIssueをcloseしてくれる。
- たまに、`git remote prune origin`してremoteと同期しよう
- git flow command はめんどいやめておこう