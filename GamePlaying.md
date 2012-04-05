# Playing a game

Use any telnet client to connect to a running server. See [[FirstSteps]] for an Introduction.

### Any Unix Telnet

most likely works. Just connect. If you use netcat, have a look at [rlwrap](http://freshmeat.net/projects/rlwrap/).

### Windows Telnet

works since Revision 69.

### Putty

works

# Telnet Commands

Once connected, you can use these commands

<table>
  <tr><td>?</td><td>Displays help</td></tr>
  <tr><td>j</td><td>Joins the game. Your can create a new player or join an existing player.</td></tr>
  <tr><td>p</td><td>Leaves a player. The Player is still in the game and can be rejoined.</td></tr>
  <tr><td>l</td><td>Enters the Lua prompt. Each line entered is executed in the players Lua environment. An empty line exists the Lua prompt.</td></tr>
  <tr><td>b</td><td>Enters Lua ''Batch Mode''. Multiple lines of Lua code can be entered. A single dot ends ''Batch Mode'' and executes the entered code .</td></tr>
  <tr><td>n</td><td>Sets the players name.</td></tr>
  <tr><td>r</td><td>Calls the function ''restart'' within the player Lua environment.</td></tr>
  <tr><td>i</td><td>Calls the function ''info'' within the player Lua environment.</td></tr>
  <tr><td>q</td><td>Terminates the connection. The player stays in the game for 2 more minutes and can be rejoined.</td></tr>
  <tr><td>k</td><td>Kills the player.</td></tr>
  <tr><td>prompt</td><td>Allows changing the prompt '> '</td></tr>
</table>
