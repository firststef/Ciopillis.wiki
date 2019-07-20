# Core functionality

The way that the engine handles input, computation and printing is shown in this snippet:

```c++
    while (!WindowShouldClose())
    {
        Input input = inputManager.ListenToInput();
        //registers input

        Action action = actionManager.InterpretInput(input);
        //observes if input is valid with the current state and changes
        //some of the current object states
        
        Action response = gameManager.ValidateAction(action);
        //computes the input result and sends directives for response

        actionManager.InterpretResponse(response);
        //changes object states accordingly to the response

         screenManager.Draw();
        //prints active objects
   }
```