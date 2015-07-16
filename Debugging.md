> *Don't read this yet.  It is a work in progress.  It contains lies.*

This page describes a simple but effective technique for debugging re-frame apps. It explains the right mindset and proposes some tools.  It also explains how to become an exalted speaker at the next StrangeLoop conference.

## Know The Beast!

re-frame apps are *event driven*.

So debugging a re-frame app means debugging this loop: 
   - your app is in some quiescent state
   - an event arrives (user presses a button, a websocket gets data, etc)
   - computation/processing follows, leading to changes in app state, the UI, etc
   - the app goes back into a quiescent state, patiently waiting for the next event. 

## The re-frame Beast

re-frame has a particular timeline and structure for each iteration of this event loop: 
  1. your app is in some quiescent state, waiting patiently for an event
  2. a `dispatch` happens  (that's how events are initiated in re-frame)
  3. an `Event Handler` is run, along with <s>outsideware</s> middleware. This will change the value in `app-db`.
  4. one or more `subscriptions` fire (because of the changes to `app-db`)
  5. `components` rerender (because their subscriptions fired)
  6. Goto 1

All very orderly!

Every event, the same timeline. Every event we are debugging, the same steps in the same order (with small variations).

Typically, you'll be debugging your app one iteration at the time.  You'll be clicking on that button, and trying to make the right thing happen - the right state changes, or the right subscription value or the right rendering.  Then tweaking your code.  And then clicking on that same button again, perhaps after hitting the undo button, to return to begin from an known state. 

## Observe The Beast

Brett Victor has compellingly made the case for *observability*.

Good. So what can we learn from that?  In the case of re-frame, when we are debugging a single iteration of the event loop, what would observability look like (Bang! Stack full. Damn.)?

What do we want to see about the timeline?  What would help us to debug?

In re-frame, *data values flow in a loop*, in and out of relatively simple, pure functions. So we'll want to be observing:
  - which functions are called
  - what data flowed in and out of them. 

Luckily for us, ClojureScript is a lisp and it is readily **traceable**.  We'll be using a library called clairvoyant to log of what functions where called, what parameter values were supplied and what value returned. Details below. 

In addition, we'll be using a library called cljs-devtools so the values logged are not just  that can be hierarchically inspected.  Luckily for us ClojureScript has clj-devtools. You'll need to be running Chrome and do the necessary tweaks. 
   - we don't want to be drowned in data. So we'll need to be using the power of `console.group` and `clj-devtools`
   - we want colours. We want to stimulate and harness our over-sized visual cortex by adding some helpful colour coding. 

## Tweak By Tweak

And the nature of debugging is that we repeat doing something until we get it right. Try after try. Tweaking the code, trying again. 


## Tell Me How

We'll be using a combination of technology. 

For a start, we'll use Chrome because the console API allows for logs to be presented in *groups*. See here:  https://developer.chrome.com/devtools/docs/console-api

We're can use `console.group()`  and `console.groupEnd()` to create a 

Tthere's already a damn fine library to do the tracing:  clairvoyant. 

Wouldn't it be nice to observe this flow?  What data flowed into and out of the functions in the timeline? What changes to values did the event handler make?  What value did the subscription deliver when it fired?  To see that some Reagent component rerender expectedly? Why? Etc.

We are about to explore something effective, simple but not very beautiful. It does get the job, but your path to a StrangeLoop presentation is to make it be something that Brett Victor would approve of :-) Good luck with that. Tell us about it, and we'll update the Wiki. 

## Debugging It 

Invariably, when you are coding and debugging, you are looking at a specific event. 

You wonder:  when I press this button, does the right thing happen? Does application state change correctly? Is the UI correctly rerendered afterwards? Etc. 



So when you are debugging, the 
The debug process starts off with your app in a "quiet" state. Nothing is happening. It is event driven, right. 

re-frame 

This cycle happens:

An event is dispatched
An event gets handled (which changes app-db)
Subscriptions fire (because app-db changed)
components rerender (because their subscriptions update)
At that point, the app pauses, waiting for the next event (user interaction, I/O, etc). Generally, this is the point at which you, the programmer, want to check that everything has just happened correctly.

At the moment, using debug middleware helps a bit with observing steps 1 and 2.

As well, I tend to wrap my entire handlers.cljs, subs.cljs and views.cljs in clairvoyant.

I put this immediately under the ns form:

(trace/trace-forms {:tracer trace/default-tracer}
and then I put a balancing ) at the end of the file.

When you do that, you can look in the devtools console to see the 4 steps of the cycle described above. You can see what subscriptions are firing, and which components are rendering (providing you put names on the various anonymous functions)

It is really quite neat. Unfortunately, it is also a bit crap ... because the default output from clairvoyant is not ideal. I wished it showed data via inspect in shodan. And the way it shows the hiccup output from components is terrible because there are functions in the hiccup and that produces MASSIVE amounts of meaningless javascript code. Detection and suppression of functions needs to happen.

Plus, I want a way to remove all the clairvoyant code when I compile for production. Without having to remove the wrapping. I want all trace of clairvoyant to disappear when goog.DEBUG is false.

If we can write a better tracer for clairvoyant then the debug story will be a nice one.

I guess I'm saying that I'm keen on a devtools console based solution, rather than something based on goog.logger. console gives a hierarchical display (via grouping) plus I'd like to eventually see all output for subscriptions show up with a light green background. trace for Components are faint yellow. Event handlers get light blue. It is possible

Anyone up for writing a few better clairvoyant tracers, one for each of handlers, subs and components?

(trace/trace-forms {:tracer re-frame-handlers-tracer}   ;; Ohh, custom tracer!!
To put all this another way ... I'd like to approach debugging as a data visualisation problem. How can clairvoyant-like trace data from steps 1 to 4 be displayed to me, so that I can easily assimilate and process the information. That's why I was talking about slightly different background colours for each of the 4 steps. Small things that help me to process the information. I want high level information, and then the ability to drill down into it (via console's hierarchical display).