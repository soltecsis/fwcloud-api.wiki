## Communication type
There are two ways to connect FwCloud to a Firewall in order to install policy scripts, configure openvpns and collect openvpn history data:

### SSH Communication
If a firewall or a cluster node is configured using SSH means that all remote procedures performed in a firewall (transfer and run scripts, install ccd, remove ccd...etc) is done using `ssh` connections.

This means that every operation starts a `ssh` connection to the firewall, performs the action and close the connection.


### Agent Communication

The agent is a little piece of software installed in the firewall which allows FwCloud call remote procedures through an API exposed by the agent. This solution provides better performance as all the operations are performed by the agent beyond other benefits.


## Implementation
The idea behind the implementation is decople as far as possible the communication type (and its logic) from the API calls process. So, we created an abstract class called `Communication` which contains all the methods that a communication type should implement (install script, update ccd...etc). These methods are abstract so `Communication` doesn't implement any logic.

Then, every communication type should extend this `Communication` class and implement these abstract methods. This way, no matter which communication are going to use, both exposes the same methods. This design allow us to "switch" between communications without need to change any logic in our controllers/services as the methods are the same in both cases. So, in our controllers/services we need to instance the suitable communication class based on the firewall setting and then let the controller/service work with it.

All classes referenced here are located in `src/communications` directory.