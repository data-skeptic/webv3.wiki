# Data Service
The Key to the Door of _APIs_. **Data Service** is a cleaner approach to using _APIs_ and retrieving data from a database or server _RESTfully_. This entry in the Wiki is meant to be used as a guide to using, and adding to, **Data Service** so that ALL of our _APIs_, both internal and external, can be used in the same fashion as well as communicate with each other if needed.
### _How Does It Work?_
The **Data Service** is basically just `middleware` for **Redux** that intercepts each dispatched `action` before it gets to the _Reducer_. It works in a very similar style to a _Reducer_, and even looks the same. Once an `action` is fired by **Redux's** `dispatch` function, **Data Service** is handed this action to decide what to do with it.

Based on this, **Data Service** can have its own `actions` that are not even a part of the _Reducer_. The advantage to doing it this way is that it is able to `dispatch` actions to the _Reducer_ without throwing any `errors`. Think of it as more of a form of organization.

If we need to get data from our _API_, we just add the action to **Data Service**, and let it make the _RESTful_ call to retrieve it. When it has finished the `async` call and obtained the data, it can then `dispatch` an action to the _Reducer_ to store/save this data.
### Why Not Just Use Multiple _Reducer_ Actions?
This is not how **Redux** was intended to be used. _Reducers_ are only meant to handle data and state, not step outside of its own home - in this sense, our web page or app.

This is why **Redux** throws an error and does not allow _Reducers_ to use `dispatch`. The concept behind this is that **Redux** is meant to be the "_Single Source of Truth_". This cannot be the case if the _Reducer_ is getting data and manipulating it itself.

For a more detailed explanation: If we had an `action` that made a _RESTful_ call to get data, and while that data was being retrieved, another `action` was fired that changed the data that was used in that _RESTful_ call, then the data we would be getting would not be the data we are expecting.

This is where **Data Service** comes in. The _Reducer_ doesn't get data, and only acts on that data when it is told the data is there.
### How Do I Use Data Service?
Using **Data Service** is done exactly how a _Reducer_ would be used. As long as the appropriate `action` is called, and the correct data is supplied then the **Data Service** will take care of the rest.

Keep in mind, after **Data Service** starts working, the `action` is passed directly to the _Reducer_. This is important to remember because any `actions` in **Data Service** and the _Reducer_ will both be fired. There is "_ALMOST_" not reason to ever have the actions named the same in both.

### Naming Convention
Because of the fact that **Data Service** and _Reducers_ share the same call, it is very important to follow a _Naming Convention_ with the two as far as `actions` are concerned.

_Best Practices_ suggest giving `actions` that make _RESTful_ calls, and/or **GET** data from anywhere else be prefixed with `GET:` and any associated `actions` in the _Reducer_ be prefixed with `UPDATE:`, or `SET:`. With this concept, getting `MY_DATA` would have an `action` in **Data Service** as `GET:MY_DATA`. Inside of that `action`, when the data has been successfully retrieved, it would then `dispatch` an `action` to the _Reducer_ called `SET:MY_DATA` or `UPDATE:MY_DATA`.

Basically, when we need the data, **Data Service** stops the _Reducer_, telling it to wait for the data. When it has the data, it then tells the _Reducer_ that it can continue what it needs to do with it.