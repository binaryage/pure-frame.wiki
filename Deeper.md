In this tutorial step, we're going to answer a question.  

This question was posed in an earlier step - but at the time we didn't quite know enough to fully answer it, so I faked left, stepped right, spoke authoritatively and waved my hands. Would have got away with too, except for those pesky kids.  But now is the reckoning.

Here's the background code:
```clj
(defn greet
  [name]
  [:div  "Hello " name])

(defn greet-family-round    ;; 'round' because () is used
  [member1 member2]
  [:div
    (greet member1)      ;; notice: using () here
    (greet member2)])

(defn greet-family-square   ;; 'square' because [] is used
  [member1 member2]
  [:div
    [greet member1]      ;; notice: using [] here
    [greet member2]])
```

The question is: which variation of `greet-family` (`square vs `round`) should I choose, and why?  

First off, let's acknowledge a few things:

  1. Both variations will ultimately produce the same DOM
  2. At this tiny, tutorial scale it really doesn't matter, but at a larger scale, you need to know the difference. 

Now we get to the answer: in the `square` version each `greet` child will be a separate React component with its own lifecycle.  
  3. The square version is different 


Back when we first looked at this, I said the `[]` version resulted in independent React components. But so what if the DOM is the same?

##  


  

