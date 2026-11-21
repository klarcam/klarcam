# Quick start: the KlarCam app

The app reads your camera and sends the processed picture to the virtual camera
**KlarCam**, which Zoom, Microsoft Teams, Google Meet in Chrome or Edge and other
apps can use. Every control is explained in the [parameter reference](parameters.md).

## 1. Install and start

1. Run `KlarCam-Setup-0.5.0.exe`. It installs for your Windows user, no admin rights
   needed. If you use OBS Studio, tick **Install the filter for OBS Studio**: the app
   setup includes the filter and replaces a filter-only install (**KlarCam Filter**).
2. Start **KlarCam** from the Start menu. Its window comes up at once with "KlarCam is
   starting: loading the graphics and the face tracking." On some laptops the face
   tracking needs about 15 seconds more; until then KlarCam finds no face.
3. KlarCam opens your camera (the one you used last, or the first one it finds) and
   registers the virtual camera **KlarCam** for your Windows user. The **Virtual
   camera** section then shows "Registered for this user".

## 2. Choose your camera

In the **Camera** section, choose the **Device** and a **Format**. 1080p or more works
best. **Refresh** lists cameras you plug in later.

## 3. Use it in your call app

In Zoom, Teams, Meet or any other app, choose the camera **KlarCam**. Once the app
reads it, the **Virtual camera** section shows "An app is receiving the camera".

- KlarCam has to run. Closing its window hides it to the tray, and the camera keeps
  working. To quit, right-click the tray icon and choose **Quit KlarCam**.
- In Teams, open Settings > Devices and switch off **Adjust brightness** and **Soft
  focus**; otherwise Teams adjusts the picture again after KlarCam. Your self-view in
  Teams is mirrored; the picture the others see is not.
- **Output size** (1920 x 1080 by default) reaches an app when it opens the camera
  again.

## 4. Pick a look

The bar at the top of the panel:

- **Output: Processed / Original** switches between the processed and the untouched
  camera picture, in the preview and on the virtual camera. The **B** key does the
  same.
- **Look: Natural / Stream** applies a built-in look. KlarCam starts with **Stream**.
- **Save...** stores the current settings in slot 1, 2 or 3; the numbered buttons
  bring them back.

A look also sets Exposure, Face light and Background vs. you, so choose the look first.

## 5. Fine-tune

- **Skin > Smoothing:** until the skin looks calm while the face keeps its shape.
  With a webcam, **Sharpen (edges)** at 0.2 to 0.3 is plenty: webcams already sharpen
  in the camera.
- **Lighting > Exposure (EV):** use it like the exposure compensation on a camera.
  Switch on **Automatic: hold the face level** only if your camera's own automatic
  exposure is off. Never run both. While the automatic runs, the slider is hidden and
  your face goes to **Face target p90 (IRE)**.
- **Lighting > Face light (EV):** lights your face like a lamp close to it and fades
  out over **Face light reach**.
- **Lighting > Background vs. you (EV):** stay within about half a stop (-0.5 to
  +0.5) and light the wall for the rest.
- **Lighting > Side light (shadow side):** off by default. It puts a soft stripe of
  light on the side of the cheek on the shadow side, for more shape; **Side light
  width** and **Side light position** move and widen it.
- **Far from the camera?** Tick **Auto frame (fill the frame with the face)** in the
  Framing section.

## 6. Free beta and newer versions

The **Status** section at the bottom of the panel reads under **Free beta**: "Free
beta: everything works until 31 Dec 2027, no key needed." There is nothing to enter.
With a license key from an earlier version, the heading reads **License** and the
line "Licensed to ...".

**Check for a newer version once a day** in the same section is on by default: the
app asks klarcam.com and sends only its version number. When there is a newer
version, "KlarCam x.y.z is available" appears with a **Download** button.

## Next

- [Every control explained](parameters.md)
- [Troubleshooting](troubleshooting.md), for example when the virtual camera does not
  show up
