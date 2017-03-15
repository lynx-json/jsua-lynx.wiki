Semantic Selection
=================================================

> These are just some notes on the problem of selecting 
> content without regard to arbitrary presentation-specific
> wrappers or content containers (sub-windows).

The Problem
-------------------------------------------------

Let's say I need to select all hypertext controls
that are direct children of a group. Something like this:

```js
var controlsToStyle = select("[data-lynx-hints~=group] > [data-lynx-hints~=link], [data-lynx-hints~=group] > [data-lynx-hints~=submit]");
```

But lets say we need to add a presentation-specific wrapper to our links and 
submits in order to, lets say, increase the touch target. Now, I need to do 
this:

```js
var controlsToStyle = select("[data-lynx-hints~=group] > [role=presentation] > [data-lynx-hints~=link], [data-lynx-hints~=group] > [role=presentation] > [data-lynx-hints~=submit]");
```

I guess that's not too bad, but what if not every link or submit has a 
presentation-specific wrapper? Now I need to account for other possible 
structures.

```js
var controlsToStyle = select("[data-lynx-hints~=group] > [data-lynx-hints~=link], [data-lynx-hints~=group] > [data-lynx-hints~=submit], [data-lynx-hints~=group] >   [role=presentation] > [data-lynx-hints~=link], [data-lynx-hints~=group] > [role=presentation] > [data-lynx-hints~=submit]");
```

Now, what if some of those hypertext controls are embedded with a `content` 
object?

```js
var controlsToStyle = select("[data-lynx-hints~=group] > [data-lynx-hints~=link], [data-lynx-hints~=group] > [data-lynx-hints~=submit], [data-lynx-hints~=group] >   [role=presentation] > [data-lynx-hints~=link], [data-lynx-hints~=group] > [role=presentation] > [data-lynx-hints~=submit], [data-lynx-hints~=group] > [data-lynx-hints~=content] > [data-lynx-hints~=link], [data-lynx-hints~=group] > [data-lynx-hints~=content] > [data-lynx-hints~=submit], [data-lynx-hints~=group] > [data-lynx-hints~=content] > [role=presentation] > [data-lynx-hints~=link], [data-lynx-hints~=group] > [data-lynx-hints~=content] > [role=presentation] > [data-lynx-hints~=submit]");
```

This is getting out of control!

Possible Solutions
-------------------------------------------------

### Shadow DOM

The shadow DOM allows you to move presentation-specific elements into a hidden
DOM and to select based solely on the elements in the normal DOM.

In the example above, using a shadow DOM on our hypertext controls to add a
larger touch target would remove the need to select based on presentation-specific
wrappers, but I don't think it would simplify selecting with or without a sub-window.

So, we're left with this:

```js
var controlsToStyle = select("[data-lynx-hints~=group] > [data-lynx-hints~=link], [data-lynx-hints~=group] > [data-lynx-hints~=submit], [data-lynx-hints~=group] > [data-lynx-hints~=content] > [data-lynx-hints~=link], [data-lynx-hints~=group] > [data-lynx-hints~=content] > [data-lynx-hints~=submit]");
```

### Use Predicates Rather than CSS Selectors

We could solve the problem by only using CSS Selectors without context,
relying instead on predicates to establish context:

```js
var controlsToStyle = select("[data-lynx-hints~=link], [data-lynx-hints~=submit]")
  .filter(sementicChildOf("[data-lynx-hints~=group]"));
```

If the `semanticChildOf` filter ignores both `content` wrappers and
presentation-specific wrappers, we're done. There may be a performance penalty
because we're less reliant on native query selectors, but that seems like a
fair risk to take.
