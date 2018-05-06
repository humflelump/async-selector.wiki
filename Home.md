A simple, lightweight library inspired by [reselect](https://github.com/reduxjs/reselect) which allows you select data out of a remote database almost as easily as you would from local state. This library will normally be used in conjunction with redux and reselect but it has no dependencies.

# What It solves
A normal (naive) approach to handling fetching data from a database in redux would be
- Initiate a request is response to some event (app loaded, component mounted, search text changed, etc)
- dispatch an action to change a variable in state so you can render a loading message
- handle a promise rejection in a similar way
- handle a promise resolution by populating state with the new data

### Problems
This way has many common problem that just about everybody has experienced
- An old request could potential overwrite the data of a newer request if you don't handle that edge case.
- During the time between the request being sent and the response received, you are rendering stale data, unless you write extra code.
- Having many variables in state and associated actions/reducers for the query state is a lot of redundant, tedious code
- If you have requests that depend on previous responses, this could result in callback hell and/or difficulty in reuse of the response data.
- There is no guarantee that multiple duplicate requests will be made.
- Sending queries in response to user actions can result in brittle code and isn't really in the spirit of redux/reselect (Unless its actually necessary)




