Welcome to the digging-up wiki!
- **Cell** - Map cell. Holds id reference to generic _Block_ or specific _Entity_
- **Block** - Generic tiles with fixed properties. Can turn the cell into `solid | platform | air`
- **Item** - Controls how _Player_ interacts with the world. uses can be limited or unlimited
- **MiningItem** - Tools that remove _Blocks_
- **Entity** - stuff with an `entityID`. Is a phaser `Container`. Is unique. Stores complex state
- **DropEntity** - _Entity_ that gives _Player_ a certain amount of one _Item_