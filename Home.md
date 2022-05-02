# This wiki is made for the rewritten version
## Configuration file

### Base configurations
* Config.StartLocation _(vector4)_ - Location where the starting ped is found, 4th value (w) in the vector is heading
* Config.StartPedModel _(string)_ - Ped model name which will be spawned at Config.StartLocation
* Config.AddBlip _(boolean)_ - Adds blip to map at Config.StartLocation
* Config.UseTarget _(boolean)_ - Utilizes the qb-target "third eye" to start the job on ped at Config.StartLocation
* Config.PayoutMethod _(string)_ - Usually "cash" or "bank"
* Config.PayoutBasedOnDistance _(boolean)_:
  * True - Calculates and pays out based on GPS shown distance
  * False - Pays out by choosing a random value between "from" and "to" in Config.Destinations

### XP configurations
* Config.JobXP _(positive int)_- Amount of XP that is paid out on job completed
* Config.KeepPenalty _(negative int)_ - Amount of XP that is subtracted once decided to keep the vehicle
* Config.DestroyPenalty _(negative int)_ - Amount of XP that is subtracted once the vehicle is destroyed
* Config.XpGoals _(positive int array)_ - Amount in XP that has to be reached to go up in rank, you can add as much as you like

### Timing configuration
* Config.VehicleDeleteTimeout _(positive int)_ - Time in milliseconds which forcefully deletes vehicle, if player didn't leave the vehicle in this amount of time
* Config.MessageReceiveStart _(positive int)_ - Start time in milliseconds for the message on the phone to arrive
* Config.MessageReceiveEnd _(positive int)_ - End time in milliseconds for the message on the phone to arrive
* Config.CooldownTime _(positive int)_ - Time in seconds before any another player can start another job

### Cop configurations
* Config.CopModel _(string)_ - Ped model name which will be spawned in Config.VehicleModel at Config.Spawns cop coordinates
* Config.VehicleModel _(string)_ - Vehicle model name which will be spawned at Config.Spawns cop coordinates
* Config.SpawnLocalPolice _(boolean)_:
  * True - Spawns a cop with a vehicle and a gun, chases you and shoots
  * False - Nothing happens
* Config.SpawnLocalPoliceChance _(positive int)_ - Chance for the local police to spawn, 1 = always, 2 = 1/2 times, 3 = 1/3 times, etc.
* Config.SendRealPoliceNotification _(boolean)_ - Sends a notification to the real police with your current location
* Config.SendRealPoliceNotificationChance _(positive int)_ - Chance for the notification to be sent, 1 = always, 2 = 1/2 times, 3 = 1/3 times, etc.
* Config.MinimumCopCount _(positive int)_ - How many cops need to be present in the server for the job to be startable, set to 0 if you want it always to be startable

### Command configurations
* Config.PermissionLevel _(string)_ - Permission level required to change XP, usually "god", "admin" or "user"

### Spawn configurations
* Config.Vehicles _(3D string array)_:
  * Each inside array is for a single rank
  * model _(string)_ - the model name
  * name _(string)_ - pretty version of that car's full name
  * Add as many ranks here as there are at Config.XpGoals
  * Cars inside the rank array are chosen randomly
* Config.Spawns _(2D mixed array)_:
  * Each inside array is for a single potential spawn location
  * Locations are chosen randomly
  * name _(string)_ - pretty version of that location's name
  * x,y,z _(int)_ - vehicle spawn coordinates
  * heading _(int 0-360)_ - vehicle heading
  * copx, copy, copz _(int)_ - cop spawn coordinates
  * copHeading _(int 0-360)_ - cop spawn heading
* Config.Destinations _(2D mixed array)_:
  * Each inside array is for a single potential destination location
  * Destinations are chosen randomly
  * name _(string)_ - pretty version of that destination's name
  * x,y,z _(int)_ - destination coordinates
  * from _(positive int)_ - payout amount start value
  * to _(positive_int)_ - payout amount end value

## Language file
To translate this script, change the strings inside this file while keeping the %i, %s. %i represents an integer that will be placed inside replacing the "%i", same with %s but for a string
  