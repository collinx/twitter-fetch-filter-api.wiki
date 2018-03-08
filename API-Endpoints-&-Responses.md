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
| time | int(seconds) | Total time till which data will stream | Optional

In absence of both `tweet` & `time` parameters, Streaming will occur for _60 secs_ or _200 tweets_, whichever approach earlier.  

<b>Sample GET Request:</b>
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
  "code": 0,
  "status": "Success",
  "message": "Streaming Successful",
}
```
2. Fail
```
{
  "code": 1,
  "status": "Failed",
  "message": "connection rate limit",
}
```


## API 2: Get Filtered Tweets

This API query the stored tweets' metadata based on the filters applied and returns the data.

`GET` Request URL - `http://127.0.0.1:3000/twitter/filter?[parameters]`

`POST` Request URL - `http://127.0.0.1:3000/twitter/stream`

### API Request

Types of Parameters:

**Filters**


  | Filter | Meaning | Format | Example |
  | ------ | ----- | ------ | ----- |
  | keyword| Filteration by Tweet Text | `<TextCode>-<keyword>` | keyword=10-india |
  | name| Filteration by User Name | `<TextCode>-<name>` | name=10-Raj |
  | lang| Filteration by Tweet Language | `<TextCode>-<`[BCP 47](https://tools.ietf.org/html/bcp47)`>`  | lang=11-en |
  | sname| Filteration by User Screen Name | `<TextCode>-<screen name>` | sname=00-india|
  | mention| Filteration by User Mentions | `<TextCode>-<user mentions>` | mention=10-modi |
  | hashtag| Filteration by Hashtags | `<TextCode>-<hashtag>` | hashtag=10-2018|
  | retw| Filteration by Tweet's Retweet Count | `<NumCode>-<retweet count>` | retw=10-1000 |
  | fav| Filteration by Tweet's Favourite Count | `<NumCode>-<likes count>` | fav=01-1000 |
  | quo| Filteration by Tweets Quote Count | `<NumCode>-<quote count>` | quo=01-100 |
  | ufol | Filteration by User's Followers Count | `<NumCode>-<user followers count>` | ufol=01-100 |
  | ufav| Filteration by User's Likes Count | `<NumCode>-<user likes count>` | ufav=01-100 |
  | uretw| Filteration by User's Tweets Count | `<NumCode>-<user tweets count>` | uretw=01-100 |
  | sdate| Filteration by Starting Tweet Date | `yyyy-mm-dd` | sdate=2018-03-05 |
  | edate| Filteration by Ending Tweet Date | `yyyy-mm-dd` | edate=2018-03-07 |



_TextCode_

 | Code | Meaning |
  | ------ | ------ |
  | 00 | starts with |
  | 01 | ends with |
  | 10 | contains |
  | 11 | exact match |




_NumCode_

  | Code| Meaning |
  | ------ | ------ |
  | 00| equal to |
  | 01 | greater than |
  | 10 | less than |


---

**Sort** 

  | Sort Type| Format | Example |
  | ------ | ----- | ------ |
  | By User's Screen Name|   `<SortCode>-sname` | sort=0-sname |
  | By Tweet's Date| `<SortCode>-date` | sort=1-date|
  | By Tweet's Likes Count|   `<SortCode>-fav`  | sort=0-fav|
  | By Tweet's Retweet Count|   `<SortCode>-retw` | sort=1-retw|
  | By Tweet's Text|  `<SortCode>-text` | sort=0-text |
  
_SortCode_
  
| Code | Meaning |
  | ------ | ------ |
  | 0 | ascending |
  | 1 | descending |
 

---


**Page**
 
API is accessible in pages with 10 tweets in one page. The page number can be specified as `page=<page number>`.

For example, page=3 will give the tweets on the 3rd page.

---


<b>Sample GET Request:</b>
```
http://127.0.0.1:3000/twitter/filter?keyword=10-trump&retw=01-100
http://127.0.0.1:3000/twitter/filter?keyword=10-modi&fav=01-100&sort=0-date&page=2
http://127.0.0.1:3000/twitter/filter?uretw=01-50000&fav=10-100&sort=0-date

```

**NOTE:** In case of no parameters, all tweets are returned.

### API Response

| Field | Values| Meaning |
| ------ | ------ | ------ |
| current_page | `Number` | Current Page Number
| total_pages | `Number` | Total Page Numbers
| results | `ResultObject` | Normalized and Filtered Results
| total_match | `Number` | Total Matching Tweets with the Query

_ResultObject_

| Field | Values| Meaning |
| ------ | ------ | ------ |
| date | `Number` | Date of Tweet (in milliseconds)
| lang | `String` | Language of Tweet
| text | `String` | Tweet's Text
| retweet | `Number` | Retweet Count of Tweet
| fav | `Number` | Likes Count of Tweet
| urls | `Array<String>` | Urls mentioned in Tweet
| mentions | `Array<String>` | Users mentioned in Tweet
| hashtags | `Array<String>` | Hashtags mentioned in Tweet
| userScreenName | `String` | User's Screen Name
| userName | `String` | User's Name
| userFollowers | `Number` | User's Followers Count
| userFollowing | `Number` | User's Following Count
| userTweets | `Number` | User's Tweets Count



<b>Sample Response:</b>
 
1. No Tweets
```
{
  "total_pages": 0,
  "total_match": 0,
}
```
2. With Tweets
```
{
  "current_page": 1,
  "total_pages": 16,
  "results": Array[10],
  "total_match": 157,
}

{
  "current_page": 1,
  "total_pages": 16,
  "results": {
     - 0 : {
            "date": 1520371751000,
            "lang": "en",
            "text": "NY Times Reporter: Trump Deserves ‘Enormous Credit’ for North Korea Breakthrough https://t.co/JyfoXEqLm9",
            "retweet": 2,
            "fav": 1,
            "urls": [
                       "https://t.co/JyfoXEqLm9"
                    ],
            "mentions": [],
            "hashtags": [],
            "userScreenName": "LastWave2014",
            "userName": "AngryAmericansUnited",
            "userFollowers": 7455,
            "userFollowing": 5756,
            "userTweets": 158554
           },
    },
  "total_match": 157,
}
```



## API 3: Get Filtered Data in CSV Format

This API returns the filtered data in CSV format.

`GET` Request URL - `http://127.0.0.1:3000/twitter/csv?[parameters]`

`POST` Request URL - `http://127.0.0.1:3000/twitter/csv`

### API Request

Types of Parameters
1. **Filters**
2. **Sort**

**Note:** Above Parameters are same which are defined in API 2, refer to them.

<b>Sample GET Request:</b>
```
http://127.0.0.1:3000/twitter/csv?keyword=10-trump&retw=01-100
http://127.0.0.1:3000/twitter/csv?keyword=10-modi&fav=01-100&sort=0-date&page=2
http://127.0.0.1:3000/twitter/csv?uretw=01-50000&fav=10-100&sort=0-date
```

### API Response

API returns data in CSV format.