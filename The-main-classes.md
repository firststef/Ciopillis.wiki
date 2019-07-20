The most common class in Ciopillis Engine is **GameObject**. It holds basic attributes like name and texture, which are needed for rendering. GameObject has a virtual Draw() function, which means that any class that inherits GameObject will be able to change this however it is fit for rendering that object class. 
```c++
class GameObject {
public:
    SString                     name;
    Color                       color = LIGHTGRAY;
    Rectangle                   position = { 0,0,0,0 };
    Texture2D                   texture = { 0 };

    int                         zIndex = -1;

    bool                        isActive = true;
    bool                        isSelectable = false;
};
```

Other classes are **Board** and **Card**. Each can be considered a GameObject, but each has particular attributes. 
```c++
class Board : public GameObject {};
class Card : public GameObject {};
```

Another important class is **Container**, which holds a vector of **Owner** objects. These represent a class for referencing either GameObjects or other Containers.
```c++
class Container : public GameObject {
public:
    vector< Owner >             children;

    enum ContainerType {
        LOGICAL,// don't show this object or his children
        WRAPPER,// shows only his children 
        OVERLAY,// show only object 
        MATERIAL// show object and his children
    } type = LOGICAL;
};

struct Owner
{
    union
    {
        GameObject*             go_pointer;
        Container*              c_pointer;
    };
    char                        type = -1;
    Container*                  parent = nullptr;    
};
```
These Owner objects hold references to objects that are allocated dynamically in the heap memory, which means that they will be destroyed only if *Owner::Destroy()* method is called.

Special Containers - CardContainer and HorizontalContainer extend the base class with specific functions.
```c++
class CardContainer : public Container {};

class HorizontalContainer : public Container
{https://github.com/firststef/Ciopillis/releases/new#
public:
    enum AllocateType
    {
        GET_FIRST_AVAILABLE,
        GET_LAST_AVAILABLE
    };

    AllocateType                allocateType = GET_FIRST_AVAILABLE;

    int                         numOfColumns = 1;
    int                         numOfLines = 1;

    float                       marginLeft = 0;
    float                       marginUp = 0;
    float                       marginRight = 0;
    float                       marginDown = 0;

    float                       spaceBetween = 0;

    bool                        stretchEnabled = false;

    Rectangle*                  positionTable = nullptr;
    Rectangle*                  savedPositionTable = nullptr;
    int*                        indexTable = nullptr;
    int*                        optimizeIndexTable = nullptr;
    bool                        overwritePosOn = false;
};
```

One of the most interesting parts of the classes namespace are the following functions:

```
//used for random extracting or shuffling
vector<Card*> ExtractNCardsFrom(vector<Card*>& container, int n)
{
    ...
}

//returns only the object that you are on top and is also parent
Owner& GetGameObjectUnderPoint(Vector2 point, Container& container, int& order) 
{
    ...
}

//This function will return Container objects - if you specify true for getLogical it will also consider abstract containers
//You could combine GetParentUnderPoint and GetGameObjectUnderPoint to deduce if the object you are on has this parent,
//perhaps by iterating through numbers for order or somehow recursively reaching the parent
Owner& GetParentUnderPoint(Vector2 point, Container& container, int& order, bool getLogical) {
    ...
}

Owner& GetObjectUnderPoint(Vector2 point, Container& container, int& order) 
{
    ...
}

//in version 0.1.0 this tries to search for a potential valid selectable object but when it reaches the order parameter it returns the found object
//if both the parent and the child are selectable - the parent will have priority
Owner& GetSelectableObjectUnderPoint(Vector2 point, Container& container, int& order) 
{
    ...
}
```