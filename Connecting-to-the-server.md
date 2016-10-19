To connect to the server, create a session as in this example:

    new-xmsession -user "admin" -password "password" -server mdm.someserver.com

This will connect to the API on port 4443, using the specified username and password. The username needs to have API access and will only be able to run those commands that it has permission to run. You can manage that through the RBAC settings in the XMS server. 