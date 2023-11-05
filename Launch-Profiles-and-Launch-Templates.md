# Launch Templates and Profiles

Nebula has two ways to manage the machine profiles that are available for people to use. The original method, Launch Profiles, allows you to define them using the Nebula web interface or the Nebula API. The second method, Launch Templates, uses the AWS Launch Template features to control and manage the available machine types for people to launch. Launch Templates are more powerful, but have to be managed outside of Nebula.

## Launch Templates

Launch Templates are not enabled by default. To use them set the `use_launch_templates` value in the `aws` section of the configuration to `true`. When turned on Launch Profiles will no longer be used.

The next step is to create your launch templates. You can create as many as you want and they will all be available as options. To tell Nebula that the templates are for it you need to create an AWS Tag with the key set as the Nebula site name (by default this is `nebula`, and as long as you are only running a single Nebula instance per account there is no need to change this) and the value as the string `true`. All templates that have this tag set will be picked up automatically by Nebula.


## Launch Profiles

![Server Profiles](https://raw.githubusercontent.com/tedivm/nebula/master/docs/images/profile_editor.png)

Launch Profiles are the configuration settings used to launch new AWS Instances. Each profile has three fields-

* `name`: This is purely informational and is meant to let users know what they are launching. Names are typically in the format `Category (details)`, such as `DeepLearning (cuda8)`.

* `AMI`: This is the specific AMI that will be used when the profile is launched.

* `userdata`: This corresponds to the [AWS Userdata](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) and is typically provisioning system specific.
