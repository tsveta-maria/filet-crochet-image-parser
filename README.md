# Image Parsing & Textual Instructions Generator for Filet Crochet 🧶💻

A Python-based computer vision pipeline that automatically parses filet crochet charts into row-by-row text instructions, eliminating the need to manually count boxes.

---

## 📋 Project Summary

* **Context (Problem):** Filet crochet is a technique where designs are created using a two-toned pixel art chart. The pattern consists of solid stitches (filled boxes) and open mesh spaces (blank blocks). Manually counting boxes and keeping track of the pattern row-by-row is incredibly time-consuming and prone to human error.
* **Technical Stack:** Python, NumPy, OpenCV, Matplotlib (Google Colab / Jupyter Notebook)
* **Solution: End-To-End Python Pipeline**
  * Loads image, converts to grayscale and omits whitespace around the chart.
  * To prevent image noise, a small region around each box center is taken and the color (pixel brightness) is sampled. Dark boxes are classified as filled (1) and white ones – as blank (0).
  * Resulting binary grid is encoded into clear text strings (e.g. 110001 to 2F – 3B – 1F).
  * To mimic real-life filet crochet technique, data is parsed in a bottom-up fashion, starting from the bottom row, and in every other row the sequence is reversed to simulate turning the work over (alternating right-side and wrong-side rows).
* **Validation:** Implemented a side-by-side Matplotlib plot where the generated grid can be visually compared directly against the original image.

---

## ⚙️ Customization: Inverting the Grid Logic

By default, the pipeline is programmed to process **dark blocks as filled stitches (`1`)** and **light/white spaces as blank/mesh spaces (`0`)**.
### How to adapt the code for the opposite logic:
If you are working with a chart where the **dark boxes represent the empty blank background** and the **white/light regions represent the filled stitches**, you can easily invert the logic: 

Navigate to **Section 4** in the notebook and modify the `if/else` statement inside the inner column loop to switch the appended binary values:

```python
# Change this original block:
if mean_pixel < 150:
    row.append(1) # Filled Box
else:
    row.append(0) # Blank Box

# To this inverted block:
if mean_pixel < 150:
    row.append(0) # NOW: Blank Box
else:
    row.append(1) # NOW: Filled Box
```

No other changes to the code are required.

---

## 🎯 User Guide

You can test this pipeline either by using the provided 20x20 demo pattern in the repository or your own custom filet crochet patterns.

❗ When using your own pattern, keep the following in mind:

1. **Cut Any External Diagram Graphics:** The image must **only** contain the grid pattern itself (e.g. no row/column index numbers or text). Do not worry about whitespaces around the grid as the code automatically crops them.
2. **Beware of Watermarks:** Watermarks can distort pixel brightness calculations, occasionally causing false-filled or false-blank box outputs. Always refer to the visual dashboard and compare the output grid against your original pattern. If a watermark has distorted a cell, you can simply fix that with any basic image editing software (such as Photoshop or MS Paint) and paint over with the corresponding color **directly inside the center of the affected box**. Because the code samples a 3x3 pixel area around the box center, this will guarantee an accurate result.

## 🚀 How to Run the Project:

1. **Download the Notebook:** Click on the `filet_crochet_parser.ipynb` file listed in this repository and then click the **"Download raw file"** button (right side of the code header panel) to save the file to your computer.
2. **Open Google Colab and Upload the File:** https://colab.research.google.com/
3. **Execute the Notebook:** Click on the **Play Button** to the left of the code to start the execution.
4. **Upload Pattern & Input Rows/Columns:** When the upload prompt appears, choose your image, and then input your total rows and columns into the terminal console box when prompted (if you’re using the demo pattern, it’s a 20x20 grid).

---

## 📊 Demo Output & Visual Validation Result

Below is a side-by-side validation test running the pipeline against the **20×20 pixel demo test chart** designed to verify the matrix slicing, thresholding, and bidirectional encoding logic:

![Validation Dashboard](demo_pattern_validation.png)

### Terminal Text Output:

When running this 20×20 demo matrix pattern through the Python pipeline, the script outputs the following structured textual instructions:

```text
========================================
FILET CROCHET WRITTEN PATTERN INSTRUCTIONS
     F = Filled Box, B = Blank Box      
========================================

Row 01 [RS (Right to Left)]: 20B
Row 02 [WS (Left to Right)]: 20B
Row 03 [RS (Right to Left)]: 5B - 1F - 8B - 1F - 5B
Row 04 [WS (Left to Right)]: 5B - 2F - 6B - 2F - 5B
Row 05 [RS (Right to Left)]: 3B - 1F - 2B - 8F - 2B - 1F - 3B
Row 06 [WS (Left to Right)]: 3B - 14F - 3B
Row 07 [RS (Right to Left)]: 4B - 12F - 4B
Row 08 [WS (Left to Right)]: 2B - 1F - 1B - 12F - 1B - 1F - 2B
Row 09 [RS (Right to Left)]: 2B - 16F - 2B
Row 10 [WS (Left to Right)]: 3B - 14F - 3B
Row 11 [RS (Right to Left)]: 4B - 12F - 4B
Row 12 [WS (Left to Right)]: 3B - 3F - 1B - 6F - 1B - 3F - 3B
Row 13 [RS (Right to Left)]: 3B - 1F - 4B - 1F - 2B - 1F - 4B - 1F - 3B
Row 14 [WS (Left to Right)]: 3B - 2F - 10B - 2F - 3B
Row 15 [RS (Right to Left)]: 3B - 4F - 6B - 4F - 3B
Row 16 [WS (Left to Right)]: 3B - 6F - 2B - 6F - 3B
Row 17 [RS (Right to Left)]: 4B - 2F - 2B - 1F - 2B - 1F - 2B - 2F - 4B
Row 18 [WS (Left to Right)]: 5B - 2F - 6B - 2F - 5B
Row 19 [RS (Right to Left)]: 6B - 2F - 4B - 2F - 6B
Row 20 [WS (Left to Right)]: 20B

========================================
```
