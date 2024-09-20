Welcome to the zkvk_new_repo wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Video.js Custom Controls</title>
    <link href="https://vjs.zencdn.net/7.18.1/video-js.css" rel="stylesheet" />
    <style>
        /* 确保视频播放器充满容器 */
        .video-js {
            width: 100%;
            height: auto;
        }
    </style>
</head>
<body>

<video id="my-video" class="video-js vjs-default-skin" controls preload="auto"
    data-setup='{}'>
    <source src="YOUR_VIDEO_SOURCE.mp4" type="video/mp4">
    <!-- 替换 YOUR_VIDEO_SOURCE.mp4 为你的视频文件路径 -->
    <p class="vjs-no-js">
      To view this video please enable JavaScript, and consider upgrading to a web browser that
      <a href="https://videojs.com/html5-video-support/" target="_blank">supports HTML5 video</a>
    </p>
</video>

<script src="https://vjs.zencdn.net/7.18.1/video.min.js"></script>
<script>
    var player = videojs('my-video');

    // 监听键盘事件
    player.on('keydown', function(event) {
        var keyCode = event.which || event.keyCode;
        var currentTime = player.currentTime();

        if (keyCode === 37) { // 左键
            player.currentTime(currentTime - 1); // 快退1秒
        } else if (keyCode === 39) { // 右键
            player.currentTime(currentTime + 1); // 快进1秒
        }
    });
</script>

</body>
</html>
