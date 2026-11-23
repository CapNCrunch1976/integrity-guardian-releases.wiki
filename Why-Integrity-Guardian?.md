# Why I Built Integrity Guardian

I used to move files between my work PC and my home PC so I could pick up where I left off. One day I copied my files before leaving the office, and when I tried to recover them at home, I found that the copies were corrupted.

After that, I wanted a way to check that a copy matched the original while I still had access to both. My first attempt was a pair of PowerShell 7 scripts on my desktop. I used Robocopy to copy the files and SHA-256 checksums to check them. I had one `.ps1` script for backup and another for recovery. The drive paths were different on my home and office PCs, so I had to adjust the scripts for each computer and keep track of which one to run.

The scripts showed me what I wanted from an app. I wanted to choose the folders and backup location on either PC, keep a protected copy, and have the app verify the files as part of making the backup. When I needed the files again, I wanted to open the same app and recover them without editing another script. That’s how Integrity Guardian started.

If you’ve ever taken files home to finish something and found out only when you sat down that the copy was unusable, you know why I built it. I wanted to find out whether I had a good backup before I walked out the door.
