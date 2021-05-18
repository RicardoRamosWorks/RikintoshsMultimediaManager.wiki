- It should be light, and run on a Pentium 100 with 8MB of memory, 1MB of video. Initially it will be a game manager for ms-dos games.

- You need to know how to read the game savegames, your memory card will be the floppy.

- Games that are not in your folders will be read by the cdrom drive. Questions: How to force it to run WITHOUT the need for cdrom? How to detect the name of the game that is on the cdrom drive? It needs to detect the game on the cdrom in the same way as the xbox 360. Should I offer game crack in a database?

- I need to invent a way to "portify" the games on that platform. A kind of zip. To facilitate the sharing of these on the internet, and make them compatible only with the manager.

- Gamepoint system? Achievements? Does Retroarchivements support DOS and Windows games?

- Profile system (player profile, with separate saved games) would be cool

- It is necessary to have a file system that can separate the savegames from several players, but the saves only work if they are inside the same folder. How do I put the player's saves back in the game folder? Maybe using a bat that copies from his profile folder, to the game folder, and when he quits the game, he copies it back to his folder and deletes it from the main directory.

- The engine must run under win32 to access windows memory (not dos)

- The software will read a particular folder in search of .exe and .com, make a list with their name and CRC32. Then compare the name and CRC32 with a database (here called DATABASE) with information about all games.

The operating system will be Win95 or 98, here we will call Mindows (mini windows), the system can have any name. The installation folder should be C: \ our program name \ SYS (instead of c: \ windows). It should contain drivers for:

Sound Blaster
Trident
ATI
Nvidia
Realtek
ESS Solo
Roland
Intel
AMD K6 +
C-Media?


And it should be excluded:
- Printers
- Obsolete control panels
- Word, paint, windows media player and other windows accessories

- 99% of internet support (since no internet explorer works on win9x anymore). Maybe some support for accessing a server to download game images and the name database

All texts must be strings for a txt

PROBLEMAS A SEREM RESOLVIDOS:

- Como detectar e instalar drivers (automaticamente)? Tem que ser de forma silenciosa, numa tela de loading, mas nada de windows.

- Como instalar drivers manualmente? (um zip com os drivers seria util, mas como falar para o sistema a forma de instala-los)
