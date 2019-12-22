# Welcome to the Red Storm Rising (RSR) Admin wiki!

### After ED patch the following needs to be done and checked prior to editing miz files or any files really complete the following:

 1. Edit your files for mission editing, from your install folder (not saved games), open `Scripts/MissionScripting.lua`
 	A. Comment out all the lines in the do block below the sanitization function with `-\-`.  This allows the LUA engine access to 		the file system. It should look similar to:
```lua
  --sanitizeModule('os')
  --sanitizeModule('io')
  --sanitizeModule('lfs')
  --require = nil
  --loadlib = nil
``` 
 2. From your install folder again, open `C:\Program Files\Eagle Dynamics\DCS World OpenBeta\MissionEditor\modules\me_route.lua` starting on Line 139
	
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
    

3. From your install folder, open 'C:\Program Files\Eagle Dynamics\DCS World OpenBeta\MissionEditor\MissionEditor.lua' uncomment Line 6 (comments in lua are --)
	
```
--test_addNeutralCoalition = true
```


	



