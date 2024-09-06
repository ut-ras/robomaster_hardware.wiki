**Welcome to the UT RAS RoboMaster Hardware repository!**

## Getting Started
1) Download [KiCad 8.0](https://www.kicad.org/download/) and [Git](www.git-scm.com) If you have an older version of KiCad installed, please also install KiCad 8.0 so we can all access the same features.
2) Make an account on [Github](www.github.com) (it you don’t have one already)
3) Message Bri or Morris (cheebri or breezyjoe on discord) your Github username, and accept the invite.
4) Clone this repository in a folder of your choice by following these [directions.](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

## Working with KiCad
We know KiCad can be a bit of a pain at times, so we've made these [slides](https://docs.google.com/presentation/d/1-Ia8v5md-MzGnrWI_42ITpRAjh6hs1jIOr2Is40xTJk/edit?usp=sharing) to help you when you're stuck. If you need information on more advanced information, you can access the KiCad [Documentation](https://docs.kicad.org/) or [Forum](https://forum.kicad.info/).

**PLEASE USE A 50 MIL GRID WHEN WORKING ON THE PROJECTS**

## Git Help
Git is how our team is able to share projects on GitHub. A good Git cheat sheet can be found [here](https://education.github.com/git-cheat-sheet-education.pdf), but once we have broken into teams and gotten set up we will mainly be using the following commands:

git pull
-Updates your local directory with the most current files present in this repository.

git commit
-Selects files that you are going to push. *MUST* be done before pushing. Using -a tells Git you would like to commit your entire folder, and adding -m "[insert comment]" adds the description of your push. We ask that you label your pushes with a few words to describe your updates.

git push
-Sends a push request to the repository. Once approved, your files will now become the most recent version available on the repository.

## Our Projects
Our team is in charge of designing 2 PCBs (could increase depending on the needs of our new sentry robot!). They are detailed below:

1) **Chassis Board**:
   This board is used on all three robots. It is in charge of passing all necessary connections up through the slip ring, and passing power & CAN to all 
   devices on the chassis of the robot. It has two buck converters (5V & 3.3V) which allow us to get the different power levels we need for varying
   components.

2) **Turret Board**:
   This board is placed above the slip ring (in the turret) on the hero and standard robots (sentry is TBD!). It receives signals from the chassis board
   through the slip ring, and allows those signals to be passed to their necessary components, like the camera or flywheel motors.

Now, what is the slip ring?
The slip ring is how we are able to pass wires up through the spinning turret without them getting twisted around each other. The wires are held in place while a motor rotates around them, preventing our connections from getting ripped out every 5 seconds. Since the slip ring colors are essentially arbitrary, it is very important to keep a document on what each wire represents, which can be found [here.](https://docs.google.com/spreadsheets/d/1xGrWXVASBxTamVNZqNEPU-KvxcFRXomz0dA5LFt9Fwg/edit?usp=sharing)


