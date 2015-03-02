>  This page is a work in progress.  Don't bother reading it. 

To develop a Re-frame app, you write pure functions (99% of the time).

Re-frame provides a framework which allows derived data flow in a two stage loop ... blah, blah, blah.  But all you need to do is write pure functions which plug into the blah, blah.

You'll write these pure functions:
  - reagent components - turn data into hiccup (HTML)
  - event handlers  - produce new app state, in response to an event  (control layer)
  - subscription handlers - query state, provide a value which so a 

There is one other piece - `app-db` itself.  But you can't "test" data as such.  It just is. All you can do is to test 


framework into which these pure functions are plugged. 

With re-frame, your app is built from pure functions.

Re-frame will wire together the 



That means:
   - check that your `app-db` is always in a correct state.  We want correctly structured data please. 
   - check that your 

So the testing process involves Testing a re-frame app 