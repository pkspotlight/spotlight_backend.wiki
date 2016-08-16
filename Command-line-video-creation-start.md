# Example command

`curl -F audio=@tail\ toddle.mp3 -F video1=@VID_20160811_092931.mp4 -F video2=@VID_20160811_092953.mp4 -F user_id=MSqQgWf9SD -F metadata={} http://api.myspotlight.me/video/upload` 

## Explanation

Each assignment is equivalent to an argument and a value that corresponds to it.

The `-F audio=@tail\ toddle.mp3` section indicates that there will be an upload of an MP3 file with the name "audio"

The `-F video1=@VID_20160811_092931.mp4 -F video2=@VID_20160811_092953.mp4` section indicates that there will be one video uploaded with the name "video1", followed by another video with the name "video2". 

The `-F user_id=MSqQgWf9SD` section indicates that the action relates to a user with a specified ID.

# Example use case

Say I have 3 files - kid1.mp4 kid2.mp4 kid3.mov and I want to create a combined video with an mp3 that is called audio.mp3

The CURL command to execute it would be `curl -F audio=@audio.mp3 -F video1=@kid1.mp4 -F video2=@kid2.mp4 -F video3=@kid3.mov -F user_id=MSqQgWf9SD -F metadata={} http://api.myspotlight.me/video/upload` 

The response will include a response that includes the video IDs that were created. The `combined_video_id` will contain the ID of the new combined video object that got queued in the backend. 

To obtain an URL for the combined video, you can get it with `curl -L "api.myspotlight.me/video/find_combined?user_id=MSqQgWf9SD&video_id=afcCuhydwQ"`