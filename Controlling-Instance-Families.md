The [[Configuration File|Configuration]] has the option to blacklist or whitelist instance families.

## Whitelisting

When Whitelisting is used only instance families specifically defined in the configuration file. With this method new AWS instance types they will not automatically become accessible to Nebula.

For example, to restrict Nebula to only offering the `p2`, `p3`, and `t2` instance families your configuration should have the following-

```yaml
aws:
  instances:
    whitelist:
      - 'p2'
      - 'p3'
      - 't2'
```

## Blacklisting

With Blacklisting any of the instance types listed will be explicitly disallowed by Nebula.

For example, your configuration file should have the following added to prevent users from launching either the g2 or g3 families.
```yaml
aws:
  instances:
    blacklist:
      - 'g2'
      - 'g3'
```


## Blacklisting Legacy Instance Families

One of the biggest reasons to use the blacklist is to prevent users from launching older instance families when new families that are more cost effective are available.
```yaml
aws
  instances:
    blacklist:
      - 'c1'
      - 'c2'
      - 'c3'
      - 'cc1'
      - 'cc2'
      - 'cg1'
      - 'cr1'
      - 'hi1'
      - 'hs1'
      - 'm1'
      - 'm2'
      - 'm3'
      - 'r3'
      - 't1'
```

## Using a Whitelist and a Blacklist

If you use both a `Whitelist` and a `Blacklist` only machines that are on the Whitelist but not on the Blacklist can be launched.