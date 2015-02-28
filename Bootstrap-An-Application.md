To bootstrap a reframe application, you need to:
  1. register handlers (subscription and event)
  2. kickstart reagent   (views)
  3. get the right data into `app-db` which might be a `merge` of:
     3a. Some default values
     3b. Values stored in LocalStorage
     3c. Values obtained via service calls to server

Point 3 is the interesting bit and will be the main focus of this page, but let's work our way through them ...

## Register Handlers 

Generally, there's nothing to do because this happens automatically at (js) script load time, because you declared and registered your handlers like this:

```Clojure
(register-pure-handler           ;; handler will be registered automatically
    :some-id
    (fn [db v]  
         .. do some state change based on db and v)
```


## Kick Start Reagent 

This is also easy. You create a function `main` which does a `reagent/render` of your root component `main-panel`. Something like this:

```Clojure
(defn main-panel
  []
  [:div "Hello DDATWD"])

(defn ^:export main
  []
  (reagent/render [main-panel]
                  (js/document.getElementById "app")))
```

## The Right Data 

The state of any re-frame app is defined by the contents of `app-db`.

Imagine we create a subscription, and use it in our `main-panel`: 

```Clojure
(register-sub
   :name             ;; usage (subscribe [:name])
   (fn  [db]
     (reaction (:name @db)))
     
(defn main-panel 
  []
  (let [name  (subscript :name)]  ;; <--- use the subscription  <---
    (fn []
      [:div "Hello " @name]))))   ;; <--- use the result of the subscription
```

The user will see funny things 
if that `(subscribe [:name])` doesn't deliver good data. So we need there to be good data in `app-db`.

So, we need to work out: 
  1. how do we get that data into `app-db`; and
  2. how do we not get into trouble if that data isn't yet in `app-db`?  For example, the data may have to come from a server and there's latency.

Note: `app-db` initially contains `{}`

### Getting Data Into `app-db`

Only event handlers can change `app-db`. Those are the rules! Even if we want to put in initial values, it has to be by via an event handler. 

An event handler for that purpose:
```
(register-pure-handler
   :initialise-db             ;; usage: (dispatch [:initialise-db])
   (fn 
     [db v]
     {:initialised true       ;; return the new state (a map) of `app-db`
      :display-name "DDATWD"
      :items [1 2 3 4]}))
```

We'll need a `dispatch` `:initialise-db` to get that event handler executed. `main` seems like the natural place: 

```
(defn ^:export main
  []
  (dispatch [:initialise-db])   ;;  <--- this is new 
  (reagent/render [name-panel]
                  (js/document.getElementById "app")))
```

But remember, event handlers execute async. So although there's a `dispatch` within `main`, the handler for `:initialise-db` will not be main until sometime after `main` has finished.

But how long after?  Is there a race condition?  The component `main-panel`(which needs good data) might be rendered by reagent before the `:initialise-db` event handler has main and put the default data into `app-db`. 

We need to not do any rendering until `app-db` is initialised.  

## The Pattern

Okay, that's enough of teasing-out the issues. Let's see a quick micro sketch of the entire pattern. Its quite straight-forward:

```Clojure
(register-sub
   :name             ;; usage (subscribe [:name])
   (fn  [db]
     (reaction (:name @db)))

(defn main-panel                  ;; real content for the user to see 
  []
  (let [name  (subscript :name)]  ;; <--- use the subscription  <---
    (fn []
      [:div "Hello " @name]))))   ;; <--- use the result of the subscription


(defn main-panel 
  []
  (let [name  (subscript :initialised)]  ;; <--- use the subscription  <---
    (fn []
      [:div "Hello " @name]))))   ;; <--- use the result of the subscription
```
