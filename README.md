# ASCII-image-converter
# 🎨 ASCII Image Converter

Transform your images into stunning ASCII art using Python, Streamlit, and Pillow.

Customize resolution, contrast, and brightness in real time to create detailed ASCII artwork directly in your browser.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white">
  <img src="https://img.shields.io/badge/Pillow-Image_Processing-blue?style=for-the-badge">
</p>

## 🖼️ Preview

<table>
<tr>
<th>Original Image</th>
<th>ASCII Art Preview</th>
</tr>
<tr>
<td><img src="ascii_art.py/test_image.jpeg" width="380"></td>
<td><pre>
@@@@@@@@*****************@@@@@@@@@@@@@@@@@@@
@@********************************@@@@@@@@@@
***************+++++++****************@@@@@@
*****++++++++++++++++::::+++**************@@
+++++++++++:::::::::::::..:++++************@
++++++:::::::::::::::+*+:.:::++++***********
+::::::::.........@@@@@@@@..::++++++********
::::::............*@@@@@@@+..::++++++*******
:::........      .*@@@@@@@*:..:::++++++*****
:........         @@@@@@@@+....::++++++*****
:.......          :.++*@@@*: ..::++++++*****
:........             @@@@   ..::+++++******
:..........         .+*@@@@:...::++++*******
:..........         @*@@@@@@.::::+++++******
...........         *@@@@@@@*::++++++++*****
:..........        *@@@@@@@@@++++++++++*****
::::........       @@@@@@@@@@++++++++*******
</pre></td>
</tr>
</table>

[View Full ASCII Output](ascii_art.py/ascii_image.txt)

## ✨ Features

- 🖼️ Supports JPG, JPEG, and PNG images
- ⚡ Real-time ASCII conversion
- 🎚️ Adjustable resolution from 50 to 400 characters
- 🔆 Brightness and contrast controls
- 🌙 Inverted colors for dark mode
- 👁️ Grayscale image preview
- 📋 Easily copy generated ASCII art
- 💻 Simple and interactive web interface

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| Streamlit | Interactive web interface |
| Pillow (PIL) | Image processing and manipulation |

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/priyanshu0p/ASCII-image-converter.git
```

### 2. Navigate to the project directory

```bash
cd ASCII-image-converter
```

### 3. Install dependencies

```bash
pip install streamlit pillow
```

### 4. Run the application

```bash
streamlit run ascii_art.py/app.py
```

Open the Local URL displayed in your terminal, typically:

```text
http://localhost:8501
```

## 🎮 Usage

1. Upload an image from your device.
2. Adjust the resolution using the sidebar.
3. Fine-tune brightness and contrast.
4. Enable or disable color inversion.
5. Copy your generated ASCII art and use it anywhere.

> **Tip:** Use a monospace font and disable word wrapping for the best results.

## ⚙️ Customization

| Parameter | Range | Default |
|-----------|-------|---------|
| Resolution | 50 – 400 | 150 |
| Contrast | 0.5 – 3.0 | 1.5 |
| Brightness | 0.5 – 2.0 | 1.0 |
| Invert Colors | On / Off | On |

## 🧠 How It Works

The converter processes images in five stages.

1. **Image Preprocessing** — Adjusts brightness and contrast.
2. **Image Resizing** — Resizes the image while compensating for character proportions.
3. **Grayscale Conversion** — Converts pixels into intensity values ranging from 0 to 255.
4. **Character Mapping** — Maps each pixel intensity to an ASCII character based on visual density.
5. **ASCII Rendering** — Arranges the characters into rows to reconstruct the image as text.

### Character Density

```text
Dark                                 Light
$@B%8&WM#*oahkbdpqwmZO0QLCJUYXzcvunxrjft...
```

The character mapping is reversed when dark mode is enabled.

## 📂 Project Structure

```text
ASCII-image-converter/
│
├── ascii_art.py/
│   ├── app.py              # Main application
│   ├── test_image.jpeg     # Sample input image
│   └── ascii_image.txt     # Sample ASCII output
│
├── CNAME
└── README.md
```

## 🔮 Future Improvements

- [ ] Download ASCII art as a TXT file
- [ ] Colored ASCII art
- [ ] Custom character sets
- [ ] Video-to-ASCII conversion
- [ ] Real-time webcam ASCII rendering
- [ ] Export ASCII art as an image

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

Feel free to fork this repository, make changes, and submit a pull request.

## 👨‍💻 Author

**Priyanshu Nagar**

[![GitHub](https://img.shields.io/badge/GitHub-priyanshu0p-181717?style=for-the-badge&logo=github)](https://github.com/priyanshu0p)

---

<p align="center">
  Made with Python, curiosity, and a love for ASCII art.
  <br><br>
  ⭐ Star this repository if you find it interesting!
</p>
