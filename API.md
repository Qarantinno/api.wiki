# API description

As I found swagger redundant, I put it here

# Consts
```js
const DEFS: {
	PLACE: {
		ANY: 'any',
		PRODUCT: 'product',
	},
	PLACE_MODYFIER: {
		MINI: 'mini',
		SUPER: 'super',
		HYPER: 'hyper',
	},
	SOURRCE_ID: {
		WEB: 'web',
                GOOGLE: 'google',
                YANDEX: 'yandex',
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

### Get moment summary
`GET: /api/v1/stats/moment/:ISODateTime`\
* example `/api/v1/stats/moment/2020-03-21T12:11:09`
* the client id header is still required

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

### Get filtered stats
`GET: /api/v1/stats/filtetred/`\
* example `/api/v1/stats/filtetred/?place=product&placeModifier=super&weekDay=Any`
* the client id header is still required

Params:
* `place` can be `product` or `any`
* `placeModifier` can be `mini`,`super`,`hyper`,`any`
* `weekDay` can be `any`,`mon`,`tue`,`wed`,`thu`,`fri`,`sat`,`sun` 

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