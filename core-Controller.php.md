This class is the basic for each controller. This class contain all the business logic, all the actions for the controller, the way to get all variables sent it via post, get, files ad request.

### Attributes
* **protected $_controller**: This attribute contain the controller's name.
* **protected $_action**: This attribute contain the action's name.
* **protected $_defaultLayout**: This attribute contain the default layaout. The layout is used as a container for the view template.
* **protected $_pathParams**: This attribute contain the name and value for all params sent via URL.
* **protected $_scripts**: This attribute contain an array with all js scripts used in the layout.
* **protected $_log**: This attribute is a Log class.