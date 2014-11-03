The [XMLHTTPRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest) wrapper is available with the **Fron::Request** [(documentation)](http://www.rubydoc.info/github/digitalnatives/fron/master/Fron/Request) class. It has a nicer api, and ther resoponses are wrapped into an instance of the [Response](http://www.rubydoc.info/github/digitalnatives/fron/master/Fron/Response) class.

* helpers methods for **get**, **post** and **put** requests
* helpers for getting the data out of the response **json** and **dom**

```ruby
request = Fron::Request.new '/test', 'Content-Type' => 'application/json'
request.get do |response|
  puts response.json if response.ok?
end
```