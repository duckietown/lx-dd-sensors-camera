# Answers: Duckiedrone camera learning experience

## Notebook 1: Looking at Camera Images

**How many numbers describe one image from the Duckiedrone's camera, and what does each one mean?**

**Where can the images of the Duckiedrone's camera be seen, and what does each view show of the
camera's stream?**

**What does a program on the Duckiedrone receive when the camera creates an image?**

**Why does one image message hold fewer numbers than the image has color values?**

## Notebook 2: Changing How the Camera Acquires Images

**Where does the program that operates the camera run, and which file sets how it acquires images?**

**Why is the lens focused before the camera is calibrated?**

**What does a longer exposure buy, and what does it cost when the Duckiedrone moves?**

**What changes in the image, and in each message, when the resolution changes?**

## Notebook 3: Camera Intrinsic Calibration

**Where does a point of the 3D world scene "land" in the image, and why can a single image not tell
how far away it actually is?**

**What do the numbers of the camera matrix mean, and why are they different for every camera?**

**Why do straight lines bend near the edges of the image (before calibrating the camera), and what
does "rectification" do?**

**How can a calibration be checked without knowing its true values?**

## Notebook 4: Camera Extrinsic Calibration

**How does the camera's mounting position affect where a pixel lands on the floor?**

**Why does knowing that a point lies on the floor make its distance measurable?**

**Which changes to the camera or the Duckiedrone call for a different floor map?**

**What can the checkerboard tell us about the accuracy of the map?**

## Notebook 5: Find the Duckie

**What does each notebook of this learning experience contribute to locating an object the camera
sees?**

**Why is a pixel turned into a direction before it is turned into a position?**

**Which pixel of an object gives its position on the floor, and why?**
