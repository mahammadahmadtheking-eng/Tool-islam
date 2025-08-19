# Tool-islam
Tool islam 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Islamic App Pro – Spiritual Tools & Image Optimizer</title>
  <meta name="description" content="Daily Quran verses, prayer times, and a free image compression tool. A spiritually inspired utility hub." />
  <meta name="keywords" content="Islamic app, Quran verse, prayer times, image compression, online image optimizer" />
  <meta name="author" content="Muhammad's Creative Studio" />

  <!-- Google AdSense -->
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js"></script>
  <script>
    (adsbygoogle = window.adsbygoogle || []).push({});
  </script>

  <!-- Arabic Font -->
  <link href="https://fonts.googleapis.com/css2?family=Amiri:wght@400;700&display=swap" rel="stylesheet">

  <style>
    :root {
      --main-color: #046A38;
      --accent-color: #D4AF37;
      --text-color: #333;
      --bg-color: #f5f5f5;
      --box-color: white;
    }

    body {
      font-family: 'Amiri', Arial, sans-serif;
      background: var(--bg-color);
      color: var(--text-color);
      max-width: 800px;
      margin: 0 auto;
      padding: 20px;
      line-height: 1.6;
    }

    .header {
      text-align: center;
      margin-bottom: 30px;
      border-bottom: 3px solid var(--accent-color);
      padding-bottom: 15px;
    }

    .content-box {
      background: var(--box-color);
      padding: 20px;
      border-radius: 10px;
      margin: 20px 0;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    button, .btn {
      background: var(--main-color);
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 5px;
      cursor: pointer;
      margin: 5px;
      display: inline-block;
    }

    .arabic {
      font-size: 24px;
      direction: rtl;
      color: var(--main-color);
      margin: 15px 0;
    }

    .audio-player {
      width: 100%;
      margin: 15px 0;
    }

    input[type="file"], input[type="range"] {
      width: 100%;
      margin: 1rem 0;
    }

    canvas {
      max-width: 100%;
      margin-top: 1rem;
      display: none;
    }

    .ads {
      margin: 2rem 0;
      text-align: center;
    }
  </style>
</head>
<body>

  <div class="header">
    <h1>📿 Islamic App Pro</h1>
    <p>Daily spiritual nourishment + creative tools</p>
  </div>

  <!-- Quran Verse Section -->
  <div class="content-box">
    <h2>Today's Quran Verse</h2>
    <div class="arabic" id="verse-arabic">بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ</div>
    <p id="verse-translation">In the name of Allah, the Entirely Merciful, the Especially Merciful.</p>
    <small id="verse-source">Surah Al-Fatihah 1:1</small>
    <audio controls class="audio-player" id="verse-audio">Your browser does not support audio</audio>
    <div>
      <button onclick="changeVerse()">New Verse</button>
      <button onclick="shareContent()">Share</button>
      <button onclick="playAudio()" class="btn">Play Audio</button>
    </div>
  </div>

  <!-- Prayer Times Section -->
  <div class="content-box">
    <h2>Prayer Times</h2>
    <p id="prayer-times">Loading prayer times for <span id="city-name">Mecca</span>...</p>
  </div>

  <!-- Image Compression Section -->
  <div class="content-box">
    <h2>🖼️ Image Compression Tool</h2>
    <label for="imageUpload">Upload Image:</label>
    <input type="file" id="imageUpload" accept="image/*" />
    <label for="qualityRange">Compression Quality: <span id="qualityLabel">0.8</span></label>
    <input type="range" id="qualityRange" min="0.1" max="1" step="0.1" value="0.8" />
    <button class="btn" onclick="compressImage()">Compress & Download</button>
    <canvas id="canvas"></canvas>
  </div>

  <!-- AdSense Slot -->
  <div class="ads">
    <ins class="adsbygoogle"
         style="display:block"
         data-ad-client="ca-pub-xxxxxxxxxxxxxxxx"
         data-ad-slot="1234567890"
         data-ad-format="auto"
         data-full-width-responsive="true"></ins>
    <script>
      (adsbygoogle = window.adsbygoogle || []).push({});
    </script>
  </div>

  <script>
    const appConfig = {
      verses: [
        {
          arabic: "بِسْمِ ٱللَّهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ",
          translation: "In the name of Allah, the Entirely Merciful, the Especially Merciful.",
          source: "Surah Al-Fatihah 1:1",
          audio: "https://verses.quran.com/AbdulBaset/mp3/001001.mp3"
        },
        {
          arabic: "ٱقْرَأْ بِٱسْمِ رَبِّكَ ٱلَّذِى خَلَقَ",
          translation: "Recite in the name of your Lord who created",
          source: "Surah Al-Alaq 96:1",
          audio: "https://verses.quran.com/AbdulBaset/mp3/096001.mp3"
        }
      ],
      city: "Mecca"
    };

    let currentVerseIndex = 0;
    const verseArabic = document.getElementById('verse-arabic');
    const verseTranslation = document.getElementById('verse-translation');
    const verseSource = document.getElementById('verse-source');
    const audioPlayer = document.getElementById('verse-audio');
    const prayerElement = document.getElementById('prayer-times');
    const cityElement = document.getElementById('city-name');

    function loadVerse(index) {
      const verse = appConfig.verses[index];
      verseArabic.textContent = verse.arabic;
      verseTranslation.textContent = verse.translation;
      verseSource.textContent = verse.source;
      audioPlayer.src = verse.audio;
    }

    function changeVerse() {
      currentVerseIndex = (currentVerseIndex + 1) % appConfig.verses.length;
      loadVerse(currentVerseIndex);
    }

    function playAudio() {
      audioPlayer.play();
    }

    function shareContent() {
      const verse = appConfig.verses[currentVerseIndex];
      const shareText = `${verse.arabic}\n${verse.translation}\n${verse.source}`;
      if (navigator.share) {
        navigator.share({ title: 'Quran Verse', text: shareText });
      } else {
        prompt("Copy this verse:", shareText);
      }
    }

    function updatePrayerTimes() {
      cityElement.textContent = appConfig.city;
      prayerElement.innerHTML = `
        <strong>${appConfig.city} Prayer Times:</strong><br>
        Fajr: 5:00 AM | Dhuhr: 12:30 PM<br>
        Asr: 3:45 PM | Maghrib: Sunset<br>
        Isha: 8:15 PM
      `;
    }

    // Image Compression Logic
    const imageUpload = document.getElementById('imageUpload');
    const qualityRange = document.getElementById('qualityRange');
    const qualityLabel = document.getElementById('qualityLabel');
    const canvas = document.getElementById('canvas');
    const ctx = canvas.getContext('2d');
    let img = new Image();

    qualityRange.addEventListener('input', () => {
      qualityLabel.textContent = qualityRange.value;
    });

    imageUpload.addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function(event) {
        img.src = event.target.result;
        img.onload = () => {
          canvas.width = img.width;
          canvas.height = img.height;
          ctx.drawImage(img, 0,[43dcd9a7-70db-4a1f-b0ae-981daa162054](https://github.com/Ronnie434/30-days-of-React/tree/22142106cb46f717a1259f84227cc90ed7fe50cc/02_Day_Introduction_to_React%2F02_introduction_to_react.md?citationMarker=43dcd9a7-70db-4a1f-b0ae-981daa162054 "1")[43dcd9a7-70db-4a1f-b0ae-981daa162054](https://github.com/TheSkinnyRat/skinnyrat/tree/7625385caf1861c034f7ea56ee3c67ce86527bfb/application%2Fviews%2Ffrontend%2Fpublic%2Fmenu%2Fsafelink.php?citationMarker=43dcd9a7-70db-4a1f-b0ae-981daa162054 "2")
