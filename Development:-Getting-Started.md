This page contains information on the programs and files that are needed to work on the project, split into separate categories based on what you're planning to do. Of course, make sure you're on the [Discord Server](https://discord.gg/bYnQegfmy5). The github can be found [here](https://github.com/Kuma-Boo/sonic-wildfire-remake).

Note: If you're already an experienced developer, you may be able to replace some of these programs with your own personal preferences, but these are the baseline programs that I currently use.

## Common Programs
Everybody working on the project is going to need these.
* [Github Desktop](https://desktop.github.com/)- You'll need this to send any changes to the project.
* [Godot](https://godotengine.org/) v4.2.1 Mono - MAKE SURE YOU'RE ON THE CORRECT VERSION!

## Programming
* [Visual Studio Code](https://code.visualstudio.com/) (VSC) - Make sure you change VSC's default dotnet server to "Omnisharp" so C# autocomplete works properly with Godot (a tutorial for how to do that can be found [here](https://www.reddit.com/r/godot/comments/15pxu06/for_anyone_missing_custom_signals_and_methods_in/)).

## 3D Models
* [Blender](https://www.blender.org/) v3.3.5 - MAKE SURE YOU'RE ON THE CORRECT VERSION!

## Asset Ripping
* [Dolphin](https://dolphin-emu.org/) - You'll need this to extract the original ROM files.
* [Original Game's ISO](https://project-reignition.gitbook.io/wiki/asset-guidelines/source-files#where-can-i-find-the-original-games-rom) - Region doesn't matter.
* [SEGA NN Tools](https://github.com/Argx2121/Sega_NN_tools/releases/tag/0.7.5) v0.7.5 - Used to import the original game's models into Blender. MAKE SURE YOU'RE ON THE CORRECT VERSION!


## How to Clone the Github Project
Before you can make any contributions, you'll first need to set up a local copy of the GitHub project.
1. Make sure you've downloaded the [project prerequisites](https://project-reignition.gitbook.io/wiki/contributing/getting-started/programs-and-files#common-programs).
1. Open GitHub Desktop and sign in with your GitHub account.
1. Select "File -> Clone Repository -> URL."
1. Enter Kuma-Boo/project-reignition and save the repository in a sensible location.
1. Select Clone and wait for the process to complete.
1. Open Godot and import.
1. After importing the project in Godot, wait for it to finish the process. You may need to unfocus and refocus the Godot window to complete the importing process.
1. In Godot's file browser, search for .gltf, select everything, [Right Click] and select "Reimport." ![](https://project-reignition.gitbook.io/~gitbook/image?url=https%3A%2F%2F1117532083-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F2lYIXc1xXqudKFx0T4dj%252Fuploads%252F1LDKX6NhDYzCWLQxP9QB%252Fimage.png%3Falt%3Dmedia%26token%3Dfab20dbe-d447-4787-9d16-716d592c8647&width=300&dpr=2&quality=100&sign=887311ba&sv=2)
1. In Github Desktop, select all the changed files with [Ctrl + A], [Right Click] and select "Discard All Changes."
1. Build the project, then enable all the plugins in Project Settings -> Plugins if they are not already enabled.

## Cloning/Godot Troubleshooting
> _Github gets stuck/fails when cloning the project!_
* Retry cloning at a later time.
> _When I open the project in Godot, I get a bunch of errors!_
* This is normal and will fix itself once you build the project. Simply close out any errors that appear and continue following the steps listed above.
> _I don't see the reimport option when selecting the .gltf files._
* Click the square icon in the upper right corner of file system so it excludes folders, then try again.
> _Videos are missing!_
* This is normal. Due to their size, video files are a separate optional download. If you want to fix this, download this file and extract it into the project. The "stream" folder should be in the project's existing "video" folder. Cutscenes are being reworked into the mp4 format for more quality and downloads for it are unavailable at the moment.
> _All/Some of my level textures are missing!_
* You may need to repeat step 8.
> _Sonic isn't animating properly and is stuck in a T-Pose!_
* You may need to repeat step 9.

## Submitting Changes
Changes are made through **Branches** and **Pull Requests** (PRs).
1. Make sure you have all the necessary programs listed above.
1. Create a branch in GitHub Desktop by selecting "Current Branch -> New Branch." Try to keep your branch names short and descriptive.
1. Make your changes (or bring all your changes from the previous branch if prompted).
1. Commit your changes.
1. Push your commits to your branch.
1. Create a [Pull Request (PR)](https://github.com/Kuma-Boo/sonic-wildfire-remake/pulls) in GitHub.
1. Wait for someone to review it (You can always send a message on Discord if nobody seems to get around to it).