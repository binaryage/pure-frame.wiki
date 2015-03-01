This page describes the pattern which re-frame apps should use when "talking" to to backend services.

For explanation purposes, let's assume there's a server endpoint at the URL  "http://json.endpoint.com/blah"  which will return json.  Our job is to GET data from that endpoint and put the result into `app-db`. 

## Making the request

Some event will typically trigger the need to request data from the server. Let's imagine that trigger is a button click: 
```
(defn request-it-button
   []
   [:div  {:class "button-class"
           :on-click  #(dispatch [:request-it])}
           "I want it, now!"])
```

Notice that the `on-click` handler does a `dispatch` to kickstart the process.  

## The Event Handler

We'll need to register an event handler for that `dispatched` event.

Let's use [cljs-ajax](https://github.com/JulianBirch/cljs-ajax) as the HTTP workhorse.

We want the handler to:
  1. Initiate the HTTP GET
  2. Update some flag in `app-db` which will trigger a modal "Loading ..." message to show in the UI.

```
(ns my.app.handlers
   (:require [ajax.core :refer [GET POST]]
             [re-frame.core :refer [register-pure-handler]))

(register-pure-handler
  :request-it             ;; <-- the button dispatched this id
  (fn
    [db _]
   
    ;; kick off the GET, making sure to supply handler for success and failure
    (ajax.core/GET
      "http://json.endpoint.com/blah"
      {:handler       #(dispatch [:process-response %1])   ;; do a further dispatch !!
       :error-handler #(dispatch [:bad-response %1])})     ;; do a further dispatch !!
      
     ;; update a flag in `app-db` ... presumably to trigger UI changes
     (assoc db :loading? true)))    ;; pure handlers must return a db
```

Notice that the GET callbacks issue a further `dispatch`.

Such callbacks should not attempt to close over `db` because, by the time these callbacks happen, the value in `app-db` may have changed.  Whereas, if they `dispatch`, then the event handlers looking after their dispatch will be given the latest copy of the db.

### The Handler For A Successful GET 


```
(register-pure-handler            ;; when the GET succeeds 
  :process-response               ;; the GET callback dispatched this event  
  (fn
    [db [_ response]]             ;; extract the response from the event vector
    (-> db
        (assoc :loading? false)   ;; take away that modal 
        (assoc :data (js->cljs response))))    ;; fairly lame processing
```

A normal handler would have more complex processing of the response. But this is just sketching, so we've left is easy.

There'd also need to be a handler for the `:bad-response` too.  Left as an exercise.
