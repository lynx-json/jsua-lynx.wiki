# ToDo List

I am reviewing all of the private code we have for Lynx responsibilities and making a list of them. This list will provide the following information:

* what responsibilities should be supported for Lynx on any platform?
* what responsibilities have been completed in this jsua-lynx repository?

This list should help contributors know what is done and what is not done. This list should also give contributors on other platforms a concise list of things to do.

I don't care how we track this — if we want to create a project board with task & issue cards, that is fine. I just wanted to start with something that is simple.

- [x] a build function to convert Lynx content (Blob) into a view
- [x] resolve a view builder function for the node based on hint and input
- [x] invoke the view builder function
- [x] add common characteristics to the view including:
  - [x] hints
  - [x] visibility
  - [x] name
  - [x] realm
  - [x] scope
  - [x] input
  - [x] options
  - [x] option
  - [x] labeledBy 
  - [x] submitter 
  - [ ] focus
  - [ ] data properties
- [x] a view builder for the following hints (src/builders)
  - [x] text
  - [x] text input
  - [x] content
  - [x] content input
  - [x] image
  - [x] container
  - [x] container input
  - [x] form
  - [x] link
  - [x] submit
- [x] when visibility changes, raise an event (view function `lynxSetVisibility` raises event)
- [x] validation
  - [x] when finished, raise a validation state change event to indicate validation state
  - [x] when done editing, evaluate validation constraints to determine new validation state
  - [x] when validation state changes, raise a validation state change event to indicate validation state
  - [x] when validation state changes, set visibility of related views
  - [x] when done editing and valid, format an input value per text constraint's format attribute
- [ ] validators
  - [x] required
  - [x] text
  - [x] number
  - [x] content
  - [ ] allow for validation constraint extensions via a registry
- [ ] options
  - [x] when a view gains the role of options for an input view, raise an event
  - [x] when a view loses the role of options for an input view, raise an event
  - [x] when a view gains the role of option for an input view, raise an event
  - [x] when a view loses the role of option for an input view, raise an event
  - [x] when an option's selected state changes, raise an event
  - [x] when an option is selected, set the input view's value
  - [x] when an option is deselected, clear the input view's value
  - [ ] keyboard behavior up, down, left, right, space (select/deselect), etc.
- [x] link click listener
- [x] submit click listener
- [x] build a form data set
- [x] attachers
  - [x] scope/realm attacher
- [x] send on change (submit)
- [x] follow on delay (link)
- [ ] `submitter` property support
- [ ] when a view is attached?/finished? and the content URL contains a hash or view contains a `focus` property, resolve and focus the related view, if found



### Other Stuff

This is a list of other things we have encountered in the past that I am excluding from this repo for now, but we may need to consider in the future again.

- last known good URL to support a retry feature (this would probably be outside of `jsua` and `jsua-lynx` and be part of an integration instead)
- it might be good to define a standard interface for labels in `jsua` that `jsua-lynx` can implement and application domains can depend on for styling. For example, `jsuaLabeledBy()` and `jsuaLabelFor()` that act as resolvers to find the two ends of the label relationship.
- consider changing `data-lynx-embedded-view` to `data-lynx-content-view` and adding that attribute for components of text views. e.g. A line input view builder would add `data-lynx-content-view` to the `<input>` element, text input view builder to the `<textarea>`, and text view builder to the `<pre>`. This would mean changing `lynxSetEmbeddedView` to `lynxSetContentView` too for consistency.