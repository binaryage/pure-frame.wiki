I recently had a bad moment using re-frame.

I managed to fairly easily create a bug I couldn't see even though I was staring at it.  Once I realsied what I'd done, and the swearing phase was over, I knew I had a design problem with subscriptions.  I kinda knew that before anyway, but suddenly it was pressing.  I stared darkly at my screen for a while, before wandering off to walk my dog to the coffee shop.

A couple of days later, I have a solution -- my poor dog is exhausted. This document describes the problem and the solution.  

This is a call for feedback before we lock in on a re-frame design tweak.  Feedback should go in the associated issue. XXXX link here


## The problems

One of the claims in the current tutorial is that you can create `chained reactions`.  And, indeed, you can, but everything is design a cost/benefit analysis, and there are two "costs" associated with the current flexibility:
  - it is easier than it should be to get wrong (I got it wrong). And when you do, it is one of those bugs that is hard to see. I can just imagine my future self explaining this issues over and over and over again.
  - the current design makes testing harder. We want to be able to test our subscriptions without the async nature of `reactions`.

I was writing the todomvc app. Should have been easy but I was trying to showoff with some chained reactions ... 


Spot the problem?

## A Taxonomy Of Current Subscriptions

These are the kinds of subscriptions, I see: 

1. The simple "get a value"     (> 60% of the time)
```
(defn get-some-path
   [db] 
   (reaction (get-in [:some :path] @db)))
```

2. A get, and some computation:   (> 25% of the time)
```
(defn get-and-compute
   [db] 
   (reaction 
      (let [items   (get-in [:some :path] @db)]
        (sort :some-kw  items))))
```

3: Multiple inputs and some computation   (> 5% of the time)
```
(defn efficient-computation
   [db] 
   (let [items   (reaction (get-in [:some :path] @db))      #reaction #1
         sort-kw  (reaction (get-in [:path :to :kw] @db)]   #reaction #2
      (reaction (sort @some-kw  @items))))                  #reaction #3
```

Most of the time, chain reactions are simply a way to create an efficiency.  We don't want to do a CPU intensive task unless we really need to. 



Subscription handlers were not pure enough.  And it was showing up when testing. 

The programmer was having to wrap 


We want or 
This business of asking everyone to put `reaction` on the inside of their 




(register-sub 
   :something
  [[:some :path]   [:another path]]
 (fn [p1 p2] 
     do something in here using @p1 and @p2 which will be auto-wrapped in a reaction  )


You can optionally supply N  paths  to a subscription


And those paths will be supplied to your handler function as paramters.

But the params that come in, reactions on those paths


It means you get efficiency by default


The ratoms you get will shield you from unnecessary updates