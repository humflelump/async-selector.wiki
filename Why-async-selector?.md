## Why should I use async-selector in my redux project?

TLDR: For the same reasons you should use reselect in your project.

This is the section for people who are currently using other popular libraries like redux-thunk and redux-saga or maybe just vanilla JS async functions, and aren't convinced of the need. Let's start by saying that this library is absolutely not a replacement for those libraries. But you might find yourself using them a lot less. Also, if you don't already use reselect in your project, please start. This will give the theoretical basis for why selectors and async-selectors are critical for a successful redux project as it scales in complexity.

### A case for selectors.

Lets start with the basics. The state of the application should be uniquely described by the redux state. The key point is that a redux application is _a state function_; it doesn't depend on past states, only the current one. And the state can only be changed as the result of a set of actions that generally the user of the app creates. In effect, the state is an _abstraction_ of the actions. If your state consists of a number N which is then rendered, the rendering logic doesn't need to change just because someone added an new action (ex: "PLUS_TWO").

But no need to stop there. Let's say we have a more complicated app. Let's say we are trying to write an app which determines if the user is allowed to drive. The state might contain a few variables: age, country, isDrunk. The part of the UI that renders the result should only care about whether or not the user can drive. So we need another abstraction. We can create a selector that "subscribes" to the parts of the state it needs. And if the calculation grows in complexity we can chain together more of these selectors together. And because these selectors are memoized, we actually doing something quite similar to _dynamic programming_.






