Some challenges I faced and things I learned when building this project.

### Documentation
I've never worked on a project with this many pieces over such a long period of time. Even though it's only been a couple months since I've started, I've already forgotten how many of the functions I've written work. 

I spent some time refactoring and documenting my functions, and doing this has a.) allowed me to develop quicker, and with less mistakes, and b.) allow me a high level view of the function in a black box, pointing me to flaws that I might not have seen.

An example of a flaw I found was the inclusion of an 'auth' parameter in functions externally exposed in my google api adapter. I realized that the authorization process should be internal to the adapter; external functions should only ask for data from google and receive it, not be responsible for authorizing the connection to google.

### Data Currency

Having a common currency when it comes to data is so important. In the design stage, I debated creating my own brand new data structure using the data google returned to me. I realized in writing it, how in-extensible this was. I lost whatever data from google I didn't capture hard-coded, and had to put a lot of effort into transferring from one structure to another. 

I decided instead to extend the data google returned to me with my own properties. This allows for a much simpler synchronizing process between the two data sources, and for extensibility when google adds new meta-data, or I add new meta-data.


### BDD Testing

In this project, I'm using the BDD process, and learning it's pros and cons. 
Initially, I gravitated towards writing tests for EVERY case a function can receive. After reading more about BDD, I realized this pattern was wasteful ( in time ) and not as effective as focusing on the use-cases of a function. 

This was especially true for the google_api tests. All the tests of the api are dependent on other parts of the API. I actually tried to test whether the API was working instead of whether my functions were calling it correctly with all sorts of input. This lead to tests that are useful, but highly coupled and do not test error cases

I started thinking about what I am trying to accomplish with the function, and what it will be utilized for. This led to more black-box tests that covered a specific behavior I was trying to accomplish with the software. These tests more accurately tested the use-cases of the functions within, and the behavior of the system in the intended uses, which is the most important component to test.

### Testing external API's

In this project, I tried to test my communication with the google calendar api. However, in order to test the API, I had to use the API to see the results. My test cases ended up being so tightly coupled that if one broke, they all did. After struggling to get this to work for a long time, I decided that this testing was more suited to manual work, as I could guarantee the results returned from looking at the google webpage were correct. Manual testing offered both a time and complexity benefit for this type of testing

### Using external API's

In this project, I'm using googles calendar API. I decided to use their javascript wrappers for the HTTP requests to google, as I thought this would be simpler to work with. However, their methods are not well documented. The HTTP requests however, are well documented. Since the javascript wrapper functions were so badly documented, I was unable to use any but the simplest of them, and resorted to using HTTP requests to communicate with the API.

### Build Systems

Using someone else's build system is great. It can get you going without a lot of overhead. But when errors occur, and you don't understand the system, it can be a nightmare to debug. Starting off this project, I used webpack to load and hot-reload all my files. However, I encountered a strange bug in June, which I had no clue how to debug. I did't understand webpack enough to even know where to start. This was not the first time I'd encountered troubles because I didn't understand webpack, so I decided to switch to gulp and express, as I can understand and use that build system, and it will save me time in the long run developing.

### Debugging

I've gotten significantly better at debugging my code since I started this project. A technique I've naturally gravitated too is using breakpoints to enclose a smaller and smaller area. The process goes like this.

1.) Set a breakpoint where you know the state of the application is correct

2.) Set a breakpoint where you know the state of the application is wrong.

3.) jump through sections of the code, setting the correct breakpoint further along, and lowering the wrong breakpoint once you have jumped to an error state

4.) repeat until you enclose the error's location


I've found that having comments and descriptions of what the function is doing significantly helps in determining the correct state of the application at that point.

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

After staying away from the project for a while and coming back to it, I looked at my plan for what to do next. I'm planning to a more informative / complex display to the client, and I noticed that I had planned to change the backend data source to make this easier. I realized that this an inflexible way to design / work. I decided to simplify my data source to allow flexibility in it's interpretation, and add a helper module to intercept and sculpt the received data into a format I want to render it in.

### Build Systems

DevOps and build systems have probably occupied a good 25% of the time spent on this project.

I started with a tutorials live reloading react/babel/webpack setup. This worked well... for a while. One day I encountered an error in webpack which I spent hours resolving. Another day I had an error where I spent hours more trying to resolve, and could not. To top it off, since I had followed a tutorial, I had no clue how webpack worked, so I didn't know where to start debugging it. I decided to give up on webpack, since I had spent so much time trying to fix the build system. It was too abstracted, and difficult to debug, especially with a complex transpiling process with babel and react. 

I decided to roll out my own own build system with hot-reloading with gulp/babel. This process ended up being more lengthy than I thought because of the complex dependencies introduced by the babel/webpack system. Babel had a couple special transpiling plugins that were neccesary for my code to work. Tracing which plugins I needed down was quite difficult. Then, I needed to roll my own server system out, as webpack had taken care of the routing and serving of client files. This involved a fair bit of error prone refactoring. Finally, It seemed like I got this system working. However, Legacy code from the old system caused the build process to silently fail by **serving the wrong files**. No matter what changes to the source files they were not sent to the client.  

After fixing this, and then immediately encountering more babel trans-piling issues which would need heavy refactoring to resolve, I decided to drop babel. With native code, you can easily trace errors to their source; they are not wrapped up in dozens of framework calls and obscure error messages. 

After dropping babel, I was quickly able to resolve all other issues with native ES6 and move onto actual development.

Build systems with complex components you have little control over can quickly lead to a lot of time spent in DevOps. Babel and webpack made development easier when they were working. However, they also obscured debugging, produced error messages which took hours to debug, and overall, were more trouble than they are worth. At the very least, I should understand the complex component before I use it in my system. That way, I can make a informed decision on whether it is necessary, and more easily debug it when it breaks.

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