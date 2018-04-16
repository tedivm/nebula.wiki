![Server Profiles](https://raw.githubusercontent.com/tedivm/nebula/master/docs/images/profile_editor.png)

Launch Profiles are the configuration settings used to launch new AWS Instances. Each profile has three fields-

* `name`: This is purely informational and is meant to let users know what they are launching. Names are typically in the format `Category (details)`, such as `DeepLearning (cuda8)`.

* `AMI`: This is the specific AMI that will be used when the profile is launched.

* `userdata`: This corresponds to the [AWS Userdata](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/user-data.html) and is typically provisioning system specific.
