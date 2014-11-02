The basic differences between the **native** and **ruby** version of DOM manipulation are:
* For **element** specific APIs see [[DOM \ Element|DOM-\-Element]]
* For **event handling** APIs see [[DOM \ Events|DOM-\-Events]]
* **insertBefore** is the same
* **appendChild** became **>>** and **<<**, this way it is easier to read:

  ```ruby
  # Insert a new div into the body
  DOM::Element.new('div') >> DOM::Document.body

  # Or the other way around (is the same)
  DOM::Document.body << DOM::Element.new('div')
  ```
* **removeChild** is simply **remove**, and **remove** became **remove!**

  ```ruby
  # Remove an element
  DOM::Document.body.remove div
  
  # Or remove self
  div.remove!
  ```
* **textContent=** and **textContent** are simply **text=** and **text**

  ```ruby
  div.text = 'Test'
  ```

#### Instance Retaining
When an **NODE** is created then the **instance** is saved into their native counterpart, which means when we query or try to create a new **instance** we get back the **original one**:
```ruby
class MyComponent < Fron::Component
  tag 'test'
end
test = MyComponent.new
test >> DOM::Document.body

puts test # #<MyComponent:0001>
puts DOM::Document.body.find('test') # #<MyComponent:0001>
```
This is event more useful when dealing with events:
```ruby
...

DOM::Document.body.delegate :click, 'test' do |event|
  puts event.target # #<MyComponent:0001>
end
```