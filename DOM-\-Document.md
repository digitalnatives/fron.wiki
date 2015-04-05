The wrapper for the native [document](https://developer.mozilla.org/en/docs/Web/API/Document) is the **DOM::Document** [(documentation)](http://www.rubydoc.info/github/digitalnatives/fron/master/DOM/Document) module.

Currently the following APIs are available:
* **active_element** - Returns the active element.
* **body** - Returns the body element.
* **head** - Returns the head element.
* **title** - Gets and Sets the documents title

```ruby
# Set the title of the document
DOM::Document.title = 'Test'
```