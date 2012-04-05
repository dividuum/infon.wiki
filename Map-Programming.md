# How to program your own map

# Introduction

A map is a [Lua](http://www.lua.org/) program file in the source directory [level](http://code.google.com/p/infon/source/browse/trunk/level). The map informs the server about the layout of the world. It instructs the server where and when food will appear.

A map MUST implement a set of functions: level_size, level_koth_pos, level_init, level_tick, level_spawn_point.

A map can use [a Low Level API](MapLowLevelAPI) similar to the [Creature Low Level API](CreatureLowLevelAPI).