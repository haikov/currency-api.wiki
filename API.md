# Introduction

You can access the api from `http://currency.insider.by/api/{method}`

For each request please provide the following headers:
```
Accept: application/json
X-Api-Token: 7b62150b2035bce5ae58ad14f84991ca
Content-Type: application/json
```

# Endpoints

Take a look at the loopback api explorer of this API: http://currency.insider.by/explorer/

## [GET] `/currency/{name}`  [not implemented]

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