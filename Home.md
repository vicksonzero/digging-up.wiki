Welcome to the digging-up wiki!
- **Cell** - Map cell. Holds integer reference to generic block or specific Entity
- **Block** - Generic tiles with fixed properties. Can turn the cell into `solid|platform|air`
- **Item** - Controls how Player interacts with the world. uses can be limited or unlimited
- **MiningItem** - Tools that remove blocks
- **Entity** - stuff with an entityID. Is a phaser container. Is unique. Stores complex state
- DropEntity - Entity that gives Player a certain amount of one Item