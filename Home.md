***

Yet to write:
  - when and why do components update ?
  - Using () instead of [ ]

__First__, above all we believe in the one true [Dan Holmsand], creator of Reagent, and
his divine instrument the `ratom`.  We genuflect towards Sweden once a day.

__Second__, we believe in ClojureScript, immutable data and the process of building
a system out of pure functions.

__Third__, we believe that [FRP] is one honking great idea. You might be tempted to see
Reagent as simply another of the React wrappers - a sibling to [OM] and
[quiescent](https://github.com/levand/quiescent).
But you'll only really "get"
Reagent when you view it as an FRP-ish library. To put that another way, we think
that Reagent, at its best, is closer in nature to [Hoplon] or [Elm] than it is OM.

__Finally__, we believe in one-way data flow. No two way data binding. We don't like read/write `cursors` which
promote the two way flow of data. As programs get bigger, we've found that their use seems to
encourage control logic into all the wrong places.

re-frame does implement two way data flow (a loop of flow!), but it
uses two, separate, one-way flows to achieve it, and those two flows
are different in nature.
