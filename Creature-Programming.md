# How to program your creatures

# Introduction

As outlined in the [[Joining and Hello World|First Steps]] introduction, this game is client/server based. Players connect to the Server using [[a telnet client|Game Playing]]. Once connected the player can join the game. Each player has his own Lua Environment. The Program running in each players environment controls movement and action of the creatures.

 Documentation is not finished. Feel free to visit [[the channel #infon on irc.freenode.net|Contact]] if you need help ... or want to help writing more docs :-)

## Tutorial

- [[First Steps Introduction|First Steps]].
- [[More Simple Bot Programming Examples|Simple Bots]].
- [Introduction provided by nomeata (PDF)](http://www.joachim-breitner.de/soshgic/OCC-11.pdf).
- [A Talk by Kazamatzuri](http://infon.dividuum.de/d/woche-der-informatik.wue.pdf) (in german).
- [GPN 6 Talk by dividuum](http://infon.dividuum.de/d/gpn6/infon.html) (in german).

## Tools

- InfonDevel, a infon development GUI
- [[contributed pieces|User Tools]]

## Reference

- [The default Bot Code](https://github.com/dividuum/infon/blob/master/api/oo-default.lua).
- Connecting to the game to [[play it|Game Playing]].
- Connecting to the game to [[watch it|Game Watching]].
- [Low Level API](CreatureLowLevelAPI) - The API the game provides you.
- [High Level API](CreatureHighLevelAPI) - A wrapper around the [Low Level API](CreatureLowLevelAPI) for easier use.
- Information on the [[3 different creature types|Creature Types]].
- Details on the [[Lua Environment|Lua Environment]] the game provides you.