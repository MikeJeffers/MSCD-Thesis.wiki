MVC: Model-View-Controller  

## Model:
-World  

### World:
-Tile collection (Tile array that represents 2D game-board)  
-City   

### Tile:
-Type: TileType (enum)  
-coordinate: Pos2D (x, y)  
-Zoning : Zone  

### Zone:
-Type : ZoneType(enum)  
-Building  

### Building:
-Occupants: Person collection  
-Density: Density enum  


### City:
-[TODO]Properties of city: Zoning demands, funds, policies...  
-Person Collection: population  

### Person:
-Happiness : int  
-Wealth : int  
-Work : Building(PlaceOfWork)  
-Home : Building(Residence)  

