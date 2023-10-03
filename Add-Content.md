# Add Content

The Framework is made to limite boring code.
See different section bellow for all information


## Add Routes

To add route and path to your website, there is 2 methods.

The code to add a route is simple : 
```py
Route(<URL>,<method>,<controller>,<handler>)
```

Where : 
* URL : Is the url of the route
* method : The type of access (GET or POST 😉)
* controller : the controller where is define the handler,
* handler : the method to call in the controller <controller>

### Add in web.py

This is the most simple way 😀

Edit the list `web_route` and add all your routes here. 

Do not care about Path parameter or Post parameter. It's managed in Controller directly !

### Add in an other file

If you had to much url, you can split the data in other file, instead you put it in `app/route` and you add it to ``__init__.py` : 
```py
# File app/route/__init__.py
# from ..
from app.route.<your_file_name> import <your_list>

# ...
routes += <your list>

```
``
