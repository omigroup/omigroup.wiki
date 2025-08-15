## multiplayer  

Multiplayer is the interaction of multiple users with each other,  
who directly affect each other and the virtual world.  

- users can affect each other's avatars and the virtual world  
- all interactions are synchronized between the server and user computers  
`if necessary`  

*note*  
- transmission of user avatar movements  
`data from body trackers (headset, controllers, etc.) is sent to other users`  

- synchronization of interaction with virtual objects  
`user moved a virtual object, data about this was transmitted to others`  

Synchronization of virtual objects between users  
depends on the virtual world developer  
and may not be mandatory from the perspective of  
optimization, gameplay, convenience, etc.  

*note*  
- movement and interaction with dynamic bones `Physbones in VRChat`  
are calculated locally on the user's computer  
`i.e., bone positions are not synchronized and may look different for each user`  

- synchronization of virtual object positions can be disabled  

## types of network connections
- P2P  
- client-server  
- server  

Keep in mind that in pure form  
these connection types are not used.  
Hybrid connection methods are always used:  

- separate server services are created  
`account storage, worlds/avatars, social network functions, etc.`  

- a specific combination of connections is used  
to distribute load between users  
calculated according to certain formulas  
depending on each user's PC and internet connection quality.  

## P2P

<img width="300" height="300" alt="p2p" src="https://github.com/user-attachments/assets/07fed77f-aa80-4dad-9fc8-99c9aa59e811" />

P2P (peer-to-peer) - each user connects to other users.  
In this case, there is no central server.  
Suitable for supporting a small number of users.  

Each user must receive data from all others,  
the more users there are, the higher the load on each user,  
until one of them (the weakest) "drops out" due to slow internet or weak PC.  

For an open Metaverse, this connection method is relevant  
for small gatherings of friends for communication  
without the need for:  
- very active interaction with the virtual world  
`when a large number of changes are made to the virtual world - e.g., editing`  
- multiplayer games requiring minimal latency  
` PVP shooters`  

*note*  
all typical VRChat activities in instances with few users  
`Kotrik said to study "Photon Master Server" to understand how VRChat works`  

## client-server

<img width="300" height="300" alt="client server" src="https://github.com/user-attachments/assets/7c7780b8-8192-417d-9edc-c7d8d9d2068f" />

Client-server - a server running on one user's device,  
acting as both client and server.  
Other users connect to it.  

In this case, the server user bears a higher load on their PC,  
`so users will most likely agree in advance`  
`who will become the client-server based on PC power and internet speed`  

If the client-server disconnects,  
all other users lose connection,  
`unless there is a "host transfer" feature`  

For the Metaverse, this connection method may be the most common,  
allowing support for more users and interactions with the virtual world  
`but it will place higher hardware demands on the server holder`  

*note*  
joint editing of virtual objects belonging to the client-server user.  

*note*  
All typical Resonite activities,  
during multiplayer virtual world editing.  

## server

<img width="300" height="300" alt="server" src="https://github.com/user-attachments/assets/d42e7977-53fd-49bf-8d39-a957ed322149" />

Server - a single server hosts the virtual world,  
other users connect to it.  
This type of server requires investment from users, i.e.:  
- payment for server rental  
OR  
- using a separate computer of one user,  
constantly running and requiring maintenance  
in case of technical issues.  

For the Metaverse, this connection method is relevant for:  
- persistent virtual worlds running 24/7  
- multiplayer games requiring minimal user latency  
- virtual events requiring a large number of simultaneously connected users  

*note*  
*persistent virtual worlds running 24/7:*  

- *Resonite servers*  
which can host private groups of users,  
maintaining their own virtual world  

- *Minecraft servers*  
e.g., persistent sandbox games with large world scale  

- *Garry's Mod servers*  
e.g., roleplay servers  

***

*multiplayer games with minimal latency:*  

- *PVP shooters*  
Counter-Strike, etc.  

- *games with simulated game physics*  
requiring synchronization and calculation of many virtual objects  
`Garry's Mod, Bonelab Fusion`  

- *virtual events*  
massive VRChat events with up to 80 users per virtual world instance  

## multiplayer limitations  

Even with a separate powerful server,  
the number of users in a virtual world is limited  
`usually until being in the virtual world becomes somewhat uncomfortable`  

This problem can be solved in various ways, for example:  
- broadcasting to parallel instances  
- limiting user visibility range  

***

### broadcasting to parallel instances  
when a certain number of users is reached,  
a parallel instance is created,  
to which the remaining users are transferred.  

Users who are event organizers and performers,  
remaining in one instance, are broadcast to all parallel ones  
`this system was implemented in AltSpace`  

In this case, the event creators' task is:  
- create multiple servers with part of the synchronized content  
`i.e., avatars of certain users, world animations, etc.`  

***

### limiting user visibility range 
each user can limit the distance and number of visible users.  

All users and virtual events  
outside the visibility radius will not:  
- send data to the user's computer  
- load PC resources  

*note*  
I saw a private case of this in VRChat  
(visibility radius limit),  
mostly used for optimization.  

But to have an unlimited number of users in a single virtual world,  
while each user sees only a certain radius,  
this does not exist yet or I have not seen it.  

This implementation still depends  
on computational power and *server tick rate*.  
`Kotrik said to study tick rate`  
`entire slide requires further discussion and consultations`  

***

Next will be the description of metaverse platform features  
that multiplayer should support.  