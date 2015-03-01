This Page Is Unfinished

This page describes the pattern which re-frame apps should use when "talking" to to backend services. 

For explanation purposes, let's assume there's a server endpoint at the URL  "http://endpoint.com/blah"  which will return json.  Our job is to GET data from that endpoint and put the result into `app-db`. 

## Making the request

Some event will typically trigger the need to request data from the server. Let's imagine it was a button push:

```
button code here
```

The `on-click` handler does a `dispatch`.  A handler will then do the rest.

## The Event Handler

with server.  That event will trigger a `dispatch`.  
The key part of the pattern are:
  1.  The HTTP call should be in a handler
  2.  The on-success and on-error should dispatch
  3.  The handlers for these on-error and on-dispatch should process the resonses and 

The Handler
```
(register-pure-handler            ;; when the GET succeeds 
  :process-service-1-response    
  (fn
    [db [_ response]]
    (-> db
        (assoc :service1-answered? true)      ;; set flag saying we got it
        (assoc :service1-data response))))    ;; fairly lame processing

(register-pure-handler
  :load-from-service-1
  (fn
    [db _]
    (ajax.core/GET
      "/some/url"
      {:handler       #(dispatch [:process-service-1-response %1])
       :error-handler #(dispatch [:bad-response %1])})
     db))    ;; pure handlers must return a db (unchanged in this case)
```

Remember:  the handlers for the ajax call must dispatch.  