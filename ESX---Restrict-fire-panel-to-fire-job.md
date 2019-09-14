# How to restrict the fire panel to only people with the firefighter job in ESX

Thanks to Barren 791 for this tutorial.

1. Open the top level folder (resources/[inferno-collection]/inferno-fire-alarm)
2. Open the `client.lua` file
3. Add this code below the config
```lua
ESX = nil

Citizen.CreateThread(function()
	while ESX == nil do
		TriggerEvent("esx:getSharedObject", function(obj) ESX = obj end)
		Citizen.Wait(0)
	end

	while ESX.GetPlayerData().job == nil do
		Citizen.Wait(100)
	end

	PlayerLoaded = true
	PlayerData = ESX.GetPlayerData()
end)
```
4. Find this line of code, near the bottom:
```lua
if not FirePanel.Enabled and IsControlJustReleased(0, 38) then
```
5. Replace it with this:
```lua
if IsControlJustReleased(0, 38) and PlayerData.job ~= nil and PlayerData.job.name == "fire" and then
	if not FirePanel.Enabled then
```
6. Find this section, near the middle:
```lua
					-- Send panel to server
					TriggerServerEvent("Fire-Panel:OpenPanel", Panel)
					-- Set enabled locally so it is not opened twice
					FirePanel.Open = true
				end
			end
		end
```
7. Add an extra `end`
8. Enjoy!
***

If you have any troubles, suggestions, feedback, etc, please [check the Wiki](https://github.com/inferno-collection/Fire-Alarm/wiki), [create a new issue](https://github.com/inferno-collection/FireAlarm/issues/new), and/or [contact us on Discord](https://discord.gg/5GZ3Jzt).