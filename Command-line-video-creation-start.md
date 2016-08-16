# Example command

`curl -F audio=@tail\ toddle.mp3 -F video1=@VID_20160811_092931.mp4 -F video2=@VID_20160811_092953.mp4 -F user_id=MSqQgWf9SD -F metadata={} http://spotlight.us-east-1.elasticbeanstalk.com/video/upload` 

## Explanation

Each assignment is equivalent to an argument and a value that corresponds to it.

The `-F audio=@tail\ toddle.mp3` section indicates that there will be an upload of an MP3 file with the name "audio"

The `-F video1=@VID_20160811_092931.mp4 -F video2=@VID_20160811_092953.mp4` section indicates that there will be one video uploaded with the name "video1", followed by another video with the name "video2". 

The `-F user_id=MSqQgWf9SD` section indicates that the action relates to a user with a specified ID.