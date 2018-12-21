An **Event Reducer** is simply a term used to describe a single `Event Handler` that acts as the "catch all" of `Event Handlers`. Inspired by **Redux**, it works in the same manner therefore anyone that is used to **Redux's** `Reducers` can easily add-to and manage it.
### Why Would I Use One?
The idea behind an **Event Reducer** is that it provides one _universal_ `event handler` that can be used by all elements in a component. Another advantage is that it is automatically a `curried` function, therefore binding is not needed. This means that there is no need to do anything like `this.myFunction = this.myFunction.bind(this);` in the `constructor`.

By `currying` a function back to the element that needs the `event handler`, you are able to provide actual arguments to the handler as well. This being said there are countless ways to calculate how to handle said event based on arguments that are passed to it along with the actual `Event` object as well.

A final reason to think about using an **Event Reducer** is for debugging and error-prevention. This is because everything that needs an `event handler` will call this function to handle its event - if the specific event does not have a handler for it, then it will run through the `default` case and simply warn you that you are not properly handling an event, instead of throwing an error. This `default` case can be setup to debug certain events as well by printing the `event`, `event_data`, or anything else.
### But I Like Having First-Class Methods Handle Events
The down-side to this is that your `event handlers` are now being mixed in with your Component's actual `methods`. While there is nothing wrong about this to you, another developer skimming through your code may not be able to tell what is an `event handler` and what is a `method`. This simply holds back development in order to research the code and decipher where these are all used and how.

By using an **Event Reducer** your code is now more organized in the sense that all `event handlers` are in one place, and can be easily identified as such and are actually more powerful in terms of handling their event.

**Organized code is good code.**
### How Does It Work?
Simply start with a `method` in your Component that is named conveniently, so that you know what it does. This `method` will accept two `arguments`, or more if you think it's necessary. The first being `event_name`, which will be used to decide which handler to use/return when called. The second one is optional and only used for more complex purposes, `event_data = {}`. By having it default to an empty `Object` it can be used even if nothing is provided.

Inside of this will be a simple `switch` statement containing each `event` that needs to be handled along with its handler to be returned to the event.
```
handleEvent(event_name, event_data = {}) {
  switch(event_name) {
    case 'ON_CLICK':
      return event => {
        // Handle the event.
      }
    default:
      return event => {
        // No handler exists for the event called.
      }
  }
}
```
This will now be your Component's **Event Reducer**. In order to use this in a Component you would simply add this method with the `event_name` set in its call:
```
<button onClick={this.handleEvent('ON_CLICK')}>Test</button>
```
Now, for the more complex Components that have many elements that need an `onClick` handler, you can still use the same method, however you'll need to provide `event_data` to specify which way to handle this event.

In your **Event Reducer** you would modify your `ON_CLICK` case to something like this...
```
case 'ON_CLICK':
  return event => {
    switch(event_data) {
      case 'button_1':
        // Handle the event for button_1 onClick.
        break;
      case 'button_2':
        // Handle the event for button_2 onClick.
        break;
    }
  }
```
Now it is able to handle `onClick` events for multiple elements without needing to create another `first-class` method in your Component.

In order to differentiate between the `onClick` being called using `event_data`, we would modify the `onClick` event on the `button` to this...
```
onClick={this.handleEvent('ON_CLICK', 'button_1')}
```
This can be done for as many elements as needed. `event_data` can be passed and used in whatever way you prefer. An entire `Object` of data can be passed into it based on custom data which the handler can actually use to change how it handles the event as well.
### What Does This Solve?
There are times when developers need to `curry` a function in an `event handler`, and unfortunately the first course of action that comes to mind is to define a function within the `render` method of a Component. This is not good for performance or clarity of the handler's intent.

Defining a function within the `render` method is considered bad practice because it generates a more garbage for the page. Luckily **JavaScript** has a garbage collecting phase during runtime, however it is not the best. With the `render` method running every time the Component needs to update, it is defining `X` amount of functions over and over. Just because you only put the code there once doesn't mean that it's saved and used over and over... your Component is literally telling **JavaScript** to create a `new Function()` every time it updates, which in a lot of cases is 10-30 times per second.

As reference to this claim, this article provides more insight: [Why Arrow Functions and Bind In Reacts Render Are Problematic](https://medium.freecodecamp.org/why-arrow-functions-and-bind-in-reacts-render-are-problematic-f1c08b060e36)