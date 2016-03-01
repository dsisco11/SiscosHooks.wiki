Here you can find a list of all the events offered by the library and information about the arguments they give and the value types they can return.  
  
All of these events are under the `SiscosHooks.HOOK_ID enum`.  
  
  
### VacPak_Think  
Called at the beginning of the VakPak's update function.  
**Class**: `WeaponVacuum`  
**Args**: N/A  
***
  
### PreEntitySpawn  
Called _BEFORE_ the entity spawner starts looping to spawn `num` entitys.  
**Class**: DirectedActorSpawner  
**Args**: `int num, Randoms rand`  
***
  
### EntitySpawner_Init  
You can change the default spawn ratios here. Look at `((DirectedActorSpawner)sender).cell` which is an instance of the `CellDirector` class.  
**Class**: `DirectedActorSpawner`  
**Args**: N/A  
***
  
### EconomyInit  
Beginning of the economy's initialization. Modify the senders `baseValueMap` var to change item base values.  
**Class**: `EconomyDirector`  
**Args**: N/A  
***
  
### 