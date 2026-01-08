<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Image Generator</title>

<style>
:root {
  --primary: #00f5ff;
  --bg: #0b0f1a;
  --card: rgba(255,255,255,0.08);
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: "Poppins", sans-serif;
}

body {
  background: radial-gradient(circle at top, #11152b, #050710);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  color: #fff;
}

.app {
  width: 95%;
  max-width: 420px;
  background: var(--card);
  backdrop-filter: blur(15px);
  border-radius: 18px;
  padding: 20px;
  box-shadow: 0 0 40px rgba(0,245,255,0.15);
}

h1 {
  text-align: center;
  font-size: 1.4rem;
  margin-bottom: 15px;
}

textarea {
  width: 100%;
  height: 90px;
  background: transparent;
  border: 1px solid var(--primary);
  border-radius: 12px;
  padding: 10px;
  color: #fff;
  outline: none;
  resize: none;
}

textarea::placeholder {
  color: #aaa;
}

button {
  width: 100%;
  margin-top: 15px;
  padding: 12px;
  background: transparent;
  color: var(--primary);
  border: 2px solid var(--primary);
  border-radius: 14px;
  font-size: 1rem;
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
}

button::after {
  content: "";
  position: absolute;
  inset: 0;
  background: var(--primary);
  opacity: 0.15;
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.3s ease;
}

button:hover::after {
  transform: scaleX(1);
}

button:active {
  transform: scale(0.96);
}

.loader {
  margin: 20px auto;
  width: 40px;
  height: 40px;
  border: 4px solid rgba(255,255,255,0.2);
  border-top: 4px solid var(--primary);
  border-radius: 50%;
  animation: spin 1s linear infinite;
  display: none;
}

@keyframes spin {
  100% { transform: rotate(360deg); }
}

img {
  width: 100%;
  margin-top: 15px;
  border-radius: 14px;
  display: none;
}

a {
  display: none;
  margin-top: 10px;
  text-align: center;
  color: var(--primary);
  text-decoration: none;
  font-size: 0.9rem;
}
</style>
</head>

<body>

<div class="app">
  <h1>AI Image Generator ✨</h1>

  <textarea id="prompt" placeholder="Describe your image..."></textarea>

  <button onclick="generateImage()">Generate Image</button>

  <div class="loader" id="loader"></div>

  <img id="result">
  <a id="download" download="ai-image.png">Download Image</a>
</div>

<script>
/* 🔑 PASTE YOUR OPENAI API KEY HERE */
const OPENAI_API_KEY = "PASTE_YOUR_API_KEY_HERE";

async function generateImage() {
  const prompt = document.getElementById("prompt").value;
  if (!prompt) return alert("Please enter a prompt");

  const loader = document.getElementById("loader");
  const img = document.getElementById("result");
  const download = document.getElementById("download");

  loader.style.display = "block";
  img.style.display = "none";
  download.style.display = "none";

  try {
    const response = await fetch("https://api.openai.com/v1/images/generations", {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": "Bearer " + OPENAI_API_KEY
      },
      body: JSON.stringify({
        model: "gpt-image-1",
        prompt: prompt,
        size: "1024x1024"
      })
    });

    const data = await response.json();
    const imageUrl = data.data[0].url;

    img.src = imageUrl;
    img.style.display = "block";

    download.href = imageUrl;
    download.style.display = "block";

  } catch (e) {
    alert("Error generating image");
  }

  loader.style.display = "none";
}
</script>

</body>
</html>
