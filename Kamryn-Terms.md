* Binary/hexadecimal: 0’s and 1’s/base 16 with 0-9 and a-f
    * Bit: smallest unit of binary, 0's or 1's
    * Nibble: 4 bits
    * Byte: 8 bits
* Data: information to be moved, processed, or stored
    * [Data abstraction](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/templates/flashcards.html#L59): simplified representation of a body of data
* Lossless/lossy compression: decompresses data to its original form without any loss/reduces file size by eliminating data
* [Metadata](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/templates/kamryn_abt.html#L43): data that provides information about other data
* Computer Network: interconnected devices that can share and exchange data with each other
    * Parallel/distributed computing: simultaneous use of processors to execute separate computational problems/links multiple computer servers over a network
* Protocol: procedures for transmitting data between multiple devices
    * TCP/IP: responsible for data delivery, transfers packet data/responsible for logical addressing, obtains the address that data is sent to
    * HTTP: fetches resources such as HTML documents
    * [GET](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/main.py#L113): method that retrieves and requests data from a server
    * [POST](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/main.py#L85): method that sends data to the server
* [Libraries](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/main.py#L2): collection of resources used by computer programs
    * [Dependencies](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/main.py#L2): pieces of code that are essential for other parts of code to work (libraries or packages)
    * [Import](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/main.py#L5): transfers code from a file into another program
* [Web API](https://github.com/sarayu-pr11/team-narks/blob/main/main.py#:~:text=%40app.route(%27/riya_abt,html%22%2C%20results%3Dtext)): framework to create HTTP based services for a web browser
    * REST: api that follows the constraints of REST style and allows interactions with restful web services
    * [Fetch](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/templates/riya_abt.html#L75): api that allows you to make HTTP requests to servers from web browsers
    * Async: allows multiple operations to run at the same time in an independent manner
    * [Request](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/main.py#L158): client-side computer requests data
    * [Response](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/main.py#L158): server-side computer responds to request
* [Blueprints](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/templates/crud/app_crud.py#L7): outline used during the process of software development
* MVC: way to organize code by dividing program logic into interconnected elements
* Code sequence: set of coded steps carried out in a specific order
    * [Procedures/functions](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/templates/reminders.html#L47): segments of code that performs a specific task/performs a task and returns value(s)
    * Procedural abstraction: properties of a procedure are separated from how it is implemented
* OOP: computer program that organizes software around objects over functions
    * [Class](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/templates/flashcards.html#L19): code template for creating an object, defines variables and methods
    * [Attribute](https://github.com/sarayu-pr11/team-narks/blob/43417b0ed0c8c822cf649a15f85a8f2ef233e5d3/templates/tips.html#L34): property or characteristic of an object
    * Method: procedure associated with a class, like a function
    * Object: element or abstract data type in a class
* [CRUD](https://github.com/sarayu-pr11/team-narks/blob/main/templates/crud/app_crud.py#:~:text=CRUD%20create/add-,%40app_crud.route(%27/create/%27%2C%20methods%3D%5B%22POST%22%5D),return%20redirect(url_for(%27crud.crud%27)),-%23%20Search%20Form): basic operations that can be performed in databases, important for interacting with a database
* Sort: arranges items from a list into order
    * linear/binary search: starts at the beginning of a data set and examines each item until a match is found/divides search interval in half and repeats division until a match is found
