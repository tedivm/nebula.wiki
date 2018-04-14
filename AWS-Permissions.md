## Applying AWS Permissions

### IAM Instance Profiles

The easiest way to manage AWS credentials is to host Nebula on an AWS Instance with an [Instance Profile](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html). 

### Credentials Files

Nebula can also use [AWS Credential Files](https://docs.aws.amazon.com/cli/latest/userguide/cli-config-files.html), which should be stored in `~/.aws/credentials`. These can be generated with the [AWS CLI Tool](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html).

When using the Nebula docker images the credential file is expected to exist at `/home/nebula/.aws/credentials`.