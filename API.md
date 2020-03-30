# API description

As IO found swagger redundant, I put it here

# V1
Not to waste a lot of time, the auth protection is going to be based on hard-coded client-id sent as a **header** \
`client-id: XXXXXXXXXX`, it's still half-secret value
\
As well there will be a kind of throttling to protect from spaming

### Post a shot
`POST: /api/v1/shots`
 
**Request body example**
```json
{
  "people": 10,
  "placeId": "product",
  "placeModifierId": "super",
  "trackingData": {
    "sessionId": "some_kind_of_user_identifier",
    "sourceId": "web",
  }
}
```
* `people` 0..100
* `placeId` always `product` (means Product Store, that's only one allowe option for now)
* `placeModifierId` can be `mini`,`super`,`hyper` accordingly mini/local, supermarket, hyper
* `trackingData`->>`sessionId` must be produced by front, TBD
* `trackingData`->>`sourceId` always `web` for web\
Everything is required

**Response**

`OK: 201`\
`403, 422`