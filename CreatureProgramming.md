# How to program your creatures

# Introduction

As outlined in the [[Joining and Hello World|FirstSteps]] introduction, this game is client/server based. Players connect to the Server using [[a telnet client|GamePlaying]]. Once connected the player can join the game. Each player has his own [[Lua Environment|LuaEnvironment]]. The Program running in each players environment controls movement and action of the creatures.

 Documentation is not finished. Feel free to visit [[the channel #infon on irc.freenode.net|Contact]] if you need help ... or want to help writing more docs :-)

## Tutorial

- [[First Steps Introduction|FirstSteps]].
- [[More Simple Bot Programming Examples|SimpleBots]].
- [Introduction provided by nomeata (PDF)](http://www.joachim-breitner.de/soshgic/OCC-11.pdf).
- [A Talk by Kazamatzuri](http://infon.dividuum.de/d/woche-der-informatik.wue.pdf) (in german).
- [GPN 6 Talk by dividuum](http://infon.dividuum.de/d/gpn6/infon.html) (in german).

## Tools

- [[InfonDevel|InfonDevel]], a infon development GUI
- [[contributed pieces|UserTools]]

## Reference

- [The default Bot Code](https://github.com/dividuum/infon/blob/master/api/oo-default.lua).
- Connecting to the game to [[play it|GamePlaying]].
- Connecting to the game to [[watch it|GameWatching]].
- [Low Level API](CreatureLowLevelAPI) - The API the game provides you.
- [High Level API](CreatureHighLevelAPI) - A wrapper around the [Low Level API](CreatureLowLevelAPI) for easier use.
- Information on the [[3 different creature types|CreatureTypes]].
- Details on the [[Lua Environment|LuaEnvironment]] the game provides you.
