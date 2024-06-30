# What does Harmony Results do?

Harmony Results is the implementation of a simple and generic discriminated union of a success result with a value or an error result. Before we dive deep into its features, let's take a look at what railway-oriented programming is, its benefits, and how it is connected to Harmony Results. If you are already familiar with the concept, feel free to skip the following section.

# Railway Oriented Programming
Railway-oriented programming is a way of handling function calls and errors in programming. Imagine you have two train tracks: one for success and one for failure.

* **Starting Point**: When you call a function, the train starts on the success track.
* **Switches**: Each step in your function has a switch (not a programmatic one). If everything goes well, the train stays on the success track. If something goes wrong, it switches to the failure track.
* **End of the Line**: At the end of your process, you check where the train is. If it's on the success track, everything worked. If it's on the failure track, you know an error happened somewhere along the way.

In essence, railway programming is all about 
1. Handling as many possible errors as possible without interrupting the program flow
2. Not assuming that a method will be inherently successful without explicitly checking

<img width='700' src='https://github.com/mStylias/Harmony/assets/57811193/5cfedba0-eb5e-430e-8a6e-9035c74d08ec' alt='railway-programming-example'>

## So, how does Railway Oriented Programming differ from exception based error handling?

Using exceptions for flow control has several drawbacks. For instance:

1. As the application grows, an increasing number of custom exception classes may need to be created, leading to **messy code**.
2. It creates **complexity** in flow control and **obscures execution paths**. When an exception is thrown, the flow is redirected to the nearest try-catch block, which could be several callbacks back or even to global exception handling. On a large scale, this becomes difficult to follow and manage.
3. They are bad for **performance**. The Exception object is quite a heavy data structure as it contains huge chunks of data like the stack trace. Also it can contain inner exceptions, that also contain a lot of data. All this extra information is stored on the heap and put pressure on the garbage collector.
4. The caller of a function can't always easily know in advance whether the function can throw an exception and they are not obligated to handle it.
