# 🎬 Video Filter Web Application (Flask + FFmpeg + Python)

A powerful and flexible **web-based video processing application** built with **Flask** and **FFmpeg**, enabling users to upload videos, apply multiple **audio and video filters**, and stream the processed results directly.


<img width="1801" height="1071" alt="Image" src="https://github.com/user-attachments/assets/2368d36f-5250-4cd3-9f20-d26d93e740a8" />

---

## Features

This web app allows users to upload a video file and apply any combination of **audio** and **video** filters through a simple web interface.  
All processing is done on the server using FFmpeg and Python.

###  Audio Filters
- **Phone-like Filtering** — Simulates telephone sound quality using adjustable side gain and filter order.  
- **Car-like Filtering** — Simulates car audio effects.  
- **Denoise Delay** — Reduces background noise and adds delay effects.  
- **Voice Enhancement** — Improves clarity and presence of voice frequencies.  
- **Gain Compressor** — Applies compression and limiting to balance loudness.

<img width="773" height="326" alt="Image" src="https://github.com/user-attachments/assets/92ce6434-9cc4-4678-b603-f3103b41e54a" />

###  Video Filters
- **Frame Increase** — Increases video FPS for smoother motion.  
- **Upscale** — Increases video resolution with FFmpeg scaling algorithms.  
- **Grayscale** — Converts video to black and white.  
- **Color Inversion** — Inverts all video colors for creative effects.


<img width="773" height="448" alt="Image" src="https://github.com/user-attachments/assets/f95b42ed-4af8-478f-b855-855868eb993e" />

###  Additional Features
- Upload videos easily via web interface.  
- Combine **multiple filters** at once — the app automatically chains them in sequence.  
- All processing happens in the backend (`uploads/` directory).  
- Processed video is merged with its filtered audio automatically.  
- Play final video directly in browser without downloading.  
- Delete all uploaded/processed files with one click.

---

## 🧠 How It Works

1. **Upload a video** through the web interface.  
2. **Choose filters** to apply (both audio and video filters can be mixed).  
3. The backend extracts the **audio** and **video** tracks separately using **FFmpeg**.  
4. Each selected filter is applied sequentially to the extracted media files.  
5. Once all processing is done, the **audio and video are merged** back together.  
6. The resulting processed video can be streamed directly.

---


---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Aliyov/Audio-Video-Processing.git
cd Audio-Video-Processing/Video-Audio-Processing/
python3 -venv audioEnv
source audioEnv/bin/activate
python3 install -r requirements.txt
python3 app.py
```
After this step open browser and enter local server. Server info written in terminal.

<img width="1305" height="260" alt="Image" src="https://github.com/user-attachments/assets/3b15ebf3-2149-4c15-a8e2-ec4197237098" />
