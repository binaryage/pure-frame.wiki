> *Don't read this yet.  It is a work in progress.  It contains lies.*

This page describes a simple and effective technique for debugging re-frame apps. 

It proposes both a useful paradigm and a particular combination of tools.  It also explains how to become an exalted speaker at the next StrangeLoop conference.

Let's talk first about the useful paradigm ...

## Know The Beast!

re-frame apps are *event driven*.

Debugging an event driven app means debugging this perpetual loop:
   1. your app is in some quiescent state
   2. an event arrives (user presses a button, a websocket gets data, etc)
   3. computation/processing follows, leading to changes in app state, the UI, etc
   4. the app goes back into a quiescent state, patiently waiting for the next event.

re-frame is concerned with step 3. And the processing happens in a very particular way:
  3a. a `dispatch` happens  (that's how events are initiated in re-frame)
  3b. an `Event Handler` is run (along with middleware), changing the value in `app-db`.
  3c. one or more `subscriptions` fire (because of 3b)
  3d. `components` rerender (because of 3c)
  
Every event, the same timeline. Every event the same steps in the same order (with small variations). 
 
This is a very orderly environment to understand and debug!

## How We Debug

When we debug, we tend to work away at something until we get it right. One experiment after another, tweaking the code, until it works as expected. 

So, we're often debugging our apps one event at a time.  You'll be clicking on that button, looking to see if the right thing happened, and then then tweaking your code based on what you observe, until it works.  To test your tweak, you'll likely be hitting undo to return to the previous state, and then clicking that button again.

So, we tend to write code and debug it event by event, iteration by iteration.  How can we support this process?

## Observe The Beast

Brett Victor has explained to us the importance of *observability*.  In which case, when we are debugging re-frame one event at a time, what do we want to observe? 

When re-frame handles an event, *data values flow  in and out of relatively simple, pure functions*.  Derived data flowing, in a perpetual loop.   When we debug, we want to observe:
  - which functions are called
  - what data flowed in and out of them

For a given event ... What data was in the event?  What event handler was called?  What state changes did that event handler make? Subsequently, what subscription handlers were triggered by this state change?  And what new values did they return? And, then, which Reagent components rerendered?  Anything unexpected happen?  Or not happen?

Given our desire to observe functions calls and data, we're in luck. ClojureScript is a lisp and it is readily **traceable**.  

## Fine. What Tech Do I Use?

We suggest using a combination of technologies but the end result will be stuff getting written to the devtools console. We said simple but effective, right?

First, we'll be using clairvoyant to trace function calls and data. 

Second, we'll be using cljs-devtools because we want to inspect the data traced by clairvoyant. That, in turn, means you'll need to be using a very fresh version of Chrome. But it is worth it.

Finally, because we don't want you drowned in trace data, we'll be using devtool's `console.group()` and `console.endGroup()` to create a hierarchical trace. One that is easy to scan, navigate and drill in to.

## Your browser

To get `clj-devtools` to work you will have to 

## Actions

Add this to your project.clj
```cls
  :dependencies  [XXXX]
```

Next, we're going to assume that you have structured you app in the [recomended way](https://github.com/Day8/re-frame/tree/master/examples/todomvc/src/todomvc)
Now we need to make changes to `handlers.cljs`, `subs.cljs` and `views.cljs`. These namespaces contain the functions we want to trace. 

At the top of each add these requires:
```cljs
```

Than, immediately under the ns form add:

```
(trace/trace-forms {:tracer trace/default-tracer}
```

and then I put a balancing ) at the end of the file.



It is really quite neat. Unfortunately, it is also a bit crap ... because the default output from clairvoyant is not ideal. I wished it showed data via inspect in shodan. And the way it shows the hiccup output from components is terrible because there are functions in the hiccup and that produces MASSIVE amounts of meaningless javascript code. Detection and suppression of functions needs to happen.

## Production

It would be annoying if the clairvoyant code had to be removed for production.  ... it doesn;t have to be ... 

Do this in your project.clj file:
```clj
    :XXXX
```

That will remove all the tracing from your production code. 

## The result

Load you app, and open the dev-tools console.  Make an event happen (click a button?). Notice the colour coded appearing showing the fucntions being called and the derived data flowing. 




