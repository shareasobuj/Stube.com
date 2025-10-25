# Stube.com
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Stube.com</title>
<style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: Arial, sans-serif; background-color: #f9f9f9; }

    /* Header */
    header {
        background-color: #ff0000;
        color: white;
        padding: 10px 20px;
        display: flex;
        align-items: center;
        justify-content: space-between;
        position: sticky;
        top: 0;
        z-index: 100;
    }
    header h1 { font-size: 24px; }
    #searchBar {
        padding: 5px 10px;
        width: 300px;
        border-radius: 3px;
        border: none;
    }

    /* Layout */
    .container { display: flex; }
    nav {
        width: 200px;
        background: #fff;
        border-right: 1px solid #ddd;
        height: calc(100vh - 50px);
        position: sticky;
        top: 50px;
        padding-top: 20px;
    }
    nav a {
        display: block;
        padding: 10px 20px;
        color: #000;
        text-decoration: none;
        margin-bottom: 5px;
        border-radius: 3px;
    }
    nav a:hover { background-color: #eee; }

    main {
        flex: 1;
        padding: 20px;
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
        gap: 20px;
    }

    .video-card {
        background: white;
        border-radius: 5px;
        box-shadow: 0 0 5px rgba(0,0,0,0.2);
        overflow: hidden;
    }
    .video-card iframe { width: 100%; height: 200px; border: none; }
    .video-title { padding: 10px; font-weight: bold; font-size: 14px; }
</style>
</head>
<body>

<header>
    <h1>Stube.com</h1>
    <input type="text" id="searchBar" placeholder="Search videos...">
</header>

<div class="container">
    <nav>
        <a href="#">Home</a>
        <a href="#">Trending</a>
        <a href="#">Subscriptions</a>
        <a href="#">Library</a>
        <a href="#">History</a>
    </nav>

    <main id="videoContainer">
        <!-- ভিডিও কার্ড এখানে লোড হবে -->
    </main>
</div>

<script>
const videos = [
    { title: "Rick Astley - Never Gonna Give You Up", url: "https://www.youtube.com/embed/dQw4w9WgXcQ" },
    { title: "PSY - GANGNAM STYLE", url: "https://www.youtube.com/embed/9bZkp7q19f0" },
    { title: "Charlie Puth - We Don't Talk Anymore", url: "https://www.youtube.com/embed/3JZ_D3ELwOQ" },
    { title: "Smash Mouth - All Star", url: "https://www.youtube.com/embed/L_jWHffIx5E" },
    { title: "Ed Sheeran - Shape of You", url: "https://www.youtube.com/embed/JGwWNGJdvx8" },
    { title: "Maroon 5 - Sugar", url: "https://www.youtube.com/embed/09R8_2nJtjg" },
    { title: "Imagine Dragons - Believer", url: "https://www.youtube.com/embed/7wtfhZwyrcc" },
    { title: "Billie Eilish - Bad Guy", url: "https://www.youtube.com/embed/DyDfgMOUjCI" }
];

const container = document.getElementById('videoContainer');
const searchBar = document.getElementById('searchBar');

function displayVideos(videoList) {
    container.innerHTML = '';
    videoList.forEach(video => {
        const card = document.createElement('div');
        card.className = 'video-card';
        card.innerHTML = `
            <iframe src="${video.url}" allowfullscreen></iframe>
            <div class="video-title">${video.title}</div>
        `;
        container.appendChild(card);
    });
}

// প্রথম লোডে সব ভিডিও দেখানো
displayVideos(videos);

// সার্চ ফিল্টার
searchBar.addEventListener('input', () => {
    const filtered = videos.filter(v => v.title.toLowerCase().includes(searchBar.value.toLowerCase()));
    displayVideos(filtered);
});
</script>
