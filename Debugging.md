> *Don't read this yet.  It is a work in progress.  It contains lies.*

This page describes an effective technique for debugging re-frame apps. It proposes a particular combination of tools.

But first, let's be sure we understand the territory ...

## Know The Beast!

re-frame apps are *event driven*.

Event driven apps have this perpetual loop:
   1. your app is in some quiescent state
   2. an event arrives (user presses a button, a websocket gets data, etc)
   3. computation/processing follows, leading to changes in app state, the UI, etc
   4. the app goes back into a quiescent state, patiently waiting for the next event.

When debugging, we are concerned with step 3. 

re-frame's  processing (step 3) happens in a very specific way:
   - a `(dispatch [:event-id ....])` happens  (that's how events are initiated)
   - an `Event Handler` is run (along with middleware), changing the value in `app-db`.
   - one or more `subscriptions` fire (because of 3b)
   - `components` rerender (because of 3c)
  
Every single event processed has the same timeline. This is a delightfully easy environment to understand and debug!

## Observe The Beast

Brett Victor has explained to us the importance of *observability*.  In which case, when we are debugging re-frame, what do we want to observe about the processing of an event? 

When re-frame processes an event, *data values flow  in and out of relatively simple, pure functions*.  Derived data flowing, in a perpetual loop.   So, when we debug, we want to observe:
  - which functions are called
  - what data flowed in and out of them

For a given event you want to observe ... What data was in the event?  What event handler was then called?  What middleware then ran? What state changes did that event handler make?  What subscription handlers were then triggered?  And what new values did they return? And, then, which Reagent components rerendered?  

It's almost as if you'd like to see as Dashboard showing you exactly how those steps played out.  You'd want the ability to "drill into" the details.

You'd inspect the flow to see if any any functions got unexpectedly called (components rerender? Subscriptions fire)?  Or did some function not get called that should have?  Was the data right at each point?

Given our desire to observe functions calls and data, we're in luck. ClojureScript is a lisp and it is readily **traceable**.  

##  How To Trace?

Below we suggest that you use a particular combination of technologies which, working together, write a trace to the console. Sorry, no fancy SVG dashboard.  We said simple, right?

First, we suggest that you use clairvoyant to trace function calls and data flow. We've had a couple of Clairvoyent PRs accepted, and they make it work well for us.  We've also written a specific Clairvoyent tracer tuned for our re-frame needs. XXX name it. 

Second, we'll be using cljs-devtools because it better allows us to inspect traced data. That means you'll need to be using a very fresh version of Chrome. But it is worth it.

Finally, because we want you to easily scan, parse and drill into trace data, we'll be using devtool's `console.group()` and `console.endGroup()`.

## Your browser

To get `clj-devtools` to work you'll have to XXX.

## Actions

Add this to your project.clj
```cls
  :dependencies  [XXXX]
```

Next, we're going to assume that you have structured you app in the [recomended way](https://github.com/Day8/re-frame/tree/master/examples/todomvc/src/todomvc)
You'll need to make changes to `handlers.cljs`, `subs.cljs` and `views.cljs`. These namespaces contain the functions we want to trace. 

1. At the top of each add these requires:
```cljs
```

2. Then, immediately after the `ns` form add:

```
(trace/trace-forms {:tracer trace/default-tracer}
```

3. Finally, put in a closing `)` at the end of the file.

XXX Talk about colours 

XXX Talk about what it looks like

## Production

It would be annoying if the clairvoyant code had to be removed for production.  ... it doesn;t have to be ... 

Do this in your project.clj file:
```clj
    :XXXX
```

That will remove all the tracing from your production code. 

## The result

Load you app, and open the dev-tools console.  Make an event happen (click a button?). Notice the colour coded tracing showing the fucntions being called and the derived data flowing. 

When you 

XXX Point out Debugging Event Handlers  page



