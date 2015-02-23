
Sketch #1:
```
(def-hander 
   wrappers: [ (make-pure)  (db-as [) undoable  (db-root [:blah]) (post-validate validate-fn)]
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

   [ (make-pure)  (db-as [) undoable  (db-root [:blah]) (post-validate validate-fn)]
   [db 

```

Goals:
1.  For the common use cases (pure, undoable) we want a minimum of ceremony
1.  Make wrappers composable. Use the middlewear model. 
2.  Provide a macro to handle the general case, but let someone create their own.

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


