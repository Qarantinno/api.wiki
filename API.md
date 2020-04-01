# API description

As I found swagger redundant, I put it here

# Consts
```js
const DEFS = {
  PLACE: {
    ANY: 'any',
    PRODUCT: 'product',
  },
  PLACE_MODYFIER: {
    MINI: 'mini',
    SUPER: 'super',
    HYPER: 'hyper',
  },
  SOURCE_ID: {
    GOOGLE: 'google',
    YANDEX: 'yandex',
    WEB: 'web',
  },
  WEEK_DAY: {
    ANY: 'any',
    MON: 'mon',
    TUE: 'tue',
    WED: 'wed',
    THU: 'thu',
    FRI: 'fri',
    SAT: 'sat',
    SUN: 'sun',
  },
  DB: {
    PLACE: {
      PRODUCT: 1,
    },
    PLACE_MODYFIER: {
      MINI: 1,
      SUPER: 2,
      HYPER: 3,
    },
    SOURCE_ID: {
      GOOGLE: 1,
      YANDEX: 2,
      WEB: 3,
    },
    WEEK_DAY: {
      MON: 1,
      TUE: 2,
      WED: 3,
      THU: 4,
      FRI: 5,
      SAT: 6,
      SUN: 7,
    },
  }
}
```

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
  "shootedAt": "2020-03-21T12:11:09+03:00",
  "trackingData": {
    "sessionId": "some_kind_of_user_identifier",
    "sourceId": "web",
  }
}
```
* `people` 0..100
* `placeId` always `product` (means Product Store, that's only one allowe option for now)
* `placeModifierId` 
* `shootedAt` we have to take care about timezone only, and we can get the date/time itself based on the UTC of a server
* `trackingData->>sessionId` must be produced by front, TBD
* `trackingData->>sourceId` always `web` for web
* Everything is required

**Response**

`OK: 201`

`403` if the client-id is wrong

`400` if an invalid body

### Get filtered stats
`GET: /api/v1/stats/` 

* example `/api/v1/stats?place=product&placeModifier=super&weekDay=Any&moment=2020-03-21T12:11:09`
* the client id header is still required
* to get a moment stats call like `/api/v1/stats?moment=2020-03-21T12:11:09+03:00`

Params:
* `place` can be `product` or `any`
* `placeModifier` can be `mini`,`super`,`hyper`,`any`
* `weekDay` can be `any`,`mon`,`tue`,`wed`,`thu`,`fri`,`sat`,`sun` 
* `moment` can be ISO time, conflicts with `weekDay`, do not use both to get correct result

**Response**
`OK: 200`
```
{
 "hours": [
    {
      "name": "00:00",
      "val": 0.2,
    },
    {
      "name": "01:00",
      "val": 0.09,
    },
    ... till 23:00
 ],
 "halves": [
    {
      "name": "00:00",
      "val": 0.2,
    },
    {
      "name": "00:30",
      "val": 0.12,
    },
    ... till 23:30
 ]
}
```

`403` if the client-id is wrong