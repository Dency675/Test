# Week 1 

## What I tried
- Prepared the SD card with Raspberry Pi Imager on my PC.
- Assembled the Raspberry Pi 4B and Sense HAT, then connected the monitor, keyboard and mouse.
- Powered on, finished the first-boot screens and reached the desktop.
- Connected the Pi to eduroam and checked a web page opened.
- Updated the software and cleaned up unused packages.
- Made project folders and created a Python virtual environment.
- Wrote and ran `hello_pi.py`, which asks for a station name and prints a greeting.

## What I learned
- Always disconnect power before fitting or adjusting the Sense HAT. Switching off the monitor does not cut power to the Pi.
- A quiet terminal does not mean it is safe to remove the SD card. Only a completed shutdown does.
- Verifying the image only checks it was written correctly. A backup is a separate copy of my work.
- A second copy on the same SD card is not a real backup, because both are lost if the card fails.
- Refreshing the package list does not install updates. That is a separate step.
- `input()` has to come before the greeting, because the program needs the name first.
- Loading a web page proves the Pi has internet. It does not prove my PC can reach the Pi.

## Problem I investigated
I removed a closing quote on purpose. Python showed a syntax error with the file and line number. I fixed the quote and it ran again.

