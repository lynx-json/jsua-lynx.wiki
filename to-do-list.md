# ToDo List

I am reviewing all of the private code we have for Lynx responsibilities and making a list of them. This list will provide the following information:

* what responsibilities should be supported for Lynx on any platform?
* what responsibilities have been completed in this jsua-lynx repository?

This list should help contributors know what is done and what is not done. This list should also give contributors on other platforms a concise list of things to do.

I don't care how we track this — if we want to create a project board with task & issue cards, that is fine. I just wanted to start with something that is simple.

- [x] a build function to convert Lynx content (Blob) into a view
- [x] a node view builder function to:
      - resolve a view builder function for the node based on hint and input
      - invoke the view builder function
      - add common characteristics to the view including:
          - [x] hints
          - [x] visibility
          - [x] name
          - [x] scope
          - [ ] context
          - [x] input
          - [x] options
          - [x] option
          - [x] labeledBy 
          - [x] submitter 
          - validation (see below)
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
- [ ] validation
  - [ ] formatted attribute and post-edit format behavior
