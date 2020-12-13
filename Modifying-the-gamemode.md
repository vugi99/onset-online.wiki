### Usefull global client variables : 
* IsPassive
* IsPoliceman
* IsCriminal
* money
* bank
* IsInARace
* IsInDuel
* InHeistPhase

### Global server variables :
* PlayerData : do PlayerData[player] to get a player data.
* db
* heist_phase_in_progress

### Some client functions :
* CreateNotification(title, content, timeout)
* CreateActivityNotification(title, content, eventname, lobbyid, timeout)
* SetPassive(enable)
* LockPassive(lock)

### Some shared functions : 
* clamp(val,minval,maxval,valadded)
* table_count(tbl)
* table_last_count(tbl)
* split(str,sep)
* O_GetDistanceSquared3D(x, y, z, x2, y2, z2)
* O_GetDistanceSquared2D(x, y, x2, y2)

### Some server functions :
* IsPlayerPassive(ply)
* SetPlayerPassive(ply, enable, from_client)
* CreateZone(minx, miny, maxx, maxy, z, enter_event, leave_event)
* DestroyZone(zoneid)
* IsHeistPlayer(ply)
* IsHeistHostPlayer(ply)
* GetAllHeistPlayers()
* GetHeistHost()
* HasAWeapon(ply)
* IsPoliceman(ply)
* LeavePoliceman(ply)
* IsCriminal(ply)
* GetCriminalBonus(ply)
* LeaveCriminal(ply)
* AddCriminalBonus(ply)
* GetPolicePlayers()
* CreatePickupTrigger(modelid, x, y, z, will_be_destroyed, overwrite_event)
* DestroyPickupTrigger(pickup)
* GetPlayerStoredVehicle(ply)
* ResetPlayerStoredVehicle(ply)
* GetVehicleStoredOwner(veh)
* SetPlayerStoredVehicle(ply, veh)
* GetPlayerStoredSpecialVehicle(ply)
* ResetPlayerStoredSpecialVehicle(ply)
* GetVehicleStoredSpecialOwner(veh)
* SetPlayerStoredSpecialVehicle(ply, veh)
* GetPlayerStoredAdminVehicle(ply)
* ResetPlayerStoredAdminVehicle(ply)
* GetVehicleStoredAdminOwner(veh)
* SetPlayerStoredAdminVehicle(ply, veh)
* GetPlayerStoredPoliceVehicle(ply)
* ResetPlayerStoredPoliceVehicle(ply)
* GetVehicleStoredPoliceOwner(veh)
* SetPlayerStoredPoliceVehicle(ply, veh)
* IsPlayerInADuel(ply)
* HasInventoryWeapon(ply, weapid)
* IsPlayerFriendWithPlayer(ply, otherply)
* PlayerAlreadySentFriendRequestTo(ply, otherply)
* GetFriendSetting(ply, settingid)
* IsInRacingLobby(ply)
* HasEnoughMoney(ply, price)
* Buy(ply, price)
* Sell(ply, price)
* FromBankToCash(ply, amount)
* FromCashToBank(ply, amount)

### Dimensions (serverside)
#### Functions : 
* CreateDimension(dimname, destroyed_next) : destroyed_next means that everything in this dimension will be destroyed if he leave this dimension
* IsValidDimension(id)
* GetAllDimensions()
* GetDimensionName(id)
* GetDimensionByName(dimname) tip : use GetDimensionByName("base") to get the base dimension
* DestroyDimension(id)
* ResetObjectDimension(obj), ResetVehicleDimension(veh), ResetPickupDimension(pid), ResetNPCDimension(npc), ResetDoorDimension(door), ResetText3DDimension(text) : WARNING, YOU NEED TO CALL THIS BEFORE YOU DESTROY SOMETHING THAT WAS IN A DIMENSION
* AddPlayerInDimension(ply, id), AddObjectInDimension(obj, id), AddVehicleInDimension(veh, id), AddPickupInDimension(pid, id), AddNPCInDimension(npc, id), AddDoorInDimension(door, id), AddText3DInDimension(text, id) : USE THESE FUNCTIONS INSTEAD OF THE DEFAULT ONES
* GetDimensionPlayers(id), GetDimensionObjects(id), GetDimensionVehicles(id), GetDimensionPickups(id), GetDimensionNPCS(id), GetDimensionDoors(id), GetDimensionTexts3D(id)
#### Events : 
* OnDimensionDestroyed(id, name) WARNING : everything that was in this dimension is destroyed so you can't use functions on things that was in this dimension
* OnDimensionCreated(id, name)