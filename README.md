# Chicklets GIF Creator 🎬

A Python script that creates an animated GIF from a series of chicklet images.

## 📁 Files

- `create_gif.py` - Main Python script to create the animated GIF
- `chicklet1.png` - First frame image
- `chicklet2.png` - Second frame image  
- `chicklet3.png` - Third frame image
- `chicklet4.png` - Fourth frame image
- `chicklets.gif` - Generated animated GIF output

## 🔧 Requirements

Make sure you have Python installed, then install the required package:

```bash
pip install imageio
```

## 🚀 Usage

1. Make sure all 4 chicklet PNG images are in the same folder as the script
2. Run the Python script:

```bash
python create_gif.py
```

3. The script will generate `chicklets.gif` in the same directory

## ⚙️ How it Works

The script:
1. Imports the `imageio` library
2. Loads 4 PNG images (`chicklet1.png` through `chicklet4.png`)
3. Creates an animated GIF with:
   - **Duration**: 400 milliseconds per frame
   - **Loop**: Infinite loop (0 = continuous)
   - **Output**: `chicklets.gif`

## 🎯 Output

The generated GIF will continuously loop through the 4 chicklet images, creating a smooth animation effect.

## 📝 Code Overview

```python
import imageio.v3 as iio

filenames = ['chicklet1.png', 'chicklet2.png','chicklet3.png', 'chicklet4.png']
images = []

for filename in filenames:
    images.append(iio.imread(filename))
    
iio.imwrite('chicklets.gif', images, duration=400, loop=0)
```

---
*Created with Python and imageio* 🐍
