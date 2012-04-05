# The environment the game provides you

# The Lua Environment

Each player has his own Lua environment. Upon joining, the file [api/oo.lua](http://code.google.com/p/infon/source/browse/trunk/api/oo.lua) (the [Object orientated Highlevel API](CreatureHighLevelAPI)) is loaded. Afterwards [api/oo-default.lua](http://infon.googlecode.com/svn/trunk/api/oo-default.lua) is loaded.
 Your own !BotCode should be based on [api/oo-default.lua](http://code.google.com/p/infon/source/browse/trunk/api/oo-default.lua).

The server executes each players code 10 times per second by calling the ''player_think'' function defined in [api/oo.lua](http://code.google.com/p/infon/source/browse/trunk/api/oo.lua). This updates a global table called ''creatures'' using tables set by the server and finally executes each creatures ''main'' function within its own lua coroutine. It can be supended using ''wait_for_next_found'' which internally
yields and suspends executing. Execution is then resumed in the next round. See this graph:

http://infon.dividuum.de/d/infon-calls-scaled.png

 1. The infond server calls the function ''player_think'' defined within your VM. ''player_think'' does some management work and finally...
 2. ... calls the main function for each of your creatures. This runs your BotCode.
 3. Your ''main'' function can return in 3 different ways:
   1. It was completed successfully.
   1. an error occured. You can see the error message using the ''info'' command (by typing 'i' in the console).
   1. It yielded using the function ''wait_for_next_round''. Calling this function will suspend your currently running creature code and return control to ''player_think''.
 4. ''player_think'' finished and returns control to the infond server.
 5. the round is finished. At this moment, your creatures act according to the state you set using ''set_state''.
 6. In the next round, your main function is either
   1. restarted, if it completed successfully.
   1. not restarted, if it failed in the last round. use 'r' to restart failed creatures.
   1. resumed, if you used ''wait_for_next_round''. The function ''wait_for_next_round'' you called in 3. will return at this moment.
 7. See 3 :-)

You can load new Code which may replace existing code using the ''Batch Mode''. Uploading new code might change currently suspended code. Resuming would still use the old code. It might therefore be necessary to use the 'r' command, which restarts each creatures ''main'' function.