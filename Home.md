**Key Features**:

**Store**: Utilizes the centralized Store in NGRX to maintain the application's state. The Store holds the current count value in this demo.

**Actions**: Demonstrates the use of Actions to describe unique events or changes that can occur in the app. In the counter app, actions like 'Increment', 'Decrement', or 'Reset' trigger state modifications.

**Reducers**: Implements Reducers to define how the application state changes in response to dispatched Actions. Reducers take the current state and an action, and then return a new state based on that action.

Functionality:

**Increment**: Allows users to increase the counter value by dispatching an 'Increment' action.

**Decrement**: Enables users to decrease the counter value by dispatching a 'Decrement' action.

**Reset**: Provides functionality to reset the counter value to zero by dispatching a 'Reset' action.

Technologies Used:

**Angular**: The app is built on Angular, a popular TypeScript-based web application framework.

**NGRX**: Utilizes NGRX library to manage the state and demonstrate concepts like Store, Actions, and Reducers.
