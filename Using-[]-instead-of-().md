This is a quick tutorial around the use of `()` and  `[]` in Reagent renderers.

## Why?

Reagent is a terrific library.  You get going fast and everything just kinda works. 

But sooner or later, you'll need to understand how the magic happens. This tutorial lifts the covers on an area that often puzzles beginners. 

## Components

In the earlier tutorial [[Creating Reagent Components]] , we saw that the centerpiece of a Reagent/React component is a **renderer** function. Optionally, there might be other lifecycle functions, but a renderer function is central and mandatory.

We also saw that Reagent render functions turn data into hiccup:   `data -> hiccup`

They take data as parameters, and they return ClojureScript data structures in hiccup format.

## Super Simple

Here's an example Component:
```clj
(defn greet
  [name]
  [:div  "Hello " name])
```

No, wait, what? That's not a Component, that's a function!

Yes, indeed it is. Right there we have the nub of the issue. 

It is only when this `greet` function is **used** in a particular way, that it becomes a Reagent Component. Unless you are paying attention, you might not even realise when that magic is happening and not happening. 

Right. So given **use** is king, let's look at that now ...

## Using Greet

If you **use** `greet` in a function call via `()`, it returns a vector with 3 elements: 
```cljs
(greet "You")

;; => [:div  "Hello " "You"]   ;; a vector of a keyword and two strings
```

Simply calling a function does not make a Reagent Component. 

How about we call `greet` in another function: 
```clj
(defn greet-family-1
  [member1 member2 member3]
  [:div
    (greet member1)    ;; return value put into the vector
    (greet member2)    ;; and again 
    (greet member3)])  ;; and again
```

`greet-family-1` will returns a 4 element vector. 

So, what will the following call return?
```cljs
(greet-family-1 "Mum" "Dad" "Aunt Edith")
```

Answer: a four element vector. First element is the keyword `:div` and the next 3 are vectors (all returned by calls to `greet`).
```cljs
 [:div
    [:div  "Hello " "Mum"]          ;; the return value of greet put in here
    [:div  "Hello " "Dad"]          ;; and again 
    [:div  "Hello " "Aunt Edith"]]  ;; and again
```
Because `(greet "Mum")` returns the vector `[:div  "Hello " "Mum"]`, that's the 2nd element in the vector.

We can drive that point home with this re-write: 
```clj
(defn greet-family-1b       ;; a re-write of greet-family-1
  [& members]
  (into [:div] (map greet members)))
```

With 3 parameters, the two versions will produce the same data structure:
```clj
(= (greet-family-1  "Mum" "Dad" "Aunt Edith") 
   (greet-family-1b "Mum" "Dad" "Aunt Edith"))
;; => true
```

So far we have been "calling" `greet` using `()`. There's no sign of `greet` in the returned data structures.

## Introduce []

Let's keep `greet` the same, but change the way it is **used**: 
```clj
(defn greet-family-2
  [member1 member2 member3]
  [:div
    [greet member1]      ;; greet not called. Just an element of a vector.
    [greet member2]     
    [greet member3]])  
```

Let's be crystal clear:  `[greet member1]` is a two element vector, just like `[1 2]`. 

And, what would the following call return?
```cljs
(greet-family-2 "Mum" "Dad" "Aunt Edith")  
```

Answer:
```cljs
 [:div
    [greet "Mum"]         
    [greet "Dad"]
    [greet "Aunt Edith"]]
```

`greet` is not called inside of `greet-family-2`. Instead it is simply **used** as the first element in some vectors.

Let's make that clear by doing another kind of rewrite: 
```clj
(defn greet-family-2b    ;; a rewrite of greet-family-2
  [& members]
  (vec (concat [:div] (map (partial vector greet) members)))
```

These rewrites are all very contrived, and only serve to show that the returned hiccup need not be via vector literals - it can be created like any data structure: 
```clj
(= (greet-family-2  "Mum" "Dad" "Aunt Edith") 
   (greet-family-2b "Mum" "Dad" "Aunt Edith"))
;; => true
```
## The Critical Difference

There are no references to `greet` in the hiccup returned by `greet-family-1`.
```cljs
 [:div
    [:div  "Hello " "Mum"]          ;; the return value of greet put in here
    [:div  "Hello " "Dad"]          ;; and again 
    [:div  "Hello " "Aunt Edith"]]  ;; and again
```

On the other hand, there **are** references to `greet` in the hiccup returned by `greet-family-2
```cljs
 [:div
    [greet "Mum"]         
    [greet "Dad"]
    [greet "Aunt Edith"]]
```

Using `()` instead of `[]` results in different hiccup.  

## Interpretation Of Hiccup

After renderers return hiccup, Reagent interprets it. 

As it is interpreting hiccup, if Reagent sees a vector where the first element is a function, for example  
  `[greet "Mum"]`, 
it interprets that function as a renderer **and it builds a React component around that renderer**. 

Let's pause and remember that a renderer function is the key, mandatory, central part of a Component. They can have other React lifecycle functions (defaults can be provided), but they **must** have a renderer.  

So `greet` is a function and if it is found in the right place, within some hiccup, Reagent will promote it to be a full React/Reagent Component. 

The other elements of the vector are interpreted as parameters to the renderer (in React terms, props). 

## So Similar 

This whole area can be puzzling when you are new to Reagent because:
  1. The use of `[]` comes across as similar in outcome to `()`
  2. In fact, often, you'll end up with the same final DOM 
  3. But the `[]` version means you get a distinct React component which can be updated independently from its siblings. That doesn't happen if you use `()`.

Mastering this distinction, and understanding how to end up with Components is important if you want to update separate parts of your DOM independently.

## Next 

We've seen how we can use functions and `[]` to create components. In the next tutorial, we'll understand how and when these components update. 
