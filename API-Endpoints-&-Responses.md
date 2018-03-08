# API

## API URL

**LocalHost**: `http://127.0.0.1:3000`

**Cloud\Demo**: `https://catchcollinx.me`

## Endpoints

1. `/twitter/stream` - API to trigger Twitter Stream for recent high traffic Events
2. `/twitter/filter` - API to return stored Tweets and their metadata base on filters
3. `/twitter/csv` - API to export data in CSV format

## API 1: Trigger Twitter Stream

This API triggers event streaming for the provided track keyword using Twitter Streaming API and save the normalized version in MongoDB(NoSQL) database.

`GET` Request URL - `http://127.0.0.1:3000/twitter/stream?[parameters]`

`POST` Request URL - `http://127.0.0.1:3000/twitter/stream`

### API Request
| Parameter| Format| Meaning| Type|
| ------ | ------ | ------ | ------ |
| track | String | Keyword for triggering the streaming | Mandatory
| tweet | int | Number of tweets to receive in streaming | Optional
| time | int(seconds) | Total time till which data will strem | Optional

In absence of both `tweet` & `time` parameters, Streaming will occur for _60 secs_ or _200 tweets_, whichever approach earlier.  

<b>Sample Request:</b>
```
http://127.0.0.1:3000/twitter/stream?track=china
http://127.0.0.1:3000/twitter/stream?track=china&tweet=100
http://127.0.0.1:3000/twitter/stream?track=china&time=30
http://127.0.0.1:3000/twitter/stream?track=china&tweet=50&time=30 (Streaming Stops if either tweet or time is exhausted)
```
### API Response
| Field | Values| 
| ------ | ------ |
| code | 0 (Successful)/ 1(Failed) |
| status| Success/ Failed |
| message| Relevant Message |
 
<b>Sample Response:</b>
 
1. Success
```
{
  "code": "0",
  "status": "Success",
  "message": "Streaming Successful",
}
```
2. Fail
```
{
  "code": "1",
  "status": "Failed",
  "message": "connection rate limit",
}
```


## API 2: Get Filtered Tweets


## API 3: Get Filtered Data in CSV Format
 