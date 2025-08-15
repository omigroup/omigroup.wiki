<img width="720" height="405" alt="Ready Player One film" src="https://github.com/user-attachments/assets/da888a56-d0ef-4edf-9d36-68cece5e9f79" />

`The final battle in Ready Player One`

## Description of the ideal state
The Metaverse should support an unlimited number of users,  
experiencing the same event, at the same time, in the same world,  
without significant compromises in user functionality,  
world interactivity, persistence, rendering quality, etc.  

`next is a brief synopsis from M. Ball's book.`

### The Metaverse from the book Snow Crash
<img width="200" height="300" alt="Snow Crash book" src="https://github.com/user-attachments/assets/f20169bf-1eed-4481-b38d-7ba2d26e2bf9" />

The Metaverse is a single virtual world,  
with a planet sphere 2.5 times the size of Earth.  
Simultaneous online users: 120 million.  
Worldwide, only 120 million out of 8 billion people  
had access to computers powerful enough  
to handle the Metaverse protocol  
and could connect at any time.  

### Capabilities of modern online virtual worlds
Existing small virtual worlds (less than 10 sq km),  
with highly limited functionalities,  
struggle to support 50–150 users  
in a single virtual world.  

150 concurrent users is a significant achievement.  
This is possible due to how specific multiplayer games are designed.  

### Example: Fortnite

<img width="720" height="405" alt="Fortnite world" src="https://github.com/user-attachments/assets/18249034-a3c3-49b3-9744-76b274ba17e3" />

Up to 100 players can participate in one game session,  
but a world size of 5 km² means  
only 10-20 players will encounter each other simultaneously.  
Based on gameplay specifics,  
it is unlikely that all 100 players  
will be in direct line of sight of each other.  

### Example: Travis Scott concert implementation

<img width="720" height="405" alt="Fortnite Travis Scott concert" src="https://github.com/user-attachments/assets/c32b88f2-7050-4257-a8fb-203a91b9d22e" />

The same technical limitations shape Fortnite’s social experience.  
At the Travis Scott concert, players were located in a much smaller part of the map,  
meaning each device had to render and calculate much less information.  
The standard 100-player instance limit was halved,  
many objects and actions (e.g., building) were disabled,  
further reducing load.  

Epic Games can rightly claim that 12.5 million people attended the concert,  
but participants were split across 250,000 separate instances.  

### Example: World of Warcraft

<img width="720" height="405" alt="World of Warcraft gameplay" src="https://github.com/user-attachments/assets/bd6b3176-50e5-4358-85b9-dfcf23d0584b" />

To play, users must choose a realm — a separate server  
that manages a full copy of the virtual world covering 1500 km²,  
from which they cannot see or interact with other servers.  
Users can switch between servers,  
but each zone is limited to several hundred participants.  
If a zone has too many users,  
the game creates multiple separate temporary instances of that zone,  
dividing user groups among them.

### From personal experience
`General consultation with multiplayer game developers is needed here`

In the case of metaverse platforms, I don’t think the limit  
of ~150 users in direct line of sight can be overcome.  

The user count limitation  
boils down to 2 fundamental parameters:  
-total computational power of the device;  
-internet connection speed;  
`I need to learn what a tickrate is.`

***

`Using user avatars as an example`

### Memory volume
`amateur reasoning`  
Computational limits are constrained  
by video and RAM capacity.  
Each user avatar occupies a certain amount of memory.  

*Possible solution to the problem*  
visibility radius limitation,  
where a user can only see others within a certain radius  
and/or  
a limited number of avatars depending on distance.  
+other optimization methods used in games.  
`there should be fast loading and unloading of 3D models from fast memory to SSD`  

***

<img width="720" height="405" alt="PhysBones VRChat" src="https://github.com/user-attachments/assets/4d13bc20-9127-4f67-97ae-913b3cea440f" />

### CPU power
`(e.g., VRChat)` each avatar has "physical bones",  
whose movement physics are processed on the user’s computer.

**Possible solution to the problem**  
For maximum optimization, all physical bone calculations can be disabled,  
making the avatar’s physical bones static objects.

```
Leviant: the biggest performance hit comes from the "animator" —  
scripts on the avatar (which run on a single CPU core)
```

***

### Internet connection speed
Each user (at minimum) sends data:  
-6DOF coordinates of 3 or more devices `(i.e., VR headset and controllers)`  
-voice communication  
`(+ other data)`
...
`I need to learn what a tickrate is`

***

### The simplest multiplayer task
*Problem statement:*  
An empty virtual world where  
each user’s avatar is represented as a "point"  
transmitting 3DOF movement data and voice communication.  

*Question:*  
How many users can fit into one virtual world,  
given the parameters of each user’s PC  
and internet connection in an ideal case?  

I hope this task will provide a fundamental "understanding" of multiplayer:  
-an "understanding" of how multiplayer depends on PC and internet parameters   
-will provide a rough formula to estimate multiplayer capacity in a basic form  
`(although it may have nothing to do with reality)`  

***

### Example from when I attended the SHELTER rave

<img width="720" height="405" alt="SHELTER photo" src="https://github.com/user-attachments/assets/42464267-e31c-45eb-896e-3c778d4c8b1b" />

`VRChat rave`

The virtual rave instance always fills up to 120 users.  
It’s clear that my total video RAM and system RAM weren’t enough  
to load all user avatars simultaneously,  
so the following solution was devised:  

1. Enter an empty world and use fpsVR to estimate  
how much video memory the virtual world occupies,  
and how much memory remains free.  

2. Knowing the total number of users and the remaining memory,  
we can divide the "total memory" by the "number of users"  
`(I got about ~30 MB per user)`  

3. In VRChat settings, set the parameter  
"do not load avatars larger than" (30 MB)  

After this, I was able to join the virtual event with relatively tolerable fps  
`(around 20 fps)`,  
unlike the previous situation where  
memory was fully used,  
which caused severe stutters  
and required force-quitting the application  
via task manager or Alt+F4.  

***

### Example of parallel instances

<img width="720" height="405" alt="AltSpace event" src="https://github.com/user-attachments/assets/b21a9a91-c421-4dd3-8af4-c6c41eb28193" />

`This feature was previously implemented in AltSpaceVR`  
`Unfortunately, support for this metaverse platform has been discontinued`  

For certain types of events  
`(e.g., performances by artists and organizers)`  
it is possible to create multiple parallel instances,  
into which the avatars of performers and organizers are "streamed" from the main instance.  

Each instance is limited by user capacity,  
and when the limit is reached, a new instance is automatically (or preemptively) created,  
into which all new participants enter.  

Avatars of performers from the original world are streamed into parallel instances,  
while only users from the original first instance can interact with them.  

**Additionally**  
To enable communication with users from other instances,  
each instance must have a "moderator,"  
who streams the ongoing events in the instance  
to a shared voice channel "control booth"  
`(e.g., Discord)`  
and, using an overlay, organizers and performers can interact with them  
via streaming `(video call)` with minimal delay.  