## About the emacs-traditional package

The `emacs-traditional` is built with `emacs`' traditional flavor. i.e., the original X11-Motif look and feel, with no bell and whistles entangled.

- Do you frown upon the 800+ Megs of disk space the installed Emacs takes?
- Do you know that with the gigantic list of libraries that Emacs depends on, your Emacs is capable to be used as a picture-viewer, and music-player?
- Do you hate the Windows-like GTK-scrollbar and wish to use back the precise-locating xterm's one?

Check out more on [what emacs-traditional can offer](https://sfxpt.wordpress.com/2014/12/13/bring-back-the-traditional-emacs/).

This recipe will build emacs from its latest stable version, currently 27.2. It is adapted from the Official Ubuntu Emacs Daily Snapshot Recipe at
https://code.launchpad.net/~ubuntu-elisp/+recipe/emacs-daily

## The trim-down impact

If you have looked at the build dependencies that I removed from build rule, it doesn't seems to be much has been removed. However, look at the real impact. 

Here is from the [build log of emacs-daily](https://launchpadlibrarian.net/542574455/buildlog_ubuntu-focal-amd64.emacs-snapshot_0-20210606~ubuntu20.04.1_BUILDING.txt.gz):

```
Install emacs-snapshot build dependencies (apt-based resolver)
--------------------------------------------------------------

0 upgraded, 429 newly installed, 0 to remove and 0 not upgraded.
Need to get 153 MB of archives.
After this operation, 941 MB of additional disk space will be used.
```

Here is from the [build log of emacs-traditional](https://launchpadlibrarian.net/542683400/buildlog_ubuntu-bionic-amd64.emacs-traditional_0~202106071316~ubuntu18.04.1_BUILDING.txt.gz):

```
Install emacs-traditional build dependencies (apt-based resolver)
-----------------------------------------------------------------

0 upgraded, 220 newly installed, 0 to remove and 0 not upgraded.
Need to get 60.7 MB of archives.
After this operation, 265 MB of additional disk space will be used.
```

**429** packages in **941** MB, vs, **220** packages in **265** MB, that's

- nearly half of packages that the build depends on, and
- less than 1/3 of disk space it requires.

I love my emacs-traditional, 😀  
It is available at [my PPA, The Cave of Monte Cristo](https://code.launchpad.net/~suntong001/+archive/ubuntu/ppa)
