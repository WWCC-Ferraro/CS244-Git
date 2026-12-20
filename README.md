# Homework 01: Git Source Control

### Initialize git

Your first task is to create a new barebones project. The project is for a simple website that informs users of basic information like the time and date. To get started, we’ll setup a page that has a single stylesheet and javascript source file.

Normally, you need to initialize a new git repo, or clone an existing one to your local machine. In our case, with Github Codespaces, this is done for us. To show me you understand the process, fill in the command below:

- [x] Create a new project folder called homework01
- [x] Move into the homework01 directory
- [ ] Initialize a git repo

```bash
mkdir homework01
cd homework01
# TODO: Command to initialize a git repo
```

---

### Create our initial files

Let's create three files we will need. You can do it via the IDE GUI or the CLI.

- [ ] index.html
- [ ] app.js
- [ ] style.css

```bash
touch index.html
touch app.js
touch style.css
```

Open the `index.html` and place the following content inside.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Homework 01</title>
        <link rel="stylesheet" href="style.css" />
    </head>
    <body>
        <h1>Hello World</h1>
        <script src="app.js"></script>
    </body>
</html>
```

Open `app.js` and place the following content inside.

```javascript
console.log('Application ready');
```

Open `style.css` and place the following content inside.

```css
// Empty for now
```

---

### Create our first commit

Now that we have some files with content, we need to add them to our git index for tracking. We will stage the files and then create a commit to create a checkpoint in history.

- [ ] Add the files to our staging area
- [ ] Create a commit

```bash
# TODO: Add the files to our staging area
# TODO: Create a commit
```

![Page initial state](./assets/initial-state.jpeg)

---

### Update our content

Now that we have a checkpoint, let's make changes to our content. It's best practice to make changes on a branch. This allows us to work on multiple features at the same time, as well as not disrupt other developers working in the same codebase.

- [ ] Create a branch for a new feature called `show-date`
- [ ] Checkout that branch (select it)

```bash
# TODO: Create your feature branch
# TODO: Ensure you are actively "pointing" to that branch after creating it
```

- [ ] Update your `index.html` to have the following body. Do not replace the `html` or `head` tags, just the `body`

```html
    <body>
        <h1>Hello World</h1>
        <p>Today is: <span id="date"></span></p>
        <script src="app.js"></script>
    </body>
```

- [ ] Update your `app.js` with the following content

```javascript
function writeDate() {
    const today = new Date();
    const formatter = new Intl.DateTimeFormat('en-us', {
        weekday: 'long',
        month: 'long',
        day: 'numeric',
        hour12: true
    });

    const dateEl = document.getElementById('date');
    dateEl.textContent = formatter.format(today);
}

writeDate();
```

With those changes in place, let's create a new commit and checkpoint.

> Don't forget to actually save the files, otherwise git will not see the changes as they only exist in the IDE's editor

- [ ] Stage your files
- [ ] Commit your files

```bash
# TODO: Command to stage your files
# TODO: Command to commit your files
```

---

### Merging work back into the trunk

We may make several of these commits before we're ready to merge our changes back into the main branch. Let's assume we're at that point. Merge your changes back into the `master` branch.

> Some tools have opted to change the default branch name from `master` to `main`. This is configurable. You can use `git branch` to see a list of branches.

- [ ] Merge your feature branch into your main trunk
- [ ] Clean up merged branch (delete)

```bash
# TODO: Command(s) to merge
# TODO: Command to clean up old branch
```

---

### Merge commits

Most projects have multiple developers working on a project, and even if they don’t you might find yourself bouncing between features. We’re going to simulate how two features can diverge and result in a merge commit. The next two features we’ll be adding are, a time to the go with the date, and a refresh button to update the date and time displayed

- [ ] Create a branch for the Time feature

```bash
# TODO: Create a feature branch called `feature-time`
```

> Remember, creating a new branch starts that branches HEAD at the current commit (unless explicitly specified). That means, ensure you are on the `main` branch before creating the `feature-time` branch

- [ ] Update the `app.js`

```javascript
function writeDate() {
    const today = new Date();
    const formatter = new Intl.DateTimeFormat('en-us', {
        weekday: 'long',
        month: 'long',
        day: 'numeric',
        hour: 'numeric',
        minute: 'numeric',
        hour12: true
    });

    const dateEl = document.getElementById('date');
    dateEl.textContent = formatter.format(today);
}

writeDate();
```

- [ ] Stage and commit the changes

```bash
# TODO: Stage and commit the changes to app.js
```

- [ ] Create another feature branch off of `main` called `feature-refresh

```bash
# TODO: Checkout the main branch
# TODO: Create a new feature branch
```

- [ ] Update the body of `index.html`

```html
    <body>
        <h1>Hello World</h1>
        <p>Today is: <span id="date"></span></p>
        <button id="refreshBtn" type="button">Refresh</button>
        <script src="app.js"></script>
    </body>
```

- [ ] Update the `app.js` (place at the end)

```javascript
// Place this after writeData();

var refreshEl = document.getElementById('refreshBtn');
refreshEl.addEventListener('click', writeDate);
```

- [ ] Stage and commit these changes

```bash
# TODO: Stage the changes
# TODO: Commit the changes
```

Now it's time to merge. We have two feature branches, both based on the `main` branch. Neither branch is aware of the other and they are both about get get merged into the `main` branch

- [ ] Merge the time feature
- [ ] Merge the refresh feature

```bash
# TODO: Merge feature-time branch into main branch
# TODO: Merge feature-refresh branch into main branch
```

> When you merge your second branch, a merge commit will be created. To exit VIM and use the default merge message you press `:wq <enter>`

- [ ] Clean up the old branches

```bash
# TODO: Delete both feature branches
```

![Page after merge commit](./assets/after-merge-commit-state.jpeg)

---

### Merge conflicts

Sometimes our commits modify the same sections of a file and git is unable to determine how to properly merge multiple changes. This results in a merge conflict where developers must tell Git how to proceed. We’ll simulate this now. The next two features that we’ll build is adding Bootstrap for styling, and a new Font that fits our desired theme.

- [ ] Create a branch off main called `feature-bootstrap`

```bash
# TODO: Create branch feature-bootstrap
```

- [ ] Update the head content of `index.html`

```html
    <head>
        <title>Homework 01</title>
        <link rel="stylesheet" href="https://stackpath.bootstrapcd
        n.com/bootstrap/4.4.1/css/bootstrap.min.css" integrity="sha384
        -Vkoo8x4CGsO3+Hhxv8T/Q5PaXtkKtu6ug5TOeNV6gBiFeWPGFN9MuhOf23Q9I
        fjh" crossorigin="anonymous">
        <link rel="stylesheet" href="style.css" />
    </head>
```

- [ ] Stage your changes
- [ ] Commit your changes

```bash
# TODO: Stage your changes
# TODO: Commit your changes
```

- [ ] Create a feature brach off of `main` called `feature-fonts`

```bash
# TODO: Create feature-fonts branch
```

- [ ] Update the head content of `index.html`

```html
    <head>
        <title>Homework 01</title>
        <link href="https://fonts.googleapis.com/css2?family=Comic
        +Neue:ital,wght@0,300;0,400;0,700;1,300;1,400;1,700&display=sw
        ap" rel="stylesheet">
        <link rel="stylesheet" href="style.css" />
    </head>
```

- [ ] Update your `style.css`

```css
html, body {
    font-family: 'Comic Neue', cursive;
}
```

- [ ] Stage your changes
- [ ] Commit your changes

```bash
# TODO: Stage and commit your changes
```

- [ ] Merge `feature-fonts` into `main`
- [ ] Merge `feature-bootstrap` into `main`
- [ ] Fix your merge conflicts

```bash
# TODO: Merge feature-fonts
# TODO: Merge feature-bootstrap
```

Merging two branches that modify the same file will cause a merge conflict. This is normal. Git needs help understanding how to reconcile two changes to the same piece of code.

- [ ] Create your merge commit (same command as a normal commit)

```bash
# TODO: Create merge commit
```

- [ ] Clean up the old branches

```bash
# TODO: Delete both feature branches
```

![Page after resolve](./assets/after-resolve-state.jpeg)

---

### Share your work

Time to share it with the world. You’ll need a Github account and an repository (on
Github).

- [ ] Push your `main` branch to the `origin` remote (Github)

```bash
# TODO: Push branch to github to sync your changes
```

## Using an AI assistant

`AGENTS.md` in this repository tells AI coding assistants how this course wants
them to help. Ask freely about commands, flags and syntax. For configuration,
tests and pipelines, the assistant asks you to make each decision and explain
it, because those decisions are what this course teaches. `AGENTS.md` is in
the open, so read it too.

AI code suggestions are switched off for this homework (`.vscode/settings.json`
and the Codespace's settings): Copilot's inline completions, its next-edit
suggestions, and agent mode. **Never turn them back on in this course**, in
this repository or any other. They fill in a configuration before you have
decided what it should be, and I may ask you to explain any choice in your
setup. Chat is on, and it follows `AGENTS.md`.
