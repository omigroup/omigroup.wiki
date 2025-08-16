# editing functions

`for context, this is a comparison between RecRoom or Horizon Worlds and VRChat,`  
`even before RecRoom had its own Unity SDK.`

## 2 approaches to UGC creation

In many metaverse platforms,  
two approaches to content creation can be distinguished.  
Developers implement either:  
- an internal editor  

OR  
- a game engine SDK  
on which the metaverse platform is based.

## problems of the internal editor

<img width="640" alt="RecRoom редактор" src="https://github.com/user-attachments/assets/568c4c6c-b250-4e98-9b30-4fd250ed8c39" />

`RecRoom editor`

Developers create an internal editor under the pretext  
of minimizing the entry barrier for regular users to create content,  
providing very simple tools to use within the platform.  
This engages more users in learning and creating content,  
but *the overall quality of content remains low*  
due to the limitations of the platform’s primitive tools.

As a core group of creators emerges,  
who generate the most popular content,  
new demands arise for adding new features to the internal editor.  

This process continues until the editor’s functionality reaches  
the capabilities of modern editors  
(e.g., Blender or Unity).

Then developers face the question:  
why build their own Blender or Unity from scratch  
when they can allow using and importing content directly from them?

***

Another problem with internal editors  
is the need to create tutorials for these tools  
and distribute them among users.

Unfortunately, learning platform-specific tools  
is less beneficial for users,  
because, unlike Blender or Unity,  
these skills remain applicable only within the given platform.

## problems of game engine SDK  

The main problem is a significantly higher entry barrier,  
which can be compensated by:  
- `potentially` higher quality of created content;  
- the availability of many tutorials;  
- learning these skills is perceived more positively,  
as they can be applied in other activities in the future.

However, convenience and the number of required actions  
leave much to be desired.

<img width="400" alt="VRChat SDK" src="https://github.com/user-attachments/assets/0e608e7a-7b33-4953-9c8a-11feba015388" />

## integrating the game engine interface into the metaverse platform

A possible future solution could be  
integrating the game engine interface into the metaverse platform.

*example*  
While in a virtual world,  
we can turn on "edit mode".  
This allows opening the Unity interface `(e.g., hierarchy, inspector)`  
directly in the virtual world  
and editing the desired virtual object.

<img width="640" alt="Udonity" src="https://github.com/user-attachments/assets/db2840d4-f8a6-4d34-b338-73c275c8da2a" />

`Varneon Udonity`

https://github.com/Varneon/VUdon-Udonity

[godot XR editor.webm](https://github.com/user-attachments/assets/54f4168a-8ccf-4d64-b37d-cfc2c9327de1)

`godot XR editor`

`insert Resonite screenshot here`

## real-time collaborative editing in multiplayer

Unlike Unity, this process can happen  
in multiplayer, simultaneously with other users.  
Simultaneous editing significantly speeds up content creation  
and experience sharing in collaborative work.

## object uploading to the virtual world

This function should allow simply  
uploading any file to the virtual world  
and synchronizing it among users.

*example*  
In Resonite, I can take any file from my desktop,  
drag it into the Resonite window,  
and the file will appear in the virtual world as an object for all users.

*thoughts*  
Based on this, the "prop inventory" of virtual objects  
can be stored on the user’s PC or in cloud storage (e.g., Google Drive).

In the Metaverse, the inventory interface doesn’t necessarily  
have to be integrated into the client interface;  
it can be opened via an overlay showing a desktop folder  
or cloud storage with prop files.

## problem of private game engines

`the author is not an expert in game engines, so the following text may be incorrect`  
`requires consultation with a game engine specialist`  
Probably(?) implementing this interface integration is very complex  
and most likely requires direct modification of the game engine source code.

Metaverse platform developers don’t have such access to Unity or Unreal Engine,  
and the owners of these engines are unlikely to be interested.  
Thus, the path to implementing this feature in Unity or Unreal Engine  
remains closed or extremely difficult.

## key function of the Metaverse

If the Metaverse is implemented,  
this function is essential.  
If implementing it requires building a custom game engine from scratch,  
we face the problem described in *problems of the internal editor*.  
Such a metaverse platform is more likely to remain niche  
`Resonite currently faces these problems`

This means the function needs to be implemented  
on an open-source game engine  
with a very large user base.

***

*thoughts*  
Perhaps, based on this point,  
a future metaverse platform (or Metaverse)  
is a multiplayer game engine.

Such metaverse platforms could be a new iteration of game engine development,  
adding two fundamental new functions:  
- the ability to edit the game in real time;  
- the ability to edit the game in real-time multiplayer.