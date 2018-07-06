Nebula does not handle provisioning of servers directly (that's for tools like Puppet) but it does provide some tools to make that easier.

## Status Tag

The `Status` tag is a special tag for Nebula- it use used to specify to Nebula that a machine is ready for use by the User.

Using the `auto_live` [[configuration|Configuration]] option automatically sets this value to `Live`. Otherwise it is the responsibility of the provisioning system or scripts to set this tag directly.

One simple way to set the Status tag from a machine without having to give it access to edit its own tags is to use the [NebulaCLI](https://github.com/tedivm/nebula-cli) project. 

## Tags

Nebula tags the AWS Instances it launches with a variety of tags that can be used by provisioning systems.

* `User` - the user who launched the server.
* `Profile` - the profile the server was launched with.
* `Group` - the group the server was launched as part of.
* `Disk_Space` - the amount of space used for the primary drive.
* `Label` - the label given to the server by the user.
* `Shutdown` - if the server has a scheduled shutdown it will be this unix timestamp.
* `Status` - the provisioning status of the server, as defined by the Ops team. The server will be available to users at `Live`.


## Puppet

### Tags as Facts

Using the [ec2tagfacts](https://forge.puppet.com/bryana/ec2tagfacts) module you can access all of the tags that Nebula set on the instances.

### Enabling Users

Puppet can be used to make sure that the user who launched the instance has a user on the machine.

```
group { $::ec2_tags['User']:
  ensure  => 'present'
} ->

user { $::ec2_tags['User']:
  ensure  => 'present',
  group   => $::ec2_tags['User'],
  groups  => ['sudo'],
  home    => "/home/$::ec2_tags['User']"",
  shell   => '/bin/bash',
}
```