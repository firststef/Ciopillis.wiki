### Object management

The game was built with the use of an [Entity Component System](https://en.wikipedia.org/wiki/Entity_component_system) framework, followingly referenced as ECSlib. 

To understand this design better we compare it to what was considered the natural way of implementing a game system: **object-oriented inheritance hierarchies**. Everything in the game was an instance of the class **Object** or its derived classes. Each object would interact most commonly with either it's base or derived classes instantiations, and in some cases with other classes. **The game logic** was based on the **coordination between the classes**, most often in the form of *hierarchical trees*, with parents controlling the actions of the children and the children transmitting responses.

But at a certain point, several problems arised. One of the most important was the process of maintaining the code: Adding new functionalities inevitably involved the use of increasingly complex issue-solving techniques, which even though it was educational, proved tedious and hindered the development of the game.

With ECS, this aspect is solved:

> **Entity–component–system** (**ECS**) is an architectural pattern that is mostly used in the game development industry. ECS follows the composition over the inheritance principle that allows greater flexibility in defining game object types. The behavior of each entity can change depending on what components it holds at a certain moment. 

 **Entities** (the correspondent of Objects) now held attributes called **Components** (essentially data units), that are evaluated independently in such a matter that these structures are seemingly dependency-free. **The new game logic** is driven by **Systems**, each taking a single type of Component and editing the data in these units. Adding new functionalities now consists of adding a new System with its independent logic and a matching component (though this is not mandatory). 

Because these systems are independent, the adding, removing, runtime disabling or enabling would not crash the game or impact in any way other modular functionalities. Also, the behavior of the main game unit, the Entity, can easily change during the game based on the contained components.
