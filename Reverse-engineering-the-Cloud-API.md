The ReefBeat cloud-api is located at: `https://cloud.reef-beat.com/`

All the devices have an API locally, which is identical to the cloud-api endpoints. So instead of using `https://cloud.reef-beat.com/reef-run/{PUMP_ID}/pump/settings`, you can use `http://{PUMP_IP}/pump/settings`.

Authorization:
All the requests made to the cloud-api need an Authorization header. Requests to local device do not need this header, although this might change in the future (lets hope so).

How to create a Token:
POST https://cloud.reef-beat.com/oauth/token
Headers:
```
Authorization: Basic Z0ZqSHRKcGE6Qzlmb2d3cmpEV09SVDJHWQ== (this is a client authorization (reefbeat-app))
```
Payload:
```
grant_type: password
password:   {{YOUR_PASSWORD}}
username:   {{YOUR_USERNAME/EMAIL}}
```
Response:
```
{
    "access_token": "...",
    ...
    "refresh_token": "...",
    ...
}
```
Use access_token for your authenticated requests


So far, we have the following known endpoints:

`GET https://cloud.reef-beat.com/reef-run/{PUMP_ID}/pump/settings` Get DC pump settings

`PUT https://cloud.reef-beat.com/reef-run/{PUMP_ID}/pump/settings` Update DC pump settings

`GET https://cloud.reef-beat.com/reef-lights/library` List ReefLights

`GET https://cloud.reef-beat.com/reef-wave/library` List ReefWave

`GET https://cloud.reef-beat.com/reef-dosing/library` List ReefDosing

`GET https://cloud.reef-beat.com/reef-dosing/bundled-supplements/reef_care` TBD