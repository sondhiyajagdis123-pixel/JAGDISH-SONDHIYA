<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>मेरी वीडियो वेबसाइट</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f4f4f9;
            text-align: center;
            margin: 0;
            padding: 0;
        }
        header {
            background-color: #2c3e50;
            color: white;
            padding: 20px 0;
        }
        .video-container {
            margin: 40px auto;
            max-width: 800px;
            background: white;
            padding: 20px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
            border-radius: 10px;
        }
        video {
            width: 100%;
            border-radius: 8px;
            outline: none;
        }
        h2 {
            color: #333;
            margin-bottom: 15px;
        }
        p {
            color: #666;
            font-size: 16px;
        }
    </style>
</head>
<body>

    <header>
        <h1>माय वीडियो गैलरी</h1>
    </header>

    <div class="video-container">
        <h2>मेरा पहला वीडियो</h2>
        <!-- यहाँ 'src' के अंदर आपको अपने वीडियो का नाम डालना है -->
        <video controls>
            <source src="mera_video.mp4" type="video/mp4">
            आपका ब्राउज़र इस वीडियो प्लेयर को सपोर्ट नहीं करता है।
        </video>
        <p>यह मेरी वेबसाइट का पहला वीडियो है। इसे देखने के लिए प्ले बटन दबाएं!</p>
    </div>

</body>
</html>
