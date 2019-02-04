## Why should I use async-selector in my redux project?

TLDR: For the same reasons you should use reselect in your project.

This is the section for people who are currently using other popular libraries like redux-thunk and redux-saga or maybe just vanilla JS async functions, and aren't convinced of the need. Let's start by saying that this library is absolutely not a replacement for those libraries. But you might find yourself using them a lot less. Also, if you don't already use reselect in your project, please start. This will give the theoretical basis for why selectors and async-selectors are critical for a successful redux project as it scales in complexity.

### A case for selectors.

Lets start with the basics. The state of the application should be uniquely described by the redux state. The key point is that a redux application is _a state function_; it doesn't depend on past states, only the current one. And the state can only be changed as the result of a set of actions. In effect, the state is an _abstraction_ of the actions. If your state consists of a number N which is then rendered, the rendering logic doesn't need to change just because someone added an new action which effects N.

But no need to stop there. Let's say we have a more complicated app. Let's say we are trying to write an app which determines if the user is allowed to drive. The state might contain a few variables: age, country, isDrunk. The part of the UI that renders the result should only care about whether or not the user can drive, nothing else. So we need another abstraction. We can create a selector that "subscribes" to the parts of the state it needs. And if the calculation grows in complexity we can chain together more of these selectors together. And because these selectors are memoized, we are actually doing something quite similar to _dynamic programming_. Optimal performance, optimal abstractions, scalable code, life is good.

Now to show why async selectors come in. Lets say the calculation needs to be moved to the server for an number of reasons. How do you handle it? If you are using redux-saga (for example), you might listen to all the actions that could effect any of the variables that are used to construct the HTTP request. But here is the problem. The actions that could change state variables could easily change at any time as the app evolves. The state variables that are needed to construct the query could too. Maybe later, you need to pass in the gender of the user. So we are effectively writing code that is dependent on the _implementation details_ of the computation. That is basically the definition of brittle code.

If the code is inherently simple with low levels of abstraction, the importance of async selectors may not be obvious (but they do eliminate some boilerplate at least!). But if you have a complex app with long chains of selectors and/or need to implement save/reload and undo/redo, and it involves a lot of asynchronous code (like most apps do), then async selectors become critical.

### Limitations of async selectors

Put simply, you shouldn't try to use async selectors for everything for the same reasons you can't use reselect selectors for everything. Let's say the computation shouldn't be done every time the user changes an input field but rather when the user clicks a button. Now the computation is actually triggered by a specific action and the resultant data is NOT a function of what's in the input fields. An action-based solution like a reducer or a saga is the correct tool for the job.

There are some gray areas where it isn't 100% certain what the best approach is. An example is when you have a complex cache or load some data and then edit it. But most of the time the correct choice is pretty black-and-white given the requirements of the project.










