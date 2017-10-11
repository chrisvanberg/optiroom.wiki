###GET_ROOMS
```
CREATE VIEW get_rooms     
AS
    SELECT opti_room.building_id, opti_building.buildingName, opti_room.room_id, opti_room.floorNum, opti_room.roomType, opti_type.roomDescription 
		FROM optiroom.opti_room JOIN opti_building 
		ON opti_room.building_id=opti_building.building_id
		JOIN opti_type
		ON opti_room.roomType=opti_type.roomType;
GO           
 
``` 
Pour utiliser cette Procedure : 
```
SELECT * FROM get_rooms;  
GO   
```


###GET_ROMMSFULL



```
CREATE VIEW get_roomsFull     
AS
    SELECT opti_room.building_id, opti_building.buildingName, opti_room.room_id, opti_room.floorNum, opti_room.roomType, opti_type.roomDescription, opti_room.nbPlace, opti_room.hasSpeaker, opti_room.hasProjector
		FROM optiroom.opti_room JOIN opti_building 
		ON opti_room.building_id=opti_building.building_id
		JOIN opti_type
		ON opti_room.roomType=opti_type.roomType;
GO            
```
Pour utiliser cette Procedure : 
```
SELECT * FROM get_roomsFull;  
GO 
```  