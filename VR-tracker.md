# Full-body tracking with VIVE Tracker 3.0

How to pair VIVE Trackers with SteamVR, wear them, give each one a role, and use them in Unity.

Based on the video [FULL BODY TRACKING - VIVE Trackers 3.0](https://www.youtube.com/watch?v=W71A6mlV1Ww) by Naysy (March 2021, about 14 minutes), and [HTC's support pages](https://www.vive.com/hk/support/tracker3/category_howto/pairing-vive-tracker.html).

---

## What is a VIVE Tracker?

A small device that tells SteamVR its position and rotation, like a VR controller without the handle. You attach it to a body part or an object, and you can still hold your normal controllers.

| Use | Where the tracker goes |
|---|---|
| Moving an avatar's legs and hips (VRChat, Beat Saber) | Both feet and the waist |
| Kicking in games that support it (Blade & Sorcery) | Both feet |
| Bringing a real object into VR (a racket, a stick, a model) | On the object |
| Mixed-reality filming with a moving camera | On the camera |

## What you need

- A **PC** with **SteamVR**, and a PC VR headset.
- **SteamVR base stations** ("lighthouses"). The trackers can't work out their position without them.
- **One tracker per body part:** two for the feet, three for feet and waist.
- **One USB dongle per tracker**, so check how many USB ports are free.
- **Straps or mounts.** The box has only the tracker, a dongle, a dongle cradle and a USB-C cable. Nothing is included to attach the tracker to your body.

> **Meta Quest:** it is possible with the HTC base stations.

---

## Step 1 – Charge the trackers ➕

Charge each tracker with its USB-C cable. The light is **orange** while charging. When it is full, the light is **green** if the tracker is on, or **white** if it is off.

## Step 2 – Connect the dongles

1. Plug the USB-C cable into the **dongle cradle**, and the dongle into the cradle.
2. Plug the other end of the cable into the PC.
3. Wait for Windows to say the device is ready.
4. Repeat for each tracker.

> **Tip:** the cradle lets you place the dongle in the open, instead of behind the PC.

## Step 3 – Pair each tracker

Pair them **one at a time**.

1. Open **SteamVR**.
2. Open the menu, then **Devices › Pair Controller**.
3. If the tracker isn't listed, choose **I want to pair a different type of controller › HTC Vive Tracker**.
4. Hold the tracker's **Power** button for about 2 seconds. The light **blinks blue**.
5. Wait for a steady **green** light, then click **Done**.

A tracker icon appears in the SteamVR window.

> Pairing can be an issue, you may need to do it by hand from SteamVR and plug the tracker in with its cable.

## Step 4 – Attach the trackers

The tracker has a standard camera-type screw hole underneath, so many camera mounts fit.

- **Feet:** the presenter uses small 3D-printed plates held by the shoelaces. An ankle strap is another option.
- **Waist:** a belt with a mount.
- **Objects:** screw or strap it on firmly.

Tighten everything well: if the tracker wobbles, the avatar's foot wobbles too. Leave some space between your feet, as the trackers can knock into each other.

## Step 5 – Give each tracker a role

SteamVR needs to know which tracker is on which body part.

1. In SteamVR, right-click a tracker icon and choose **Manage Vive Trackers** (or **Settings › Controllers › Manage Trackers**).
2. Choose a role for each one: **Left Foot**, **Right Foot**, **Waist**…

> **Tip:** put a sticker (L, R, W) on each tracker, so that it always goes back to the same place.

## Step 6 – Test and calibrate

1. Put on the headset and check that each tracker moves with the right body part.
2. Start an application that supports trackers. Most ask you to stand straight with your arms out to calibrate.
3. If one leg looks longer than the other, or the height is wrong, check that the trackers are mounted the same way on both feet. Then run SteamVR's **Room Setup** again to reset the floor, and recalibrate.

---

## Using the trackers in Unity ➕

- Unity's OpenXR package has **no ready-made VIVE Tracker profile** that I could find. Developers use a small community script that adds one: see [this Unity discussion](https://discussions.unity.com/t/openxr-and-openvr-together/841675). Test it with your Unity version first.
- With SteamVR and OpenXR, each tracker is found **by its role**. That is why Step 5 matters. For example:
  - `/user/vive_tracker_htcx/role/left_foot`
  - `/user/vive_tracker_htcx/role/right_foot`
  - `/user/vive_tracker_htcx/role/waist`

Two assets in the [VRgarden library](https://rosovrgarden.github.io/vrgarden/) can help:

- **[OpenXR VR Motion Capture Animation Tool](https://assetstore.unity.com/packages/slug/214497)** (R1Tools): records full-body movement with VIVE Trackers and saves it as an `.anim` file.
- **[Final IK](https://assetstore.unity.com/packages/slug/14290)**: bends the avatar's knees, hips and elbows to follow the tracked points.

---

## Status light

| Light | Meaning |
|---|---|
| Green | Working normally |
| Blinking blue | Pairing |
| Blue | Connecting |
| Orange | Charging |
| Blinking red | Low battery |

## Troubleshooting

| Problem | Try this |
|---|---|
| The tracker doesn't appear in SteamVR | Update SteamVR, check that the dongle is plugged in, and pair again |
| Pairing doesn't work | Pair one tracker at a time; connect the tracker to the PC with its cable |
| The tracker turns off by itself | It stops after 5 minutes without movement, or if pairing takes more than 30 seconds. Change the delay in SteamVR: **Settings › Startup/Shutdown** |
| The feet are swapped | Swap the two roles in **Manage Trackers** |
| Legs have different lengths, or the height is wrong | Run Room Setup again, then recalibrate in the application |
| Tracking jumps or stops | Make sure the base stations can see the tracker; keep the play area clear |

> **How many?** HTC recommends no more than 9 trackers and 2 controllers in one play area.

## Is it worth it?

**Good points in the video:** compared with the previous tracker, version 3.0 is 33% smaller and 15% lighter, and its battery lasts 75% longer. The presenter hardly noticed them on her feet.

**Less good:** the price (USD 130 each in 2021, so about USD 400 for three), no straps in the box, and few games that support them. Decide what you want to use them for before you buy.
