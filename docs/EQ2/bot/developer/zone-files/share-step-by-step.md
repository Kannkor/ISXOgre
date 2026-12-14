# Report a problem or send a fix, step by step

<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../../index.md).
</div>

This page is for anyone, coder or not. It shows two things you can do on GitHub:

- **Report a problem** with a fight or a zone. You do not need a fix. This is the easy one.
- **Send a fix** for a shipped fight file or zone file, after you have made it work in the game.

Either way, the Ogre team reads it. Nobody is named or credited for a report or a fix.

## Before you start: a GitHub account

GitHub is free. Open the repo, [Kannkor/ISXOgreEQ2-Content](https://github.com/Kannkor/ISXOgreEQ2-Content), and
click **Sign up** (1) at the top right. Follow GitHub's steps, then come back to the same page signed in.

![The repo's front page: 1 Sign up, 2 the Issues tab, 3 the fight files folder, 4 the zone files folder](../../assets/share/repo.png)

The repo holds the same files that are in your `Scripts\Ogre\EQ2\` folder:

- **Encounters** (3): fight files, one per named.
- **IC** (4): zone files, one per zone.

## Report a problem

1. On the repo's page, click **Issues** (2).
2. Click the green **New issue** button.
3. Pick **A fight or zone is broken**.
4. Fill in the form:
    - **Zone and named:** the zone as the game shows it, difficulty included, and the named's name. For example:
      `Khor Boldir: The Brellspring [Heroic I] - Rifki the Rotscaled`. For a whole zone, the zone only.
    - **What goes wrong:** what the group did, and what you expected instead.
    - **Your group:** the classes you ran it with, and how many times you tried.
    - **What the console said** (optional): any lines the bot printed when it went wrong. Take out character and
      account names first.
5. Click the green button at the bottom to create it.

That's all. GitHub emails you when someone on the team answers.

## Send a fix

### First, make it work in the game

Never edit the shipped file in `Scripts\Ogre\EQ2\`: an update replaces it. Copy it into your own `custom` folder,
change it there, and test it with your group. See [Run your own fight files](fight-files.md) and
[Check your file](checking.md). Write down how many kills you did, the difficulty, and your group's classes: you
will be asked.

### Then find the same file on GitHub

The folders on GitHub match the ones on your PC. For a fight file, click **Encounters** (3), then **default**, then
the expansion, then the zone (5), then the named's file.

![Inside an expansion's folder: 5 a zone's folder](../../assets/share/folder.png)

### Edit it

1. On the file's page, click the **pencil** (6), at the top right of the file.

    ![A fight file's page: 6 the pencil](../../assets/share/file.png)

2. GitHub says you need your own copy of the repo to propose a change. Click **Fork this repository**. You only
   do this once; GitHub makes the copy for you.
3. The file opens in an editor. Make your change:
    - **Your custom file is a whole copy of the shipped one:** open it in Notepad, press **Ctrl+A** then **Ctrl+C**
      to copy it all. Click in GitHub's editor, press **Ctrl+A** then **Ctrl+V** to replace everything.
    - **Your custom file holds only the part you changed:** find that part in GitHub's editor and change it there,
      the same way you did in your file.

    Change only what you mean to change.
4. Click the green **Commit changes...** button at the top right.
5. A box opens. In **Commit message**, write one short line, like `Fix the tank spot for The Exhumed Executioner`.
   Click **Propose changes**.
6. The next page shows your change in red (removed) and green (added). Click **Create pull request**.
7. A form opens. Answer each part of it:
    - **What was wrong:** what the group did, and what happened.
    - **What you changed:** in plain words.
    - **How you tested it:** how many kills, the difficulty, and your group's classes.
8. Click **Create pull request** again. You are done.

### What happens next

- **A check runs** on your change. The first time you send a fix, it waits until someone on the team lets it run.
  That is normal.
- **The team runs the game's own checks and reads it.** A comment on your pull request says what the checks found.
  You may get questions there. GitHub emails you, and you answer on the same page.
- **Your fix is taken in, sent back with questions, or turned down.** It can be taken in with changes of the team's
  own.
- **It reaches everyone with the next Ogre release.**

## Good to know

- **One fight or one zone per fix.** Two fixes are two pull requests.
- **Nothing personal in a file:** no character names, account names, or paths from your PC.
- **Steps that run commands get extra reading** (`raw`, `gameCommand`, `runscript`, `script`, `method`, or a
  `LavishScript[...]` value). Use plain steps when they can do the job.
- **By sending a fix you agree** that it may be changed and that it ships with Ogre.
- **More detail:** [Share your changes](share.md), and the repo's own
  [CONTRIBUTING page](https://github.com/Kannkor/ISXOgreEQ2-Content/blob/main/CONTRIBUTING.md).
