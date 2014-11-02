The Element class has some simplifications as well as new APIs that differ from the native version:
* **querySelector** became **find** and **querySelectorAll** became **findAll**
  
  ```ruby
  # Get the first span element
  div.find('span') # #<DOM::Element:0001>

  # Get all span elements
  div.findAll('span') # #<DOM::NodeList:0001>
  ```
* **classList** methods are separated into **addClass, removeClass, hasClass**
* Attribute access is handled by **[]**, removal is with **removeAttribute** and checking with **attribute?**
  
  ```ruby
  # Set attribute data-test
  div['data-test'] = 'Test'

  # Get attribute data-test
  div['data-test'] # Test

  # hasAttribute
  div.attribute?('data-test') # true

  # removeAttribute
  div.removeAttribute('data-test')
  ```
* **tag** returns the lowercased **tagName**
* **value**, **checked**, **disabled**, **focus** are the same
* **innerHTML** became **html**