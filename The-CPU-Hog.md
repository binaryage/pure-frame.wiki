## The Problem

When a handler hogs the CPU, it will freeze the UI - browsers
only give us one thread of execution.

But we can't have a frozen UI. We might need to:
  - be showing progress updates (done x%), or
  - handle the user's clicked on the "Cancel' button, and stop the long running process. 

Either way, we must have GUI repaints
appearing, and be handling events like "Cancel" pressed. 

So, long running handlers must somehow hand control
back for UI processing every so often, while still continuing on with their
computation.

Luckily, re-frame has a solution.

## The Solution

__First__, you must organise for your handler to break up the work
into chunks.  

In a perfect world, each chunk would take something like
16ms or 20ms (60 fps). If you go longer, 50ms, 100ms, its no train smash, but UI
responsiveness will suffer.

__Second__, after each chunk of work is done, a handler should not continue on to the next, but instead re-dispatch to itself and include event data which:

1. says the work is not finished; and
2. supplies the work completed so far; and
3. says what chunk to do next. 

Remember this dispatch will be handled asynchronously. It is put on the conveyor belt, and not actioned straight away. 

**In between handling each `dispatch`, re-frame hands back
control to the GUI thread**, so it can render any pending updates,
before then continuing on to handle
the next dispatched event, which in our case would be the next chunk of work.

When the next dispatch is handled, a next chunk will be done, and another
`dispatch` will happen. And so on. `dispatch` after `dispatch`. Chunk 
after chunk.  

As we go, the handler might be updating some value in `app-db` which indicates 
progress, and it would be this that was shown in the UI.

At a certain point, when all the work is done, the handler will likely put the
fruits of its computational labour into `app-db` and clear any flags which might, for example,
cause a modal dialog to be displayed showing progress.  And the process would then be done.

This arrangement is flexible.  

If a cancel button is clicked, it might
`(dispatch [:cancel-it])` and the handler for this event could tweak the `app-db`
by adding abandonment-required flags. When a chunk-processing-handler
next begins, it will check for these abandonment-required flags, and,
if found, will stop the CPU intensive process (and clear the abandonment flags).  
When the abandonment-flags
are set, the GUI could show "Abandoning process ..." and thus appear responsive 
to the user's click.


## Further Notes

This trouble is completely unnecessary if the long running task involves I/O because the browser will handle I/O in another thread and give the UI plenty of look in. 

You only need to go to this trouble if it is your code which is hogging the CPU.  


## The Middle Ground 

Sometimes, you have a process which takes, say, 5 seconds.  

And chunking is just too much effort.  You lazily decide to leave the UI unresponsive for that period of time.  Except, you aren’t totally lazy.  You want the user to see action when they click the button, and you want the UI to respond by show “Doing X” in a modal popup thing. 

At this point you still have a small problem to solve. You want the GUI to show your modal message
before you then hog the CPU for 5 seconds. 

Updating the GUI means altering `app-db`.  Remember, the UI is a function of the data in `app-db`. Only changes to `app-db` cause UI changes.

You might be tempted to do this: 

```
(defn my-handler
   [db event-v]
   (assoc  db  :processing-X true)    ;; update state, so the components render a modal 
   (do-long-process-x)))              ;; hog the CPU
```

But that is hopeless, right?  You update `db` but then continuing hogging the thread.  No chance for any UI updates. You own the thread.

Aggh, you think.  I know what to do! 


```
(defn my-handler
   [db event-v]
   (assoc  db  :processing-X true)     ;; update state, so the components render a modal 
   (dispatch  [:do-process-x])))       ;; actually do the processing in another handler

(register 
   :do-process-x
   (fn [db _]
      (do-long-process-x)))
```

So close.  But it still won’t work. 

That dispatch won’t give the UI quite enough chance to update. You see, the `app-db` changes won't be handled for 16ms (in the next annimationFrame).  So any attempt to yield to the UI before starting to hog the thread won't actually cause a UI change. 

When you are only going to give the UI one chance to update (not a repeated chance every 20ms), then you had better be sure it has fully synced the UI. 

Put meta data on the event to force the UI update:

```
(defn my-handler
   [db event-v]
   (assoc  db  :processing-X true)     ;; update state, so the components render a modal 
   (dispatch ^:flush-dom  [:do-process-x])))       ;; actually do the processing in another handler

```

Notice the `^:flush-dom` on the dispatch.  Use that when you want the UI fully updated before the dispatch is handled. 
