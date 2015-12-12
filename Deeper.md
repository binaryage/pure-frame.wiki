In this tutorial step, we'll answer more deeply a question we faced previously.  In the process, we'll pull together threads from the last two tutorials. 

Here's the code we need to pose the question:
```clj
(defn greet
  [name]
  [:div  "Hello " name])

(defn greet-family-round    ;; 'round' because () is used
  [member1 member2]
  [:div
    (greet member1)      ;; using () here
    (greet member2)])

(defn greet-family-square   ;; 'square' because [] is used
  [member1 member2]
  [:div
    [greet member1]      ;; using [] here
    [greet member2]])
```

The question is: which variation of `greet-family` (`square vs `round`) should I choose, and why?  

First off, let's acknowledge a few things:

  1. Both components will ultimately produce the same DOM
  2. At this tiny, tutorial scale it really doesn't matter, but at a larger scale, you need to know this stuff. 

Now we get to the answer: in the `square` version each `greet` child will be a separate React component with its own lifecycle.  
  3. The square version is different 


Back when we first looked at this, I said the `[]` version resulted in independent React components. But so what if the DOM is the same?

##  


  

