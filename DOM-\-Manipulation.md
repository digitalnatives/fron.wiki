The basic differences between the **native** and **ruby** version of DOM manipulation are:
* For **element** specific APIs see [[DOM \ Element|DOM-\-Element]]
* For **event handling** APIs see [[DOM \ Events|DOM-\-Events]]
* **insertBefore** is now **insert_before** 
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

