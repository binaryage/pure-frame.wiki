> *Don't read this yet.  It is a work in progress.  It contains lies.*

This page describes an effective technique for debugging re-frame apps. It proposes a particular combination of tools. At the end you will be a better dominos player.

But first, let's be sure we understand the territory ...

## Know The Beast!

re-frame apps are *event driven*.

Event driven apps have this core, perpetual loop:
   1. your app is in some quiescent state
   2. an event arrives (user presses a button, a websocket gets data, etc)
   3. computation/processing follows as the event is handled, leading to changes in app state, the UI, etc
   4. the app goes back into a quiescent state, patiently waiting for the next event.

When debugging an event drive system, we are concerned with step 3. 

With re-frame, that 3rd step happens in a very specific way:

   A. a `(dispatch [:event-id ....])` happens  (that's how events are initiated)
   B. an `Event Handler` is run (along with middleware), changing the value in `app-db`.
   C. one or more `subscriptions` fire (because of 3b)
   D. `components` rerender (because of 3c)
  
The processing of every single event has that same timeline.  

It is like a **four domino sequence**: an event arrives and Bang, Bang, Bang, one domino triggers the next. A delightfully regular environment to understand and debug!

## Observe The Beast

Brett Victor has explained to us the importance of **observability**.  In which case, when we are debugging re-frame, what do we want to observe about this event processing?

re-frame's four domino process involves *data values flowing in and out of relatively simple, pure functions*.  Derived data flowing. So, to debug we want to observe:
  - which functions are called
  - what data flowed in and out of them

Functions and data:  What data was in the event?  What event handler was then called?  What middleware then ran? What state changes did that event handler cause?  What subscription handlers were then triggered?  What new values did they then return? And which Reagent components then rerendered? What hiccup did they return?  It's all just functions processing data.

So how do we observe functions and data?  Well, as luck would have it, ClojureScript is a lisp and it is readily **traceable**.  

It's almost as if you'd like to see as Dashboard showing you exactly how those steps played out. And you'd sometimes want to deepen your observation by  "drilling into" the details.

Imagine you had a dashboard, which showed domino functions in  dashboard to see if any functions got unexpectedly called. Perhaps a component rerendered and that wasn't expected?  Cause perhaps by a reactive subscription?  Or did some function not get called that should have?  Was the data right at each point?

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

XXX make sure you name your annonomus functions

XXX talk about [:pre ]

XXX beware very large props (parameters)  ... will cause Chrome to use a lot of memory in devtools. 

