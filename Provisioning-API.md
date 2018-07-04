
The Provisioning API can be used to integrate an organizations provisioning process with Nebula in a number of ways, including-

* Restricting access to machines until their provisioning cycle has completed,
* Updating machine `Name` tags without giving the machine access to update its own AWS Tags,
* Passing information to provisioning systems that can be used to customize the machines, such as locking machines down to the user who launched them.

## API Endpoints

### GET `/api/sshkeys`

This returns all of the public keys stored by active users (users who have keys stored and have not been banned). The object returned has the usernames as the key with a list of ssh keys as the value of each user.

### GET `/api/instances/<instance_id>/name`

This returns the name of the machine. This is the equivalent of looking up the `Name` tag in AWS.


### PUT `/api/instances/<instance_id>/name`

This changes the name of the machine. This is the equivalent of changing the `Name` tag in AWS.


### GET `/api/instances/<instance_id>/status`

This returns the status of the machine. This is the equivalent of looking up the `Status` tag in AWS.


### PUT `/api/instances/<instance_id>/status`

This changes the status of the machine. This is the equivalent of changing the `Status` tag in AWS.

Status is used by Nebula to determine where in the provisioning process a machine is. To signify that a machine is ready for the User to access the status must be set to `Live`.


### GET `/api/instances/<instance_id>/user`

This returns the user of the machine. This is the equivalent of looking up the `User` tag in AWS.

This can be used alongside provisioning scripts to ensure that the specific user is present, or to lock a machine down to just that user. 

There is no equivalent function to change the user via the API. If that is desired it can be done by the administrator using the AWS console or API.
