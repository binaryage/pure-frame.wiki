When a handler hogs the CPU, nothing else can happen. The UI will be frozen. There would be
no processing of any on-success HTTP POST handlers, etc, etc. Nothing. 

Browsers only give us one thread of
execution and that CPU-hogging handler has it all, and it isn't giving it up.

And a frozen UI is a problem.  GUI repaints are not happening. And user interactions are not
being processed.

How are we to show progress updates ("Hey, X% completed")?  Or how can we handle the
user clicking on that "Cancel" button trying to stop this long running process?

We need a means by which long running handlers can hand control
back for "other" processing every so often, while still continuing on with their
computation.

Luckily, re-frame has a solution.

## The Solution

__First__, you must organise for your handler to break up all that CPU work into chunks.  

In a perfect world, each chunk would take something like
16ms (approx 60 fps). If you go longer, say 50ms or 100ms, it is no train smash, but UI
responsiveness will suffer.

__Second__, after a handler completes a chunk of work, it should not continue on to the next. Instead it should re-dispatch to itself, including event data which:

1. says the work is not finished; and
2. supplies the work completed so far; and
3. says what chunk to do next. 

Remember this `dispatch` will be handled asynchronously. It is put on the conveyor belt, and not actioned straight away. 

Why does this work?  **After handling each event, re-frame hands back
control to the UI thread**, so it can render any pending updates,
before then continuing on to handle
the next dispatched event, which in our case would be the next chunk of work.

When the next dispatch is handled, a next chunk will be done, and then another
`dispatch` will happen. And so on. `dispatch` after `dispatch`. Chunk 
after chunk. In 20ms increments.

As we go, the handler might be updating some value in `app-db` which indicates 
progress, and it would be this state that was shown in the UI.

At a certain point, when all the work is done, the handler will likely put the
fruits of its computational labour into `app-db` and clear any flags which might, for example,
cause a modal dialog to be showing progress.  And the process would then be done.

This pattern is flexible.  

If a cancel button is clicked, it might
`(dispatch [:cancel-it])` and the handler for this event could tweak the `app-db`
by adding abandonment-required flags. When a chunk-processing-handler
next begins, it will check for these abandonment-required flags, and,
if found, will stop the CPU intensive process (and clear the abandonment flags).  
When the abandonment-flags
are set, the GUI could show "Abandoning process ..." and thus appear responsive 
to the user's click.


## Further Notes

This trouble is completely unnecessary if the long running task involves I/O (GET, POST ?) because the browser will handle I/O in another thread and give UI activities plenty of look in. 

You only need to go to this trouble if it is your code which is hogging the CPU.  

## The Middle Ground 

Sometimes, you have a process which takes, say, 5 seconds.  

And chunking is just too much effort.  You lazily decide to leave the UI unresponsive for that period of time.  Except, you aren’t totally lazy.  You want the user to see action when they click the button, and you want the UI to respond by show “Doing X for you” in a modal popup thing. 

At this point you still have a small problem to solve. You want the GUI to show your modal message
before you then hog the CPU for 5 seconds. 

Updating the GUI means altering `app-db`.  Remember, the UI is a function of the data in `app-db`. Only changes to `app-db` cause UI changes.

You might be tempted to do this: 

```
(defn my-handler
   [db event-v]
   (assoc  db  :processing-X  true)   ;; update state, so reagent components render a modal 
   (do-long-process-x)))              ;; hog the CPU
```

But that is hopeless, right?  You update `db` but then continuing hogging the thread.  No chance for any UI updates. You own the thread right through.

Ahhh, you think.  I know what to do! 

```
(defn my-handler
   [db event-v]
   (assoc  db  :processing-X true)     ;; update state, so the components render a modal 
   (dispatch  [:do-process-x])))       ;; do processing slightly later, give thread to UI

(register 
   :do-process-x
   (fn [db _]
      (do-long-process-x)))
```

So close.  But it still won’t work. 

That `(dispatch  [:do-process-x])` will indeed give back control to the UI. BUT because of the way reagent works that that prior `assoc` on `db` won't trigger DOm updates until the next animation frame which is 16ms away.  

So we might be yielding the thread, but for 16ms there won't appear to be anythign to so.  And by then your CPU hogging code will be in full swing for the next 5 seconds. 

When you are only going to give the UI **one chance to update** (not a repeated chances every Xms), then you had better be sure the DOM is fully synced. 

To do this you put meta data on the event: 

```
(defn my-handler
   [db event-v]
   (assoc  db  :processing-X true)     ;; update state, so the components render a modal 
   (dispatch ^:flush-dom  [:do-process-x])))    ;; actually do the processing in another handler

```

Notice the `^:flush-dom` on the dispatch.  Use that when you want the UI fully updated before the dispatch is handled. 

You will only need to do this when you:

1. Want the DOM to be fully updated
2. Because you are going to hog the CPU for a while and not give it back.

If you chunk you don't have to do this, because you are repeatedly handing back control to the UI. 

