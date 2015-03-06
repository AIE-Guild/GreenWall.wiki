If you need to provide debugging information for GreenWall to help identify the cause of a problem, here is the procedure for collecting the information.

- Log into WoW.
- Enable debugging with the following commands.
```
/gw log on
/gw debug 5
```
- Trigger the issue, if possible.
- Disable debugging.
```
/gw debug 0
/gw log off
```
- Log out of Wow.
- Send the file `C:\Program Files (x86)\World of Warcraft\WTF\Account\ACCOUNT\Realm Name\Character\SavedVariables\GreenWall.lua` to greenwall@aie-guild.org.