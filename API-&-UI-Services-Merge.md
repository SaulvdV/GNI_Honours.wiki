Due to the addition of the API class, we decided it would be best for the system to use the API class as the only communication point to the outside. Previously, this was done by both the UI service and some methods by the Pin service.
As this would make the UI service as a communications link obsolete, we decided to merge the API and UI services together.

This essentially solved 2 major problems:
* Since this was a complete refactor, we also divided the service up into 22 new classes, to improve readability and simplify the project structure in this part of the communication chain.
* The useless communication link between the API service and the UI service has been removed.
