
### [Download the Latest Version](http://file.mnbcentral.net/raf/Replace-a-Face.exe)
## Description
_Replace a Face_ is a utility that allows Mount&Blade:Warband players to manage their multiplayer profiles and more specifically the faces associated with these profiles. 

This tool works by opening profiles.dat and reading/writing information about the multiplayer profiles available. Right now, it only writes face keys, but in the future may use more of the info that can be read in from profiles.dat.

The source code in this tool is free to use by anyone as long as you link to this repository somewhere in your documentation. 

# Linux Use

1. Copy "$HOME/.mbwarband/profiles.dat" to "$HOME/.wine/drive_c/users/<username>/Application Data/Mount&Blade Warband/profiles.dat"
2. Run "wine ./Replace-a-Face.exe" and copy your code

## How to Use Basic Features
#### Backing Up Your Profiles:
1. Click File -> Backup Profiles -> Save
2. A copy of profiles.dat will be saved to the same location as the RaF executable

#### Reloading Backup Profiles:
1. Click File -> Backup Profiles -> Load
2. If a backup exists, it will be copied to the Warband AppData directory (the location used by the game and this utility)

#### Changing a Face Key:
1. Click on the face key you wish to change
2. Perform the necessary changes to the face key (paste, for example)
3. Click the _Save_ button next to the newly changed face key and the change will be written to the file

#### Create a new Favorite:
1. Click the _Favorite_ button in the same row as the face key you wish to favorite
2. In the new window, change the name or face key and then hit the save button 

#### Insert a Favorite:
1. Click the _Insert Fav_ button in the same row that you want to insert the face key
2. In the new window, select the favorite you want to insert, hit the _Insert_ button, and the face key will be replaced
3. To save the change, click the _Save_ button next to the newly inserted face code

#### Delete a Favorite:
1. Click File -> Manage Favorites
2. In the new window, select the favorite you wish to delete from the list
3. Click the _Delete_ button, and the favorite will be deleted

#### Modify a Favorite:
1. Click File -> Manage Favorites
2. In the new window, select the favorite you wish to modify from the list, and click the _Modify_ button
3. In the new window, change the name or face key, then click the _Save_ button, the change will be saved

> NOTE: By using this tool you understand that it has a chance to **corrupt** your profiles. Reverse engineering these files is not a perfect science and things can go wrong. I added the ability to backup profiles.dat for this very reason, and I suggest anyone using this tool to backup regularly. 


