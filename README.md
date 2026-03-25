<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>Hệ thống bài giảng Vật Lí 11</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    display: flex;
    height: 100vh;
}

/* LEFT */
.left {
    flex: 3;
    background: #111;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
}

.video-wrapper {
    width: 90%;
    max-width: 900px;
    aspect-ratio: 16/9;
    background: black;
    border-radius: 10px;
    overflow: hidden;
}

iframe {
    width: 100%;
    height: 100%;
    border: none;
}

/* RIGHT */
.right {
    flex: 1;
    background: #f5f5f5;
    overflow-y: auto;
    border-left: 2px solid #ddd;
}

.right h3 {
    padding: 15px;
    margin: 0;
    background: #2c7be5;
    color: white;
}

.lesson {
    padding: 12px;
    border-bottom: 1px solid #ddd;
    cursor: pointer;
}

.lesson:hover {
    background: #e3f2fd;
}

.lesson.active {
    background: #bbdefb;
}
</style>
</head>

<body>

<div class="left">
    <h2 style="color:white;">ÔN TẬP VẬT LÍ 11</h2>

    <div class="video-wrapper">
        <iframe 
            id="videoFrame"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture"
            allowfullscreen>
        </iframe>
    </div>
</div>

<div class="right">
    <h3>Danh sách bài giảng</h3>

    <!-- VIDEO CỦA BẠN -->
    <div class="lesson" onclick="playVideo(this, 'https://www.youtube.com/watch?v=cF2hvbmOwDg')">
        Bài 1: Video của tôi
    </div>

    <div class="lesson" onclick="playVideo(this, 'https://www.youtube.com/watch?v=VM8caAiAg8Y')">
        Bài 2: Dao động điều hòa
    </div>

    <div class="lesson" onclick="playVideo(this, 'https://youtu.be/dQw4w9WgXcQ')">
        Bài 3: Phương trình dao động
    </div>

</div>

<script>
// LẤY VIDEO ID CHUẨN
function getVideoID(url) {
    try {
        let u = new URL(url);

        if (u.hostname.includes("youtube.com")) {
            return u.searchParams.get("v");
        }

        if (u.hostname.includes("youtu.be")) {
            return u.pathname.substring(1);
        }

        if (url.includes("embed/")) {
            return url.split("embed/")[1];
        }

    } catch (e) {}

    return null;
}

// CHUYỂN SANG EMBED (SẠCH)
function convertToEmbed(url) {
    let id = getVideoID(url);
    if (!id) return url;

    return "https://www.youtube.com/embed/" + id;
}

// PLAY VIDEO
function playVideo(element, url) {
    let iframe = document.getElementById("videoFrame");
    let embedUrl = convertToEmbed(url);

    iframe.src = embedUrl;

    document.querySelectorAll(".lesson").forEach(i => i.classList.remove("active"));
    element.classList.add("active");
}

// LOAD VIDEO CỦA BẠN NGAY TỪ ĐẦU
window.onload = function() {
    playVideo(
        document.querySelector(".lesson"),
        "https://www.youtube.com/watch?v=cF2hvbmOwDg"
    );
};
</script>

</body>
</html>
