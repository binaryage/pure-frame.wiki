This is a quick tutorial around the use of `()` and  `[]` in Reagent renderers.

## Why?

Reagent is a terrific library.  You get going fast and everything just works.

Reagent can feel so natural and obvious that you don't even notice what you are doing. Until one day you run into a more complex case, and suddenly you come down to earth with a thud and find that you need to spend some time catching up on how the magic happens.  A short and annoying episode of how-the-hell-has-this-ever-worked-itis will then intrude on your joy.  

This tutorial is to help you through one of those dark moments and back to clear-eyed enjoyment.

## Three Forms Of Components

In an [[Creating Reagent Components] earlier tutorial] , we saw how:
  - there's 3 ways of creating Reagent components (ingenously named `Form-1`, `Form-2` and `Form-3`).
  - Reagent components are React components
  - the centerpiece of a Reagent/React component is a **renderer** function. Optionally, there might be other lifecycle functions, but the renderer function is central and mandatory.
  - the 3 ways of creating Reagent components amount to 3 different ways of packaging up a renderer fucntions.


## Renderer Fucntions

Reagent render fucntions turn data into hiccup.

They take data as parameters, and they return ClojureScript data structures, which are interpreted as hiccup, and turned into DOM. 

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

It is only when that `greet` fucntion is **used* in a particular way, that it becomes a Component. Unless you are paying attention to the magic, you might not even realise it has happened (or not happened).

Given **use** is important, let's look at that ...

## Using Greet

If you call `greet`, it returns a vector (very standard stuff):
```cljs
(greet "Me")

;; => [:div  "Hello " "Me"]   ;; a vector of a keyword and two strings
```

So simply calling a function, does not make it a Reagent Component. 

How about we call `greet` in another fucntion: 
```clj
(defn greet-family-1
  [member1 member2 member3]
  [:div
    (greet member1)    ;; return value put into the vector
    (greet member2)    ;; and again 
    (greet member3)])  ;; and again
```

Pretty clearly, `greet-family-1` will return a vector with 4 elements. The first is the keyword `:div`.  The second value is the result of calling greet with a parameter. Same with the thierd and fourth values.

Question: what will the following call to `greet-family-1` return?
```cljs
(greet-family-1 "Mum" "Dad" "Aunt Edith")
```

Answer: this vector:
```cljs
 [:div
    [:div  "Hello " "Mum"]          ;; the return value of greet put in here
    [:div  "Hello " "Dad"]          ;; and again 
    [:div  "Hello " "Aunt Edith"]]  ;; and again
```
`(greet "Mum")` returns `[:div  "Hello " "Mum"]`, so that's the 2nd element in the vector. 

So that's a vector with four elements: the keyword `:div` followed by three vectors.

We can drive that point home with this re-write: 
```clj
(defn greet-family-2
  [& members]
  (into [:div] (map greet members)))
```

The two version will produce the same vectors:
```clj
(= (greet-family-1 "Mum" "Dad" "Aunt Edith") 
   (greet-family-2 "Mum" "Dad" "Aunt Edith"))
;; => true
```

So far we have been "calling" `greet`. 

## Now Introduce []

Let's keep `greet` the same, but change the way it is **used**: 
```clj
(defn greet-family-3
  [member1 member2 member3]
  [:div
    [greet member1]      ;; greet not called. Just an element of a vector.
    [greet member2]     
    [greet member3]])  
```


So, what would this call to `greet-family-3` return?
```cljs
(greet-family-3 "Mum" "Dad" "Aunt Edith")  
```

Answer:
```cljs
 [:div
    [greet  "Hello "  "Mum"]         
    [greet  "Hello " "Dad"]
    [greet  "Hello " "Aunt Edith"]]
```

In `greet-family-3`,  `greet` is not called. Instead it is simply **used** as the first element in some vectors.

It is this form of use which results in `greet` becoming a Component. When the returned datastrcture is being processed, Reagent will interpret a fucntion in the first element of a vector as being a render function. 