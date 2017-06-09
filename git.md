`git help {command}`

`git config --global user.name ""`
`git config --global user.email ""`

`git init` create local repo

`git log`
using present tense describes what the commit does. (as opposed to past tense)
ex. `added readme` vs `create readme`

#### git add

- `git add docs/` by directory

- `git add *.txt` by file type in current directory

- `git add docs/*.txt` by file type in other directory

- `git add "*.txt"` quote --> by file type in entire project

#### git diff

- `git diff` **__unstaged__** differences since last commit

- `git diff --staged` differences between staged & last commit

#### Updating changed files

- `git reset HEAD <file>` unstage file

`HEAD` - last commit on current branch

**Discard unstaged changes**

`git checkout -- <filename>`
- `--` ensures we're not checking out a branch on accident
- `git checkout -- cats.html index.html` discard changes to multiple files

**Stage & Commit**
`git commit -a -m "<commit message>"` add & commit (won't add any files that aren't tracked)

**Undoing Commit**

`git reset --soft HEAD^`

- `--soft` reset into staging (keep changes)

`HEAD^` move to commit before `HEAD` (1 before the commit you want to undo)


`git reset --hard HEAD^` - undo last commit and all changes (basically delete commit entirely)

`git reset --hard HEAD^^` - undo last 2 commits and all changes

**Adding to a Commit**

Make changes you want & stage them, then:
`git commit --amend -m "<commit_message>"`
- `--amend` add to the last commit
- `<commit_message>` will override the previous commit message with this one.


### Git Remote

**Adding a Remote**

`git remote add origin https://github.com/...`

- `origin` how git will refer to the repo (can be different than repo name)

`git remote -v` - list remote branches

`git remote rm <name` - remove remote

