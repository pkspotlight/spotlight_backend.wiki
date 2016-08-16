# Routes

# GET /list_videos/status

`GET /list_videos/status`


# POST /video/upload/

`POST /video/upload`

Required arguments:

`user_id`: a valid user ID of a user in Parse

`metadata`: TBD

The route supports handling a lot of mp4 videos. The only requirement is that the video files have the word `video` as the parameter.

For example, a curl command to upload two videos via curl would be 

```
 curl -F video1=@testvideo1.mp4 -F video2=@testvideo2.mp4 http://localhost:3000/video/upload -F user_id=qhJuNK4GH2 -F metadata=123
```

# GET /video/find

`GET /video/find`

`user_id`: a valid Parse object ID for the user.

`video_id`: a valid Parse object ID for the video.

An example request would be:

 `GET /video/find?user_id=qhJuNK4GH2&video_id=EmhK9ilb5P`