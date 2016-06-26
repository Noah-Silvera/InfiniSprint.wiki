### Documentation
I've never worked on a project with this many pieces over such a long period of time. Even though it's only been a couple months since I've started, I've already forgotten how many of the functions I've written work. 

I spent some time refactoring and documenting my functions, and doing this has a.) allowed me to develop quicker, and with less mistakes, and b.) allow me a high level view of the function in a black box, pointing me to flaws that I might not have seen.

An example of a flaw I found was the inclusion of an 'auth' parameter in functions externally exposed in my google api adapter. I realized that the authorization process should be internal to the adapter; external functions should only ask for data from google and receive it, not be responsible for authorizing the connection to google.



### Build Systems


DevOps and build systems have probably occupied a good 25% of the time spent on this project.

I started with a tutorials live reloading react/babel/webpack setup. This worked well... for a while. One day I encountered an error in webpack which I spent hours resolving. Another day I had an error where I spent hours more trying to resolve, and could not. To top it off, since I had followed a tutorial, I had no clue how webpack worked, so I didn't know where to start debugging it. I decided to give up on webpack, since I had spent so much time trying to fix the build system. It was too abstracted, and difficult to debug, especially with a complex transpiling process with babel and react. 

I decided to roll out my own own build system with hot-reloading with gulp/babel. This process ended up being more lengthy than I thought because of the complex dependencies introduced by the babel/webpack system. Babel had a couple special transpiling plugins that were neccesary for my code to work. Tracing which plugins I needed down was quite difficult. Then, I needed to roll my own server system out, as webpack had taken care of the routing and serving of client files. This involved a fair bit of error prone refactoring. Finally, It seemed like I got this system working. However, Legacy code from the old system caused the build process to silently fail by **serving the wrong files**. No matter what changes to the source files they were not sent to the client.  

After fixing this, and then immediately encountering more babel trans-piling issues which would need heavy refactoring to resolve, I decided to drop babel. With native code, you can easily trace errors to their source; they are not wrapped up in dozens of framework calls and obscure error messages. 

After dropping babel, I was quickly able to resolve all other issues with native ES6 and move onto actual development.

Build systems with complex components you have little control over can quickly lead to a lot of time spent in DevOps. Babel and webpack made development easier when they were working. However, they also obscured debugging, produced error messages which took hours to debug, and overall, were more trouble than they are worth. At the very least, I should understand the complex component before I use it in my system. That way, I can make a informed decision on whether it is necessary, and more easily debug it when it breaks.

