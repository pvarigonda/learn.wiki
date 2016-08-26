### Amend author name email of commits
`# 87426dc is last good commit from where you want to start editing`

`git rebase -i -p 87426dc `

`# if you want to start from first commit instead`

`git rebase -i --root`

`# follow instructions to edit commits and save the file`

`# edit author information`

`git commit --amend --author="John Doe <john.doe@gmail.com>" --no-edit`

`# continue on to next marked commit for edit`

`git rebase --continue`

