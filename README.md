# 🛣️ Road Lane Detection using OpenCV

This project implements a **road lane detection system** using **OpenCV** and **Python**. It processes video frames to detect lane lines, helping in the development of driver assistance systems and autonomous vehicles.

---

## 🚀 Features
- Detects lane lines in real-time video or recorded footage.  
- Uses **Canny Edge Detection**, **Region of Interest masking**, and **Hough Line Transform**.  
- Designed with modular functions for easy adaptation to new datasets or video inputs.  
- Built entirely in Python using **OpenCV** and **NumPy**.

---

## 🧠 Workflow
1. **Frame Capture** – Extract frames from a video file using `moviepy`.  
2. **Preprocessing** – Apply grayscale conversion, Gaussian blur, and edge detection.  
3. **Region Selection** – Mask the region of interest to focus on road lanes.  
4. **Line Detection** – Use the Hough Transform to detect and overlay lane lines.  
5. **Output Generation** – Combine processed frames into a final output video.

---

## 🧩 Technologies Used
- **Python**
- **OpenCV (cv2)**
- **NumPy**
- **MoviePy**
- **Pandas**

---

## 📂 Project Structure
