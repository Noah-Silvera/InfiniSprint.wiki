### Sockets vs HTTP

I've committed to use sockets for data-transfer within this application, but I'm realizing some of the pros and cons to using them.

**Pros**
* They have a low barrier of entry to set up and shoot data across.
* The data is as custom as you want it and easy to interpret

**Cons**
* No built-in method of storing meta-data: You must devise your own standards. HTTP has meta-data built in
* You have to be careful with the events you choose to implement - It's easy to create uneccesary and complex operations (e.g. 'update just this one event with a custom field, then add it to calendar x'), because you are not restricted to the simple to understand REST verbs. 

Sockets provide great power, and that comes with great responsibility 

### Client server data abstraction

After staying away from the project for a while and coming back to it, I looked at my plan for what to do next. I'm planning to a more informative / complex display to the client, and I noticed that I had planned to change the backend data source to make this easier. I realized that this is a inflexible way to design / work. I decided to simplify my data source to allow flexibility in it's interpretation, and add a helper module on the client side to intercept and sculpt the received data into a format I want to render it in.


### Google Sign-in and front end data model architectural decision.

Early on in the app process, I decided I didn't want to deal with client side google authentication. I decided to defer this to the server side. This created unnecessary complexity, and forced me to store my data in a method that reflected the changing client data model very closely. The client did not deal with manipulation of the event lists because it was not allowed to manipulate google events. 

This whole setup introduced much complexity. The server side data-model was complex, the client had many unnecessary interactions. In addition, if I ever wanted to expand the app to allow other users to interact, they would have to authenticate through the client-side, and it would be difficult to incorporate this functionality. After many struggles, I decided to change my architecture have client side google communication, and have a client side data model with processed the insertion and manipulation of calendar events from google. 

This new architecture allows for simple communication with the server to simply store a list of events with a rank and information from google. The client has it's own complex data model which matches the UI display. If I ever wanted to change the UI display in the future, it will be easier. Rank and Google Calendar Events are fundamental properties of this application, and this is the bare-bones the server stores. This allows future UI changes to be implemented with little to no change to the backend data-model



### Data model

In the process of moving google event processing client-side, I decided to reevaluate how I was managing data client side.

Before, I was pulling directly from the server DB, and rendering exactly what was there. The server handled interfacing with google, and the DB was the source of truth model.

On the client, I did not have direct access to the DB, so it would be more difficult to process changes to google events. I decided to create a client side data model. I found their are 3 components it needs to communicate with. 

* The server, to update the DB with a list of the event state on the client, and receive messages about updates or errors

* Google, to both receive updates on changed events and send updates to events

* and the User interaction component, the Frame, to both receive messages about changed events or update the user display

Since their is two way communication between each component, and hooks are required to 'listen' for changes to events, I felt a pub-sub architecture would be appropriate for the model interaction. This allows the model to broadcast a general 'data updated' message, with a piece of data general enough for each subscriber to process and use for their own purposes. Likewise, each subscriber can notify the model with a common message format and the model will update it's data. 

This architecture reduces the coupling between the model and any individual component of the system, and reduces code repetition in model interaction. This architecture will be implemented with web sockets.