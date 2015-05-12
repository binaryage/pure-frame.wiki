This is a quick tutorial around the use of `()` and  `[]` in Reagent renderers.

## Why?

Reagent is a terrific library.  You get going fast and everything just works.

Reagent can feel so natural and obvious that you don't even notice the magic. Until, suddenly, one day you run into a more complex case, and you come down to earth with a thud and find that you need to spend some time catching up on how the magic happens.  A short and annoying episode of how-the-hell-has-this-ever-worked-itis will then intrude on your joy.  

This tutorial is to help you through one of those dark moments and back to clear-eyed enjoyment.

It is pitched somewhere between the beginner and intermediate levels.

## Three Forms Of Components

In the earlier tutorial [[Creating Reagent Components]] , we saw how:
  - there's 3 ways of creating Reagent components (ingenuously named `Form-1`, `Form-2` and `Form-3`).
  - Reagent components are React components
  - the centerpiece of a Reagent/React component is a **renderer** function. Optionally, there might be other lifecycle functions, but the renderer function is central and mandatory.
  - the 3 ways of creating Reagent components amount to 3 different ways of packaging up renderer functions.

## Renderer Functions

Reagent render functions turn data into hiccup:   data -> hiccup

They take data as parameters, and they return ClojureScript data structures, which are interpreted as hiccup, and turned into React components, which in turn produce DOM.  

## Super Simple

`Form-1` components are just so simple! 

Here's an example:
```clj
(defn greet
  [name]
  [:div  "Hello " name])
```

No, wait, what? That's not a component, that's a function!

Yes, indeed it is. Right there we have the nub of the issue. 

It is only when that `greet` function is **used** in a particular way, that it becomes a Reagent Component. Unless you are paying attention, you might not even realise when that magic is happening and not happening. 

Right. So given **use** is important, let's look at that now ...

## Using Greet

If you **use** `greet` in a function call using `()`, it returns a vector with 3 elements: 
```cljs
(greet "You")

;; => [:div  "Hello " "You"]   ;; a vector of a keyword and two strings
```

Standard stuff. So simply calling a function, does not make a Reagent Component. 

How about we call `greet` in another function: 
```clj
(defn greet-family-1
  [member1 member2 member3]
  [:div
    (greet member1)    ;; return value put into the vector
    (greet member2)    ;; and again 
    (greet member3)])  ;; and again
```

`greet-family-1` will return a vector with 4 elements. The first is the keyword `:div`.  The second element value will be the result of calling `greet` with `member1`.  Similar with the third and fourth elements.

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
(defn greet-family-2       ;; a re-write of greet-family-1
  [& members]
  (into [:div] (map greet members)))
```

With 3 parameters, the two versions will produce the same data structure:
```clj
(= (greet-family-1 "Mum" "Dad" "Aunt Edith") 
   (greet-family-2 "Mum" "Dad" "Aunt Edith"))
;; => true
```

So far we have been "calling" `greet` using `()`. There's no sign of `greet` in the returned data structures.

## Introduce []

Let's keep `greet` the same, but change the way it is **used**: 
```clj
(defn greet-family-3
  [member1 member2 member3]
  [:div
    [greet member1]      ;; greet not called. Just an element of a vector.
    [greet member2]     
    [greet member3]])  
```

Let's be crystal clear:  `[greet member1]` is a two element vector, just like `[1 2]`, except it has two different values.

And, what would the following call return?
```cljs
(greet-family-3 "Mum" "Dad" "Aunt Edith")  
```

Answer:
```cljs
 [:div
    [greet "Mum"]         
    [greet "Dad"]
    [greet "Aunt Edith"]]
```

`greet` is not called inside of `greet-family-3`. Instead it is simply **used** as the first element in some vectors.

Let's make that clear by doing another kind of re-write: 
```clj
(defn greet-family-4    ;; a rewrite of greet-family-3
  [& members]
  (vec (concat [:div] (map (partial vector greet) members)))
```

These re-writes are all very contrived, and only here to show that hiccup need not be via vector literals, it can be created like any data structure: 
```clj
(= (greet-family-3 "Mum" "Dad" "Aunt Edith") 
   (greet-family-4 "Mum" "Dad" "Aunt Edith"))
;; => true
```

Note:
  - references to `greet` do **not** appear in what `greet-family-1` returns
  - references to `greet` do appear in what `greet-family-3` returns

It is this second form of **use** (involving surounding `[]`) which results in `greet` references appearing the in the returned hiccup ... and thus becoming a Component. 

## Interpretation

When a render function returns hiccup, Reagent has to interpret that returned hiccup and create the React Components it specifies.

As the hiccup is being interpreted, if Reagent sees a vector where the first element is a function, like say ` [greet "Mum"]`, it interprets that function as a render **and it builds a React component around that renderer**. 

Let's pause a remember that a renderer is the key, mandatory, central part of a Component. They can have other React lifecycle functions (defaults can be provided), but they **must** have a renderer. 

The other elements of the vector are interpreted as parameters to the renderer (in React terms, props). 

## So Similar 

This whole area can be puzzling when you are new to Reagent because:
  1. The use of `[]` comes across as similar in outcome to `()`
  2. In fact, often, you'll end up with the same final DOM 
  3. But the `[]` version means you get an independent React component which can be updated independently from its siblings. That doesn't happen if you use `()` because then Reagent would never even see references to greet, it would see only what `greet` returned, and no separate React component is created. .

Mastering this distinction, and understanding how to end up with different Components is important if you want to update separate parts of your DOM independently.




