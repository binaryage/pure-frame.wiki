
Sketch #1:
```
(def-hander 
   wrappers: [ (make-pure)  (db-as [:some :path]) undoable  (post-validate validate-fn)]
   [db v]
   (forms-for-the-handler-here))
```

Sketch #2:
```
(def-hander 
   :pure      true
   :undoable  true
   :db-root   [:some :path :into :app-db]
   :after     (pure-validation my-validation-fn)
   [db v]
   (body)
```

Goals/Thoughts:
1.  For the common use cases (pure, undoable) we want a minimum of ceremony
1.  Make wrappers composable. Use the middleware model. 
1.  Wrappers will need to be ordered. Does ring enforce middleware ordering?
2.  Provide a macro to handle the general case, but let anyone create their own from standard wrappers?

```
(defn undo
   [next-handler] 
   ))
```

```
(defn make-pure
   [next-handler] 
   ))
```


