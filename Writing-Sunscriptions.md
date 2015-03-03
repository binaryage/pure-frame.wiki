> You shouldn't be here.  This page is a WIP.  It also refers to alpha features in v0.2.0

Subscriptions allow data to flow from `app-db` to `reagent components`

```
app-db   --->  subscriptions --> components 
```

Subscriptions allow you to query against the contents of `app-db` and get data.  But the data you get back is reactive - when `app-db` changes the data your subscription changes. 

Components turn data into Hiccup, and subscriptions are how they source that input data.

If `app-db` was a normal database, then we might query it like this:
    `select * from items where status="problem"`



## Building Blocks

```
(defn from    ;; extract-path-from-atom
  [path]
  (comp #(get-in %1 path) deref))
```

```
(def extract-todos (pull [:todos])
(register-sub
   :todos
   (from [:todos]))
```

Create a Signal graph 

```
(register-sub
   :a-key
   [(from :todos) (from :select-key) f] 
   (fn [todos select-key]
      (sort @select-key @todos)))
``` 

```
(register-sub
   :a-key
   (comp #(get-in path %1) deref) 
   (fn [db]
      
```