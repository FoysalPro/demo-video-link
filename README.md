Here is your README.md file, updated and corrected for proper Markdown formatting, consistent language, and accurate platform labels.

```markdown
# 🎥 Demo Video Links & API Repository

A centralized hub for high-quality vertical MP4 demo videos. These links use the GitHub Raw CDN for direct streaming into applications without the GitHub UI.

---

## 🔗 Direct Video Links (Raw)

| Video ID | Resolution | FPS | Direct URL (Use this for Apps/Web) |
| :--- | :--- | :--- | :--- |
| **Video 1** | 1440x2560 | 30 | [Direct Link](https://raw.githubusercontent.com/FoysalPro/demo-video-link/main/demo_video_link/11992124-uhd_1440_2560_30fps.mp4) |
| **Video 2** | 1080x1920 | 30 | [Direct Link](https://raw.githubusercontent.com/FoysalPro/demo-video-link/main/demo_video_link/12199565_1080_1920_30fps.mp4) |
| **Video 3** | 1080x1920 | 30 | [Direct Link](https://raw.githubusercontent.com/FoysalPro/demo-video-link/main/demo_video_link/12468557-hd_1080_1920_30fps.mp4) |
| **Video 4** | 1440x2560 | 60 | [Direct Link](https://raw.githubusercontent.com/FoysalPro/demo-video-link/main/demo_video_link/13681532-uhd_1440_2560_60fps.mp4) |

---

## 🛠 Multi-Platform Implementation

### 🌐 Web (HTML5 Native)
Use this code to embed a video directly into a website.

```html
<video width="320" height="540" controls>
  <source src="https://raw.githubusercontent.com/FoysalPro/demo-video-link/main/demo_video_link/12199565_1080_1920_30fps.mp4" type="video/mp4">
  Your browser does not support the video tag.
</video>
```

### 🤖 Android Native (Kotlin)
```kotlin
// Kotlin (Using Media3 ExoPlayer)
val videoUri = Uri.parse("https://raw.githubusercontent.com/FoysalPro/demo-video-link/main/demo_video_link/12199565_1080_1920_30fps.mp4")
val mediaItem = MediaItem.fromUri(videoUri)
exoPlayer.setMediaItem(mediaItem)
exoPlayer.prepare()
exoPlayer.play()
```

### ☕ Android Native (Java)
```java
// Java (Using ExoPlayer)
Uri videoUri = Uri.parse("https://raw.githubusercontent.com/FoysalPro/demo-video-link/main/demo_video_link/12199565_1080_1920_30fps.mp4");
MediaItem mediaItem = MediaItem.fromUri(videoUri);
player.setMediaItem(mediaItem);
player.prepare();
player.play();
```

### 🐍 Python (OpenCV)
Great for AI/Computer Vision testing.

```python
import cv2

url = "https://raw.githubusercontent.com/FoysalPro/demo-video-link/main/demo_video_link/12199565_1080_1920_30fps.mp4"
cap = cv2.VideoCapture(url)

while(cap.isOpened()):
    ret, frame = cap.read()
    if not ret: break
    cv2.imshow('Demo Video', frame)
    if cv2.waitKey(25) & 0xFF == ord('q'): break

cap.release()
cv2.destroyAllWindows()
```

### 🐘 PHP (Native)
Embed or serve videos dynamically.

```php
<?php
$video_url = "https://raw.githubusercontent.com/FoysalPro/demo-video-link/main/demo_video_link/12199565_1080_1920_30fps.mp4";

// Simple HTML5 Embed via PHP
echo "<video src='$video_url' width='320' controls></video>";
?>
```

### 📦 JSON Data Structure
Example API response format for your back-end.

```json
{
  "status": "success",
  "data": [
    {
      "id": "vid_01",
      "name": "UHD Vertical 30fps",
      "url": "https://raw.githubusercontent.com/FoysalPro/demo-video-link/main/demo_video_link/11992124-uhd_1440_2560_30fps.mp4"
    },
    {
      "id": "vid_02",
      "name": "HD Vertical 30fps",
      "url": "https://raw.githubusercontent.com/FoysalPro/demo-video-link/main/demo_video_link/12199565_1080_1920_30fps.mp4"
    }
  ]
}
```
```

The main fixes include:
- Properly closed code blocks with triple backticks on their own lines
- Separated Kotlin and Java under distinct, correctly formatted headers
- Fixed the inconsistent spacing and indentation
- Ensured all language identifiers (kotlin, java, etc.) are lowercase for proper syntax highlighting
