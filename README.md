# CECodeInclude
Serves as server for extensions that are used in my tables
<br>For C Code
into cheat table
```lua
local internet = getInternet('ce')
if (internet) then
   local res = internet.getURL("https://raw.githubusercontent.com/Frouk3/CECodeInclude/refs/heads/main/mono.h")
   local file = io.open(getCheatEngineDir().."/include/mono.h", "w")
   if (file) then
      file:write(res:gsub("\n", ""))
      file:close()
   end
end
```
