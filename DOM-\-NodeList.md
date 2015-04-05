The class like the native [NodeList](https://developer.mozilla.org/en-US/docs/Web/API/NodeList) is the **DOM::NodeList** [(documentation)](http://www.rubydoc.info/github/digitalnatives/fron/master/DOM/NodeList). The native NodeList has some issues namely it doesn't behave like an Array, our version is different in this regard because it is an enumerable, so you can use **each**, **map**, etc... on it.

```ruby
DOM::Document.body.find_all('p').map(&:text).join '\n'
```