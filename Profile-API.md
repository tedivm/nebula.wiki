
## Listing Existing Profiles

`GET /api/profiles`

Using curl:
```
curl -H "username: user" -H "password: pass" https://nebula.example/api/profiles
```

## Creating New Profiles


```
```


## Updating Existing Profiles

`PUT /api/profiles/[PROFILE_ID]`

Using curl:
```
curl -H "Content-Type: application/json" -H "username: user" -H "password: pass" -X PUT -d '{"ami": "ami-ad29fcd"}' https://nebula.example/api/profiles/[PROFILE_ID]
```

## Deleting Profiles

`DELETE /api/profiles/[PROFILE_ID]`

```
curl -H "username: user" -H "password: pass" -X DELETE https://nebula.example/api/profiles/[PROFILE_ID]
```
