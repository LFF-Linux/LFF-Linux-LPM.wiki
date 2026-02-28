## Thank you for wanting to make a package for LFF Linux!
This is how to make one!
1. Go into your packages top directory
2. Create an apt.txt containing any apt dependencies your program needs (Don't make this file if you don't have any)
3. Create an requirements.txt containing any pip dependencies your program needs (Again, don't make this file if you don't have any)
4. Create a config.txt file

## Creating the config.txt file
Your config.txt file has to contain: 
* A installer= flag with a valid python script in the same directory as your config.txt (No paths!)

AND/OR:

* A installerdeb= flag with any valid .deb files you want to install, separated by commas (with or without spaces)

**Optional**:

* installedfilepath= flag with the file path(s) of any file(s) that are not in the package's install directory (/home/user/.config/lff-linux/packages). The(se) file(s) will be deleted on uninstallation of the program. Please include the absolute path(s) of the file(s), separated by commas with or without spaces, replacing the username with {username}

* installeddirpath= flag with the directory path(s) of any director(ies) that are not in the package's install directory (/home/user/.config/lff-linux/packages). The(se) director(ies) will be deleted on uninstallation of the program. Please include the absolute path(s) of the director(ies), separated by commas with or without spaces, replacing the username with {username}

And you're done! Just with the config though. If you don't have an installer file, then you are actually done and you can go to the final steps. If you do want to have an installer, here is the basics of making one.

## Creating an install file
The install file is a python file with any name. If specified in the config (see above) it will be ran after dependencies are installed. This install file could do anything, this isn't a python tutorial, but it usually does one of these things, if not a combination of them:

* Creates a .desktop file for the program letting it be ran by the GUI
* Building/installing the program
* Extracting files to directories
* Making/Placing a file into a PATH directory to be ran by command line

After you make it, place it in the root of your software, and put it's name in the config.

## Final steps
1. Post it on GitHub in a public repository
2. Put it on [r/LFF_Linux](https://www.reddit.com/r/LFF_Linux/) so I can see and review it
3. Hope it gets published! (very likely)

And this time, you are actually done! If everything went well, you just got your software onto LPM, letting the entirety of Debian/Debian-based install it with LPM! Thank you for contributing!