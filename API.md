# Introduction

You can access the api from '...'

For each request please provide the following headers:
```
Accept: application/json
X-Api-Token: 7b62150b2035bce5ae58ad14f84991ca
Content-Type: application/json
```

# Endpoints

## [GET] `/currency/{type}`

The endpoint to get information about current currency exchange rates.

### request

|field|description|
|-----|-----------|
|type|one of the following: `['USD', 'EUR', 'RUR']`|

### response

```
{

}
```