This is the main class for your application. This class use the singleton design pattern to allow only one instance for the class. This class also load the configurations reading the file conf/Application.ini, parse the request URI and get the name for the controller and action and read the parameters sent.
### Attributes
* **private static $_instance**: this attribute contain the class instance.
* **private $_controller**: this attribute contain the name of the controller called. If the controller is empty, the default value is "IndexController".
* **private $_action**: this attibute contain the name of the acction called. If the action is empty, the default value is "Index".
* **private $_uriParts**: this attribute contain an associative with the value returned by the function parse_url().
* **private $_path**: this attribute contain the value of "$this->_uriParts['path']".
* **private $_config**: this attribute contain an associative array with the content of config file "conf/Application.ini".
* **private $_pathParams**: this attribute is an array that contain each parameter with was called the controller and action. If "$this->_path" has less than 3 elements, this attribute does not have values. 

### Methods
* **getInstance()**: this method create the new instance for the class.
* **run()**: this method instance the controller class and call to the action.
* **loadConfig()**: this method load the configuration. 
* **getConfig()**: return the readed configuration.
* **_sanitizeUriPart()**: [TODO] this method must return the URL saniticed.