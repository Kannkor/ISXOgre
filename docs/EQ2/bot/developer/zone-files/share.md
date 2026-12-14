# Share your changes

<div class="ogre-beta" markdown>
**OgreBot is in beta testing.** Looking for OgreBot Classic? [Click here](../../../index.md).
</div>

Made a zone file or a fight file better? You can propose your change to the files that ship with Ogre, and it then
reaches everyone with a release. You need a GitHub account and a web browser. You do not need git.

**New to GitHub?** [Report a problem or send a fix, step by step](share-step-by-step.md) walks through it with pictures.

The shipped files are in a public repo: [Kannkor/ISXOgreEQ2-Content](https://github.com/Kannkor/ISXOgreEQ2-Content).
It holds the files under `Scripts\Ogre\EQ2\IC\default\` and `Scripts\Ogre\EQ2\Encounters\default\`, and it matches
the last Ogre release.

## How it works

1. **Get it working in the game first**, in your own folder: a fight file in `Scripts\OgreSave\EQ2\Encounters\custom\`
   (see [Run your own fight files](fight-files.md)), a zone file in `Scripts\OgreSave\EQ2\IC\custom\`. Check it with
   **Reload** and fix every problem ([Check your file](checking.md)).
2. **Propose it as a change to the shipped file.** Open that file in the repo, click the pencil (**Edit this file**),
   make your change, and click **Propose changes**. GitHub does the rest. If your custom fight file holds only the
   part you changed, put that part into the shipped file in its place.
3. **Say what was wrong, what you changed, and how you tested it:** how many kills, the zone's difficulty, and the
   group you ran it with. The form asks for each.

The repo's [CONTRIBUTING page](https://github.com/Kannkor/ISXOgreEQ2-Content/blob/main/CONTRIBUTING.md) walks through
each step.

## What happens next

- **The check runs** on the pull request: the file is valid JSON, fits the schema, and is in the right place. The
  first time you propose a change, it waits until someone on the Ogre team lets it run.
- **The Ogre team runs the game's own checks and reads it.** A comment on your pull request says what the change
  does and what the checks found. Your change is then taken in, sent back with questions, or turned down. It can be
  taken in with changes of our own.
- **It ships with the next Ogre release,** and reaches everyone then. Nothing is loaded into the game straight from
  GitHub.

## Good to know

- **One fight or one zone per change.** Two fixes are two changes.
- **Steps that run commands get extra reading.** A change that adds or changes a step that runs a command or a
  script, or a `LavishScript[...]` value, is flagged, and is taken in only after the Ogre team has read every line.
  If plain steps can do the job, use them.
- **Nothing personal in a file:** no character names, account names or paths from your PC.
- **Nobody is named or credited** for a change, in a file, a release note or this documentation. By proposing a
  change you agree that it may be changed and that it ships with Ogre.
- **A fight is broken and you have no fix?** [Open an issue](https://github.com/Kannkor/ISXOgreEQ2-Content/issues/new/choose)
  and say what goes wrong.
- **Trying someone else's proposed change** before it ships: copy the file into your own `custom` folder, never
  under `default`, and **read it first**, because a file can run commands on your characters.
