# Welcome to the Red Storm Rising (RSR) Admin wiki!

## After ED patch the following needs to be done and checked prior to editing miz files

### MissionScripting.lua
From your install folder (not saved games), open `Scripts/MissionScripting.lua`
 	A. Comment out all the lines in the do block below the sanitization function with `-\-`.  This allows the LUA engine access to 		the file system. It should look similar to:
```lua
  --sanitizeModule('os')
  --sanitizeModule('io')
  --sanitizeModule('lfs')
  --require = nil
  --loadlib = nil
``` 
### me_route.lua
From your install folder again, open `C:\Program Files\Eagle Dynamics\DCS World OpenBeta\MissionEditor\modules\me_route.lua` starting on Line 139
	
   ```   
	plane_one_point = {
		actions.turningPoint, 
		actions.flyOverPoint,
		actions.takeoffRunway, 
		actions.takeoffParking,
		--actions.takeoffParkingHot, 
		--actions.landing,
		actions.takeoffGround,	--added 
		actions.takeoffGroundHot, --added
	},
	plane_first_point = {
		actions.turningPoint,
		actions.flyOverPoint,
		actions.takeoffRunway, 
		actions.takeoffParking, 
		actions.takeoffParkingHot, 
		actions.takeoffGround,	--added 
		actions.takeoffGroundHot, --added
	},
 ```
### MissionEditor.lua
3. From your install folder, open 'C:\Program Files\Eagle Dynamics\DCS World OpenBeta\MissionEditor\MissionEditor.lua' uncomment Line 6 (comments in lua are --)
	
```
--test_addNeutralCoalition = true
```
### Check warehouses 
You can check the warehouses by entering the mission editor and clicking on an airfield, then open the warehouse. If they are screwed 

1. Create brand new mission and save it
2. Extract the warehouses file from it (after unzipping)
3. Unzip (a copy of) the current mission file
4. Replace the warehouses in the current mission with the one from the fresh one
5. Zip it back up to a MIZ file
6. Redo all the Fox3/GPS warehouse restrictions (the boring bit)
	



