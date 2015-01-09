### Components

In reagent, the fundamental building block is a `component`.

Your reagent app will typically have many `components` - say, more than 5, but less than 100. The overall UI of a reagent app is the stictched-together-output from many `components`, each contributing part of the overall HTML, typically in a hierarchical (parent/child) arrangement.

This document describes how to create `components`, and how to avoid a few rookie mistakes.

### This Is Not An Intro

Although basic ideas are discussed, this document isn't an introductory tutorial. You should read it *after* you have already digested [the intro course.](http://reagent-project.github.io/)

This document is useful because it teases out some useful distinctions once you already (appear to) know the basics. It should save you some annoying paper cuts.

### Contains Lies And Distortions

In this document, I care more about providing a useful mental model than bogging down with the full truth. Some white lies and distortions follow.

### The Core Of A Component

At the core of any `component` is a `render` function.  It's the backbone, mandatory part of a component.

In fact, as you'll soon see, `components` often collapse down to be nothing more than just a `render` function.

A `render` function turns data into HTML.  The data is supplied via the function parameters, and the HTML is the function's return value.

Data in, HTML out. 

Much of the time, a `render function` will be a `pure function`. If you pass the same data into a `render function`, then it should return the same HTML.

**Asside**: ultimately, the surounding reagent/React framework will cause non-pure side-effects because the returned HTML will be spliced into the DOM (mutatiing global state!), but here, for the moment, all we care about is the pureness of the `render` function itself)

### The Three Ways

There's three ways to create a `component`. Ordered by increasing complexity, they are:
   1. **via a simple renderer function** - data in as parameters, and it returns HTML.
   2. **via a function which returns the renderer function** - the returned function is the render function.
   3. **via a map of functions, one of which is the renderer** one of the functions is the render fucntions and the rest are `React lifecycle` methods which allow for some more advanced interventions.

In all three cases, a `render function` is provided -- that's the backbone. The three creation methods differ only in terms of what "surrounds" the `renderer`. 

### Form-1: Simple Function

In the simplest case, a `component` collapses down to *only* be  a `render` function with nothing further "surrounding" it.

Although a simple approach, in my experience, you'll probably use this form of `component` about 40% of the time, perhaps more.  Simple and useful.

You just write a regualar clojurescript function which takes data as parameters and produces HTML.
```cljs
(defn simple-component
   [name]             ;; data coming in is a string
   [:div "Hello"  name])       ;; the body of the function is hiccup (HTML)
```

Until now, I've talked about `render functions` returning HTML.  That isn't strictly speakingly true, of course, as you've seen for the intro tutorial.  Instead, renderers actually return clojurescript data structures in `hiccup` format.

`hiccup` format uses vectors to represent HTML elements, and maps to represent an element's attributes.

So this clojurescript datastructure: 
```cljs
[:div {:style {:background "blue"}} "hello" " there"]    ;; leading space before 'there'
```
is simply a clojurescript vector, containing a keyword, map and two strings. But when interpreted as `hiccup` this data structure will produce the HTML: 
```
<div style="background:blue;">hello there</div>
```

To understand more about hiccup see [this Wiki.](https://github.com/weavejester/hiccup/wiki)

**Rookie mistake**

At some point, you'll probably try to return sibling HTML elements in a normal cljs vector:

```cljs
(defn simple-wrong-component
   [name]              
   [[:div "Hello"] [:div name]])     ;; a vec of 2 [:div] is not not valid hiccup
```
You'll have to correct this mistake by wrapping the two siblings in a parent [:div]: 

```cljs
(defn simple-right-component
   [name]              
   [:div 
     [:div "Hello"] 
     [:div name]])     ;; [:div] containing two nested [:divs]
```

### Form-2:  Functions Returning A Function

Now, let's take one step up in complexity.  Sometimes, a component requires:
  - some setup; or
  - some local state; and of course
  - a renderer

The first two are optional, the last is not.

In such cases, components are written as an `outer` function which returns an `inner`, annonomus render function that closes over some state in the `outer` function. Like this example, taken from the tutorial:

```cljs
(defn timer-component []
  (let [seconds-elapsed (reagent/atom 0)]     ;; setup, and local storage
    (fn []        ;; inner, render function is returned
      (js/setTimeout #(swap! seconds-elapsed inc) 1000)
      [:div
       "Seconds Elapsed: " @seconds-elapsed])))
```

`timer-component` is the outer function, and it returns an inner, annonomus render function which closes over the initialised, local state `seconds-elapsed`.

In my experience, you'll probably use this form of `component` about 60% of the time. 

Let's be really clear what is going on here:
  - `timer-component` is **called once** to create a component (and create its initial state).
  - the render fucntion it returns will potentially be called **many, many times**. In fact, it will be called each time reagent detects a possible difference in `component` inputs.

**Rookie mistake**

When starting out, everone makes this mistake with Form-2 components with parameters: they forget to repeat the parmeters in the inner, annonomus render fucntion. 

In the example above, the component takes no parameters, but that is not typical. Normally components take parameters and, when they do, *be sure to repeat* them at both levels of function: outer and inner-renderer.

```cljs
(defn outer [a b c]
    ....
    (fn [a b c]        ;; <--- forgetting to do this is a rookie mistake
      [:div
       (str a b c)]))
```

So the rookie mistake is to forget to put in the `[a b c]` parameters on the inner render function. 

Remember, that outer fucntion is only called once.  So its parameters only hold the initial set of parameter values. The renderer on the other hand, is called many times, and unless you repreat the parameters it will close over those in the outer fucntion. As a result, the component stubornly shows original state only which can be baffling.

### Form-3: Component With Life Cycle Methods

Now we go up another step in complexity again, and look at Form-3 `components`.

In my experience, you'll probably use Form-3 `components` less than 1% of the time, perhaps only when you want to use a js library like D3 or introduce some hand-crafted optimisations?  While you'll ignore Form-3 components most of the time, when you do need them, you need them bad. So don't dismiss them. 

While the critical part of a component is its render fucntion, sometimes we need to perform actions at various critical moments in a component's lifetime, like when it is first created, or when its about to be destroyed (removed from the DOM), etc.

Form-2 components allowed us to do setup when a component is first created, but the Form-3 approach provides even more advanced control.

With Form-3 components you can nominate `lifecycle methods`. reagent provides a very thin layer over React's own lifecycle methods. So, before going on, read [all about React's lifecycle methods here.](http://facebook.github.io/react/docs/component-specs.html#lifecycle-methods)

A Form-3 component looks like this:
```cljs
(defn my-component
  [x y z]  
  (let [some (local but shared state)      ;;   <--- closed over by all lifecycle fns
        can  (go here)]   
     (reagent/create-class                 ;; <--- give it a map 
       {:component-did-mount               ;; the name of a lifecycle function
        #(println "component-did-mount")   ;; your implementation
         
        :component-will-mount              ;; the name of a lifecycle function
        #(println "component-will-mount")  ;; your implementation
      
      ;; other lifecycle funcs can go in here
      
     :component-function    ;; this is the ':render' function -- must use this odd name
      (fn [x y z]           ;; remember to repeat parameters here just like Form-2 
         [:div (str x " " y " " z)]))}))

(reagent/render-component 
    [my-component 1 2 3]         ;; pass in x y z
    (.-body js/document))
```




