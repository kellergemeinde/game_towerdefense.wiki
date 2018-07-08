# Basic Overview and Concept

This is a message based one publisher many subscriber Eventsystem.

So anyone can send a single Event to a unknown number of receivers.

# Basic usage

First you need a EventSystem (Assets/Scripts/EventSystem/EventSystem) component in your Scene, so you have a fully initialiazed EventManager.

To obtain a EventManager, which is responsible for sending and receiving you need to call:

`var eventManager = EventSystem.GetManager();`

## Receiving Events

To receive Events there needs to be a filter (Assets/Scripts/EventSystem/EventTypes) registrated in the EventManager so every Event, which passes the filter can be distributed:

`eventManager.SubscribeToEvent(EventTypes.UnitSpawned, ExampleMethod);`

The ExampleMethod header needs to look like the following:

`void ExampleMethod(string arg1, object[] arg2)`

The first argument is the sending component or gameobject as a unique path. So if you want to obtain the sender you can call the `Find` Method with `arg1` as parameter.

Because the EventManager is not aware of these Methods, until you register them, the second argument needs to be an object array. So don't forget to cast them accordingly.

## Sending Events

Sending an Event is hard either, just call:

`eventManager.Send(gameObject, EventTypes.UnitSpawned, new object[] { "Test" });`

or

`eventManager.Send(gameObject, EventTypes.UnitSpawned, "Test1", "Test2", "Test3");`
