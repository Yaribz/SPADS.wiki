# Lobby Protocol Modification Proposal part 1: introducing a generic way to send battle data

## Why this proposal ?

Currently lots of different commands are used to set/update/remove/transmit battle data: SETSCRIPTTAGS/REMOVESCRIPTTAGS, DISABLEUNITS/ENABLEUNITS/ENABLEALLUNITS, ADDSTARTRECT/REMOVESTARTRECT...
All these data work the same way: they are set by the host, stored in memory by the lobby server, sent automatically to any new client joining the battle and sent to all the clients in the battle when they are updated by the host. Factorizing these commands into a few more generic commands would simplify the protocol, improve extensibility and ease code factorization. These reasons alone might not be sufficient to justify refactoring a protocol which already works as it is, however the autohost system would also benefit from being able to transmit host-specific battle data the same way. Instead of adding yet another couple of commands to the lobby protocol for this, it might be a good opportunity to replace all these specific commands by a few generic ones.

In addition:
* The SETSCRIPTTAGS/REMOVESCRIPTTAGS commands names aren't as relevant as they used to be (the lobby clients no longer generate a start script containing these tags, only the host is)
* The SETSCRIPTTAGS/REMOVESCRIPTTAGS commands are (ab)used to send battle data which aren't written even in the host startscript.
* The DISABLEUNITS/ENABLEUNITS/ENABLEALLUNITS commands only allow disabling units entirely. They don't allow setting a limit number, although the functionality is available in the Spring engine.
* The ADDSTARTRECT/REMOVESTARTRECT commands don't allow removing all the start rectangles in one shot (very useful when map is changed), instead the host needs to send as many REMOVESTARTRECT commands as existing start boxes (with correct team indexes...)
* Similarly, for example there is no way to clear all the map options with a simple command (also very useful when map is changed), instead all the existing map options need to be sent as REMOVESCRIPTTAGS parameters

## How to improve the situation ?

By replacing the 7 commands listed previously (SETSCRIPTTAGS/REMOVESCRIPTTAGS, DISABLEUNITS/ENABLEUNITS/ENABLEALLUNITS and ADDSTARTRECT/REMOVESTARTRECT) by 2 more generic commands: SETBATTLEDATA/REMOVEBATTLEDATA.

The SETBATTLEDATA/REMOVEBATTLEDATA commands would work quite the same as the existing SETSCRIPTTAGS/REMOVESCRIPTTAGS commands except they would take an additional "type" parameter as first parameter.

### Syntax (using Spring lobby protocol description format):

    SETBATTLEDATA type {pair1} [{pair2}] [{pair3}] [{...}]
    REMOVEBATTLEDATA type [key1] [key2] [...]



### Allowed values for "type" parameter: "ModOptions", "MapOptions", "EngineOptions", "UnitLimits", "StartRects", "Host"
* type=ModOptions : for all data which are currently sent using "SETSCRIPTTAGS game/modoptions/..." (i.e. only data consistent with current game according to unitsync)
* type=MapOptions : for all data which are currently sent using "SETSCRIPTTAGS game/mapoptions/..." (i.e. only data consistent with current map according to unitsync)
* type=EngineOptions : for all data which are currently sent using "SETSCRIPTTAGS game/..." (only "StartPosType" and "GameStartDelay" afaik ?)
* type=UnitLimits : for all units limits which are currently managed using DISABLEUNITS/ENABLEUNITS/ENABLEALLUNITS commands (i.e. only unit names consistent with current mod according to unitsync)
* type=StartRects : for all data which are currently managed with ADDSTARTRECT/REMOVESTARTRECT commands
* type=Host : for host settings such as important autohost parameters which are useful to clients (the allowed host settings could be restricted at uberserver level and require approval)

For all types except "StartRects" and "Host", maybe uberserver should convert the keys and values to lowercase (to keep same behavior as previously with SETSCRIPTTAGS).
If no key parameter is provided when using REMOVEBATTLEDATA command, all the keys for the specified type are removed.

### Examples: (`<SP>` = space character, `<TAB>` = tabulation character)

    SETBATTLEDATA <SP> ModOptions <SP> startmetal=1000 <TAB> betterunitmovement=disabled
    SETBATTLEDATA <SP> UnitLimits <SP> armflea=50
    SETBATTLEDATA <SP> Host <SP> type=autohost:SPADS <TAB> mode=TeamFFA
    SETBATTLEDATA <SP> StartRects <SP> allyTeam2=0 160 40 200 <TAB> allyTeam3=160 0 200 40
    REMOVEBATTLEDATA <SP> StartRects
    REMOVEBATTLEDATA <SP> StartRects <SP> allyTeam2 <SP> allyTeam3

### Note:
The JSON format could also be used instead of the key=value list format, but the data structure managed here is actually very simple so I'm not sure there would be any benefit.
