Some challenges I faced and things I learned when building this project.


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

### Debugging

I've gotten significantly better at debugging my code since I started this project. A technique I've naturally gravitated too is using breakpoints to enclose a smaller and smaller area. The process goes like this.

1.) Set a breakpoint where you know the state of the application is correct

2.) Set a breakpoint where you know the state of the application is wrong.

3.) jump through sections of the code, setting the correct breakpoint further along, and lowering the wrong breakpoint once you have jumped to an error state

4.) repeat until you enclose the error's location


I've found that having comments and descriptions of what the function is doing significantly helps in determining the correct state of the application at that point.

