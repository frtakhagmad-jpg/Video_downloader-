<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Video Downloader</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background: #0f172a;
            color: white;
            text-align: center;
            padding: 50px;
        }
        .container {
            max-width: 500px;
            margin: auto;
        }
        input {
            width: 80%;
            padding: 10px;
            border-radius: 8px;
            border: none;
            margin-bottom: 10px;
        }
        button {
            padding: 10px 20px;
            border: none;
            border-radius: 8px;
            background: #22c55e;
            color: white;
            cursor: pointer;
        }
        button:hover {
            background: #16a34a;
        }
        video {
            margin-top: 20px;
            width: 100%;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>Video Downloader</h1>
    <input type="text" id="videoUrl" placeholder="Paste video URL here">
    <br>
    <button onclick="loadVideo()">Load Video</button>
    <button onclick="downloadVideo()">Download</button>

    <video id="videoPlayer" controls></video>
</div>

<script>
    function loadVideo() {
        const url = document.getElementById("videoUrl").value;
        const video = document.getElementById("videoPlayer");

        if (url) {
            video.src = url;
        } else {
            alert("Please enter a video URL");
        }
    }

    function downloadVideo() {
        const url = document.getElementById("videoUrl").value;

        if (!url) {
            alert("Enter a video URL first");
            return;
        }

        const a = document.createElement("a");
        a.href = url;
        a.download = "video.mp4";
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
    }
</script>

</body>
</html># Video_downloader-
Download videos from social media 
