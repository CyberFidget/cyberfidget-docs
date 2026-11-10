<!-- Cyber Fidget documentation - CC BY-SA 4.0 -->
# Battery data

Your Cyber Fidget keeps a device health and usage record: its battery readings and charging, when it started, slept and shut down, and its software version. It keeps this on the Fidget whether or not you share it. Sharing a copy with Cyber Fidget is your choice, and each Fidget has **one** setting for it, **Share battery data**:

- **On**: the Fidget's record is sent to Cyber Fidget.
- **Off**: nothing is sent.
- **Not set**: you have never chosen. It is treated as off.

It starts **off**. You can change it in three places: during the website's first-time setup, on the Fidget, and on **My Fidget**. They all change the same setting.

The [privacy page](https://cyberfidget.com/privacy/) describes what is kept and why.

## Share battery data (on the Fidget)

Open **Settings > Updates** and select **Share battery data: Off** to turn it on. When you turn it on, the Fidget explains:

> Share battery data. Daily at update checks: Battery readings and on/off/sleep events with times. No app content or WiFi names. Off anytime.

Press Enter or Back to close the explanation.

If you change the setting on the Fidget, the Fidget's own choice wins over an earlier request from the website. Turning sharing off always takes effect.

### When it sends

While **Share battery data** is on, the record is sent whichever way comes first:

- **When the Fidget is connected to the website** over a Universal Serial Bus (USB) cable, on **My Fidget** or in **Studio**. The browser reads the record from the Fidget and sends one copy.
- **At most once a day, when a [linked Fidget](link-your-fidget.md) checks for updates.** The Fidget sends the record itself.

When it is off, nothing is sent either way.

For the check-in route, the Fidget sends its record only when all of these are true:

- **Share battery data** is on.
- The Fidget is [linked](link-your-fidget.md) to an account.
- It has just finished a successful **automatic** check-in: the daily check-in while asleep, or the check-in at start-up (see [Updates](updates.md#when-it-checks)). Manual checks, Stay awake and Dev mode don't send it.
- The battery is at least 3.6 volts and 20 percent, the same limit automatic check-ins use.
- Its last accepted report was at least 21 hours ago.
- That check-in still has enough time left. The Fidget doesn't keep WiFi on longer just to send this.

So it sends at most about once a day. If a send fails, nothing is lost: the Fidget tries again at a later automatic check-in and sends everything the site has not yet accepted. The website accepts at most one new report from the same Fidget every 20 hours.

Each report starts with the **oldest** records the site has not accepted yet. A Fidget that was offline for weeks therefore catches up over a few daily reports instead of skipping its older records. The Fidget holds up to 3,072 records; if it goes long enough without sharing that older unsent records are overwritten, the next report says that some are missing.

### What is included

- **Battery records** added since the last report the site accepted, oldest first, up to 1,024 of them (more than a full day awake). Each has a record number, the battery voltage, charge percentage and charging rate, and what happened: a start, a daily check-in, a reading taken while awake, going to sleep, or a low-battery shutdown. Depending on the kind, it also holds why the Fidget woke, how many check-ins it has made, or how long it had been on.
- **Running totals**: how many times it has started and checked in, total time on, approximate charge cycles, the lowest and highest battery voltage seen, and how many records were written or lost.
- The Fidget's **device identifier** (12 characters derived from its hardware address), its hardware address itself, and its **firmware version**.
- The time it was sent, and whether this report is incomplete: older records were lost before they could be sent, or more are waiting for the next report.

Newer software can add more of the same kinds of information: restart and crash counts, memory card size, and which built-in apps, buttons and the slider get used. Each is listed in the firmware source before it is sent. Anything outside those kinds would be asked about again.

### What is not included

- Your apps, their code or files, and your Studio projects.
- WiFi network names or passwords.
- Your account. The Fidget proves it is a linked Fidget when it sends, but the website stores the report **by device identifier only**, not with your account.

### Turn it off

Open **Settings > Updates** and select **Share battery data: On** to turn it off. It stops future reports right away. Reports already sent are kept; to have them deleted, contact Cyber Fidget as described on the [privacy page](https://cyberfidget.com/privacy/).

**Reset to factory** on the Fidget, or **Erase everything and reinstall** on the website, erases the battery record on the Fidget and turns **Share battery data** back off. Reports already sent are not affected. See [Update or reset your Fidget](updating.md).

## On the website

You can set **Share battery data** from the website too. All of these change the setting stored on the Fidget.

- **First-time setup.** After you name your Fidget, an optional **Share usage data** step asks whether to turn sharing on. **Skip for now** leaves it unchanged.

    ![The Set up your Fidget steps with step 4, Share usage data (optional), open: the Help improve Cyber Fidget? question with Yes, share, No thanks and Skip for now](../assets/media/usage-share-setup.png){ width="640" }

- **When you connect over USB** on **My Fidget** or in **Studio**, the website may ask **Help improve Cyber Fidget?** if you have not chosen yet:

    > Would you share a device health and usage record from this Cyber Fidget? It covers things like battery and charging, when it's on or asleep, restarts, the software version, and how its built-in features get used. It never includes your apps' code, your designs or files, or WiFi names or passwords.
    >
    > We keep reports from the same Cyber Fidget together using a device identifier. This helps us improve the hardware and decide what to work on next.
    >
    > Your answer is saved on your Cyber Fidget. You can change it any time in its Settings > Updates ("Share battery data") or on My Fidget.

    ![The Help improve Cyber Fidget? question on a phone, with What is shared and What the device records links and the Yes, share and No thanks buttons](../assets/media/usage-share-question.png){ width="320" }

    The buttons are **Yes, share** and **No thanks**. Your answer is saved on the Fidget, so it applies on every computer and browser you use with it. Closing the question without answering saves nothing and sends nothing; it asks again on a later visit, never twice in the same browser session.

- **On My Fidget**, use **Usage sharing: On / Off / Not set** in the device panel. Over the USB cable the change is made on the Fidget straight away. For a [linked Fidget](link-your-fidget.md) you can also change it from your account without the cable. The Fidget switches the next time it checks in, and until then the page shows **Turning on: your Fidget will switch next time it checks in** (or **Turning off**, for turning it off).

    ![The My Fidget device panel for a Fidget that is not plugged in: Usage sharing shows OFF, with the note Turning on: your Fidget will switch next time it checks in](../assets/media/usage-share-pending.png){ width="300" }

If saving your answer on the Fidget fails, the page says **Couldn't save your choice. Try again.** and nothing is shared. If a share itself fails, the page says **Could not share the usage record this time.**

Cyber Fidget software that cannot save your choice on the Fidget has no setting to change. Until you update it, the website asks in the browser instead, and that answer belongs to that browser only.

Shares from the website do not need an account and are not linked to one either.
