# Add Controller

Controllers are main component of the webapp. They link the data to the view.

So they are call from user, among routes, and use models and tools to work.

Finaly, they return information thanks templates.

## Create new Controller

To get a clean code, you will have to create new controllers.

It's very simple !

In the folder : `app/controller/` create a new python file, named like your controller, and create your controller class like this : 

 ``` py
from app.controller.core.Controller import Controller
# ..

class <ControllerName>(Controller): 
      # extend Controller is an obligation to get template rendering !
      def <your hander>(self,<**param>):
           # Your proccess
           return self.render("<template_name>",<{data dict}>)
      # Other handler ...
```
Where : 
* `<ControllerName>` : Your controller name
* `<your hander>` : your handler name (like index,send, etc...), that will be call by routes
* `<**param>` : Optionnal : If your handler have to catch Post or Path param.
* `<template_name>"` the template name in the template folder. If sub directory , it's `directory/template`
* `<{data dict}>` : Optionnal : If your template need data from controller

