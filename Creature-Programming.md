# How to program your creatures

# Introduction

As outlined in the [[First Steps|Joining and Hello World]] introduction, this game is client/server based. Players connect to the Server using [[Game Playing|a telnet client]]. Once connected the player can join the game. Each player has his own Lua Environment. The Program running in each players environment controls movement and action of the creatures.

 Documentation is not finished. Feel free to visit [[Contact|the channel #infon on irc.freenode.net]] if you need help ... or want to help writing more docs :-)

## Tutorial

- [[First Steps|First Steps Introduction]].
- [[Simple Bots|More Simple Bot Programming Examples]].
- [Introduction provided by nomeata (PDF)](http://www.joachim-breitner.de/soshgic/OCC-11.pdf).
- [A Talk by Kazamatzuri](http://infon.dividuum.de/d/woche-der-informatik.wue.pdf) (in german).
- [GPN 6 Talk by dividuum](http://infon.dividuum.de/d/gpn6/infon.html) (in german).

## Tools

- InfonDevel, a infon development GUI
- [[User Tools|contributed pieces]]

## Reference

- [The default Bot Code](http://code.google.com/p/infon/source/browse/trunk/api/oo-default.lua).
- Connecting to the game to [[Game Playing|play it]].
- Connecting to the game to [[Game Watching|watch it]].
- [Low Level API](CreatureLowLevelAPI) - The API the game provides you.
- [High Level API](CreatureHighLevelAPI) - A wrapper around the [Low Level API](CreatureLowLevelAPI) for easier use.
- Information on the [[Creature Types|3 different creature types]].
- Details on the [[Lua Environment|Lua Environment]] the game provides you.