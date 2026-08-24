# CECodeInclude
Serves as server for extensions that are used in my tables
<br>For C Code
into cheat table
```lua
local internet = getInternet('ce')
if (internet) then
   local res = internet.getURL("https://raw.githubusercontent.com/Frouk3/CECodeInclude/refs/heads/main/paste_name_which_to_pull_file.h"):gsub("\r", "")
   local file = io.open(getCheatEngineDir().."/include/paste_name_for_file_here.h", "w")
   if (file) then
      file:write(res)
      file:close()
   end
end
```
Example for pulling mono.h from commit based on commit's SHA256
```lua
local internet = getInternet('ce')
if (internet) then
   local res = internet.getURL("https://raw.githubusercontent.com/Frouk3/CECodeInclude/36b9a8b18095da811eb05c470e210a0282e68f4e/mono.h"):gsub("\r", "")
   local file = io.open(getCheatEngineDir().."/include/mono.h", "w")
   if (file) then
      file:write(res)
      file:close()
   end
end
```
