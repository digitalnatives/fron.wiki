The wrapper for the native [window](https://developer.mozilla.org/en-US/docs/Web/API/Window) is the **DOM::Window** [(documentation)](http://www.rubydoc.info/github/digitalnatives/fron/master/DOM/Window) module.

It has the following APIs:
* **hash** - Gets and sets the hash of the location native object
* **scroll_x** and **scroll_y** - Returns the scroll position of the window
* It has the **events** module included so events can be used on it

```ruby
DOM::Window.on :hashchange do
  puts DOM::Window.hash
end

DOM::Window.hash = 'test'
```