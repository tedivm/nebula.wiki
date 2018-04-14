Nebula provides an integration script that lets OpenSSH pull public_keys directly from Nebula.

1. Download the [integration script](https://github.com/tedivm/nebula/blob/master/integrations/openssh_authorized_keys.py) to `/opt/openssh_authorized_keys.py`.

2. Give it the appropriate permissions, `chmod +x /opt/openssh_authorized_keys.py`.

3. Edit the two variables at the top of the script. `nebula_host` should point to your Nebula instance and `sshsecret` should contain your shared secret.

4. Open your OpenSSH config file (typically `/etc/ssh/sshd_config`) and add two lines-

```
AuthorizedKeysCommand /opt/openssh_authorized_keys.py
AuthorizedKeysCommandUser root
```

Now when users attempt to login the SSH keys from their Nebula account will be used. It is important to note that this script does not create their account though- you will need to either add the accounts when building or provisioning the AMI or configure something like [sssd](https://docs.pagure.org/SSSD.sssd/) to handle it.