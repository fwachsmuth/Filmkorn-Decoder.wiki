# Getting started with Filmkorn Decoder

## Setup

After running the **Filmkorn Decoder Plugin Installer**, open Resolve, create a new project and give it a name. Before importing your scans, go to **Workspace → Scripts → Install Filmkorn Presets**. You only need to install the presets once.

![Install Filmkorn Presets in the Workspace menu](img/000-install-project-presets.png)

### If you use the Filmkorn Raw Scanner

Open **Project Settings** with **Shift–9** or click the little gear icon at the bottom right. Click **•••** at the top right, pick the preset that matches your film’s projection speed and your scan resolution, then choose **Load Preset**. Check the timeline and playback frame rates and click **Save**.

![Loading the Filmkorn preset for an 18 fps 4K scan in Resolve Studio](img/010-project-presets-menu.png)

> [!IMPORTANT]
> If you scanned with Filmkorn Raw Scanner firmware 1.0.0 or earlier, use the **Filmkorn DNG Tool** to correct the color tags before importing your DNGs. You only need to do this once per scan.
>
> [Mac (Apple silicon, ZIP)](https://github.com/fwachsmuth/Filmkorn-Raw-Scanner/releases/download/dng-tool-v0.1.2/Filmkorn-DNG-Tool-macOS.zip) · [Windows x64](https://github.com/fwachsmuth/Filmkorn-Raw-Scanner/releases/download/dng-tool-v0.1.2/Filmkorn-DNG-Tool-Windows-x64.exe) · [Windows ARM64](https://github.com/fwachsmuth/Filmkorn-Raw-Scanner/releases/download/dng-tool-v0.1.2/Filmkorn-DNG-Tool-Windows-ARM64.exe) · [Windows x86](https://github.com/fwachsmuth/Filmkorn-Raw-Scanner/releases/download/dng-tool-v0.1.2/Filmkorn-DNG-Tool-Windows-x86.exe)

### If you use another scanner

If your scanner gives you linear RGB, set the frame size and frame rate yourself. Then go to **Workspace → Scripts** and choose **Filmkorn Decoder - SDR**, **Filmkorn Decoder - HDR** or, in Studio, **Filmkorn Decoder - SDR + HDR**. These scripts set up color management and leave your frame size and speed alone.

![Filmkorn color management scripts in Resolve Studio](img/015-cm-presets.png)

## SDR and HDR

HDR video lets modern displays render highlights that look “whiter than white.” Think of a white shirt in the sun and the glint of sunlight on a chrome bumper. On an HDR display, like the Liquid Retina XDR display on a MacBook Pro, the glint can be much brighter than the shirt. If your scan captured that detail, HDR can give the film a wonderfully cinematic, projection-like look.

Both the free edition of DaVinci Resolve 21 and the paid Studio edition can grade and export SDR and HDR. You can use the same grade for both. The difference is how you switch between them.

| What you can do | Free | Studio |
|---|:---:|:---:|
| Grade and export SDR | ✅ | ✅ |
| Grade and export HDR with a supported codec | ✅ | ✅ |
| Preview HDR on a properly configured HDR display | ✅ | ✅ |
| Change the output color space manually in the same project | ✅ | ✅ |
| Keep both views ready to switch between with MultiMaster | ❌ | ✅ |

You don’t need an HDR display to render an HDR file. You do need one to judge how it looks. For HDR preview on a Mac or PC, enable HDR in your display settings where available. In Resolve, check **Preferences → System → General → Use 10-bit precision in viewers if available** and **Project Settings → Color Management → Display HDR on viewers if available**.

**Using the free version?** Pick **SDR** or **HDR** to suit the screen you’ll be grading on. To check the other version later, change just the output color space and gamma in **Project Settings → Color Management**. The Filmkorn presets use **Rec.709 Gamma 2.4** for SDR and **Rec.2020 ST2084 1000 nit** for HDR. You can keep your grade and render each version separately.

**Using Studio?** I highly recommend one of the **SDR + HDR** presets. On the Color page, open the **Trim ▼** menu next to **Clip ▼** above the nodes. Choose **SDR Rec.709** or **HDR 1000**. With these presets, **None** also shows the HDR version.

![Switching between HDR 1000 and SDR Rec.709 in the Trim menu](img/020-multimaster.png)

I usually prefer to grade in SDR because that’s how most people will see the film. Then I switch to HDR and am often happily surprised by how great it looks. :)

## Negative conversion

Import your scan, put it on a timeline and split the roll into scenes. Keep a few frames of blank film if you have them. You’ll see why in a minute.

On the **Color** page, select all the clips from one roll. Right-click a thumbnail, choose **Add into a New Group** and name the group after the roll. Now open **Effects** and search for **Filmkorn Decoder**.

![Finding Filmkorn Decoder in the Effects panel](img/025-find-plugin.png)

Above the nodes, switch from **Clip** to **Group Pre-Clip**. Drag the plugin onto the first node. This way, you convert every scene in the group at once. For calibration, use the original scans at full playback resolution. Put any cropping, rotation or noise reduction downstream of the Decoder.

![Dragging Filmkorn Decoder onto the first Group Pre-Clip node](img/027-drag-plugin.gif)

### Configuring the plugin

Choose **Filmkorn Raw Scanner** or **Custom Linear Input**, depending on your scan. Leave **Film type** set to **Negative**.

![Choosing the scanner input](img/030-select-scanner.png)

Ideally, the plugin has three things to work with.

1. The color of the negative’s mask.
2. A reference for uneven illumination, including any vignetting from the scanner lens.
3. A typical picture from the roll to set the initial brightness and color balance (the “base filtering”).

The easiest way to take care of the first two at once is to find a frame of unexposed, developed film from this roll. It might look like this.

![A blank frame of developed color negative](img/040-ffc-reference.png)

Park the playhead on that frame and click **Blank negative · draw area** (2).

If you don’t have a blank frame, look for a scan of the empty gate. You’ll often find one at the very end of a roll, just after the film ran out. In that case, click **Empty gate · draw area** (3).

![Film type and the two options for scanner correction](img/050-ffc.png)

If your lens, aperture, light source and framing are unchanged, you can reuse a matching lighting correction from a previous scan. An empty gate or a reused correction takes care of the lighting only. You still need the mask color from the current roll.

If you don’t have a reference, skip the scanner correction and [go straight to the conversion](#turning-the-negative-into-a-positive).

### Drawing the rectangle

If the viewer doesn’t let you draw, select **Open FX Overlay** from the **fx** menu at the bottom left of the viewer. Draw a broad rectangle where you’d expect the picture to be. Leave a little room around the edges to avoid wandering frame lines, dust chonkers, splices and the like.

![Drawing a rectangle inside the film edges](img/060-ffc-draw.png)

Check the selection, then click **Use this area**.

![Confirming the selected area](img/070-ffc-use.png)

The first thing you might notice is that the blank film now looks evenly lit. This is called *flat field correction*. It compensates for vignetting from the scanning lens, uneven lighting and even some kinds of dust on the sensor.

You can turn it off, but I highly recommend leaving it on. Watch the corners.

![The same frame with flat field correction off and on](img/080-ffc-before-after.gif)

### Turning the negative into a positive

If you measured a blank negative, you’ve already got the mask color. Otherwise, even a small patch of unexposed, developed film from this roll will do. If you find one, choose **Draw a small mask sample**, mark the patch and click **Apply mask only**.

Now find a picture that looks *kind of* correctly exposed. It doesn’t have to be perfect. Just avoid anything wildly over- or underexposed. Click **Enable Negative**. If you couldn’t sample the mask, choose **Estimate mask and enable Negative** instead.

![Enabling negative conversion on a typical picture](img/090-enable-negative.gif)

If you used a blank negative, look for three green check marks. ✅

Check a few scenes. If another picture looks more typical of the roll, park the playhead there and click **Use this as average frame**. This keeps your mask and lighting correction.

### Grading individual scenes

Switch from **Group Pre-Clip** back to **Clip** using the menu (1) or the little dots (2).

![Two ways to switch back to Clip](img/100-select-clip.png)

Now grade your scenes with your favorite tools. With the Filmkorn presets, you can treat the picture much like log video. I usually find everything I need in the Log wheels.

This frame only needed a bit of a contrast bump and a tad of white balance correction.

![Adjusting contrast and white balance for one scene](img/110-Clip-Grade.gif)

**Happy grading!**

## Support

Filmkorn Decoder is free and open source. If it helps you bring your films to a wider audience, *and* you can afford it, consider buying me a few meters of Super 8 film. 🎞️

That also motivates me to keep the plugin maintained. :)

[![Donate via PayPal](https://img.shields.io/badge/Donate-PayPal-0070BA?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.me/fwachsmuth)
