# Student Guide

This guide walks through creating your account, preparing an `.stl` model on the 3D build plate, slicing it, and submitting or requesting approval for a print job.

## 1. Create an Account or Sign In

![Print-Web sign-in screen](https://raw.githubusercontent.com/yashTheBabyDragon/GGPrint-Web/main/docs/images/login.png)

You can switch the interface language (English or French) and toggle light or dark mode from the top-right corner of the sign-in screen or the navigation bar.

### Activating a New Student Account

1. Open the **Create account** tab on the login page.
2. Enter your 7-digit **DA number**. Print-Web checks whether your DA is already in a class roster or on the lab whitelist.
   * If your DA is found in a roster, your account activates immediately when you submit the form.
   * If your DA is not in a roster yet, select your **Responsible teacher** from the dropdown. Your account stays pending until that teacher approves it.
3. Enter your **Full name** and a **Password** (minimum 4 characters), then click **Activate account**.

### Signing In

On the **Sign in** tab, enter your 7-digit DA number (or username/email for staff accounts) and password, then click **Sign in**.

## 2. Prepare a 3D Model

![Print-Web 3D workspace](https://raw.githubusercontent.com/yashTheBabyDragon/GGPrint-Web/main/docs/images/workspace.png)

### Select a Printer and Filament

1. Under **Printer & filament** in the left panel, choose an enabled printer. Printers show their build volume, current status (`Idle` or `Printing`), and queue count.
   * If a printer is marked `Printing`, you can still position and slice your model, but **Send to printer** stays disabled until the printer is idle.
   * Standalone printers let you slice and download `.gcode` without sending to FDM Monster.
2. Under **Loaded filament**, select the filament loaded on the printer (or the specific MMU slot on multi-material printers).

### Upload and Position Your Model

1. Drag an `.stl` file onto **Drop an .stl file** (or click to browse), or pick a built-in file under **Sample model** and click **Load**.
2. On import, Print-Web automatically places the model's most stable flat face on `Z = 0`.
3. Use the toolbar above the 3D viewport to adjust placement:
   * **Move** drags the model along X, Y, or Z on the bed (with **On bed** locking Z to the build plate).
   * **Rotate** adjusts X, Y, or Z rotation, with **0°** to reset.
   * **Lay on face** highlights flat faces on the mesh; click any white face to snap it flat onto the build plate.
   * **Scale** resizes the model (keep **Uniform** enabled for proportional scaling) and displays live **Size** dimensions.
   * **Auto-orient**, **Center**, and **View** reset orientation, center the part on the bed, or reset the camera.
4. Watch for the **Out of bounds** banner. If the model extends outside the printer's build volume, center or scale it down before slicing.

## 3. Slice and Inspect the Preview

1. Toggle **Supports (organic tree)** on or off (build plate only) in the **Estimate** section.
2. Click **Slice model**. When slicing completes, Print-Web displays estimated **Weight** (grams), **Time**, and **Layers**, along with your **Remaining budget** after this print.
3. Switch to the **Preview** tab at the top of the viewport to inspect toolpaths layer by layer:
   * Scrub the **Print layer** and **Move** sliders, or press **Play toolpath**.
   * Switch **Color scheme** between **Line type**, **Filament**, and **Speed**.
   * If you move, rotate, scale, or change support settings after slicing, an **Outdated** badge appears. Click **Re-slice** to update the estimate and preview.

## 4. Submit or Request Approval

If the job is within your limits, click **Send to printer** to queue it on the selected FDM Monster printer (or **Download G-code** on standalone printers).

If the job exceeds your active weight budget or maximum print duration, **Send to printer** is replaced by **Request approval**. Click it, confirm the assigned teacher (if you are enrolled in multiple classes), optionally add a short note describing your project, and click **Send request**.

## 5. Track Jobs, Budgets, and Notifications

![My Prints page](https://raw.githubusercontent.com/yashTheBabyDragon/GGPrint-Web/main/docs/images/my-prints.png)

Open **My Prints** from the top navigation bar to view your active weight budget, max print time policy, saved drafts, and job history.

Jobs in `Pending`, `Queued`, or `Printing` reserve their estimated grams against your active weight budget. When a print reaches `Completed`, `Cancelled`, `Failed`, or `Rejected`, those grams are refunded automatically.

Unsubmitted `Draft` and `Sliced` jobs can be reloaded into the workspace with **Load** or removed with **Delete** or **Clear drafts**. Unsubmitted drafts older than 24 hours are purged automatically, and signing out deletes your unsubmitted drafts.

Click **Cancel** on a `Pending`, `Queued`, or `Printing` job to stop it and refund its reserved weight.

Click the bell icon in the header to enable browser desktop notifications or configure a Discord, Slack, or custom webhook URL for print completion alerts.
