<!-- Cyber Fidget documentation - CC BY-SA 4.0 -->
# Set up your Fidget

After this page your Fidget has the latest firmware, it has a name, and (if you sign in) it is on WiFi and linked to your account, so games and apps you pick on the website reach it without a cable. You do this once, with a cable, and it takes a few minutes.

[Open the setup page](https://cyberfidget.com/my-fidget/){ .md-button .md-button--primary }

## What you need

- Your assembled Fidget, switched on (see the [Assembly guide](assembly/guide.md)).
- A USB-C cable that carries data. Some cables only charge, and they look the same.
- A computer with a [supported browser](../software/supported-browsers.md). A phone or tablet can't do the cable steps.
- For WiFi and linking: a GitHub account to sign in with, and a WiFi network the Fidget can join.

## 1. Open the setup page

On the computer, open [cyberfidget.com/my-fidget](https://cyberfidget.com/my-fidget/). The first time, it shows **Set up your Fidget**.

![The website's Set up your Fidget page: three numbered steps (plug your Fidget into this computer, press Connect below, give it a name) and the pink Connect button](../assets/media/set-up-connect.png){ width="600" }

## 2. Plug it in and press Connect

Plug the Fidget into the computer with the USB-C cable, then press **Connect**.

Your browser opens a small box asking which device to connect to. The box comes from the browser, not the website, and on many computers its title says the website **wants to connect to a serial port** - that's the browser's name for talking to a gadget over USB.

Your Fidget is listed by the name of its USB chip, **CP2102N USB to UART Bridge Controller**, not as "Cyber Fidget". On Windows it ends with a port number such as `(COM18)`, which differs from computer to computer. Select it, then press **Connect** in the box.

![The browser's device box: cyberfidget.com wants to connect to a serial port, with CP2102N USB to UART Bridge Controller entries listed and the first one highlighted](../assets/media/set-up-browser-chooser.png){ width="400" }

If the list is empty, or the box never opens, see [If something isn't working](#if-something-isnt-working).

## 3. Update it, if the page asks

The page checks which firmware (the Fidget's built-in software) it has. If there is a newer version, it says **There's a newer version for your Fidget**.

![The setup page saying There's a newer version for your Fidget: it has 1.3.2, the latest is newer, with Update and Not now buttons](../assets/media/set-up-update-offer.png){ width="556" }

Press **Update**. A Fidget without **Settings > Setup WiFi** and **Settings > Link** needs this update before it can use WiFi or be linked, so don't choose **Not now** if you want to add apps without the cable.

The update takes about a minute. Keep the cable plugged in until it finishes; the Fidget restarts by itself. Saved WiFi and settings are kept.

![The setup page while it updates: Updating your Fidget, a progress bar and don't unplug - it restarts by itself when done](../assets/media/set-up-updating.png){ width="596" }

## 4. Give it a name

Type a name and press **Save name**, or press **Skip** to keep the one shown. The name is how the website tells your Fidgets apart.

![The name box with My Fidget typed in, and the Save name and Skip buttons](../assets/media/set-up-name.png){ width="500" }

## 5. Sign in (optional)

Press **Sign in to use it without the cable** to sign in with GitHub. Signed in, the page walks you through steps 6 and 7.

![The Sign in to use it without the cable and Skip buttons](../assets/media/set-up-sign-in.png){ width="500" }

Press **Skip** to stay signed out. Everything keeps working over the cable: you plug in whenever you want to add or remove apps.

## 6. Set up its WiFi

On the Fidget, open **Settings** from the menu, then **Setup WiFi**.

![The Fidget's menu with Settings highlighted](../assets/media/device-menu-settings.png){ width="320" }
![The Fidget's Settings list with Setup WiFi highlighted, below Link, Updates and Awake & dev mode](../assets/media/device-settings-setup-wifi.png){ width="320" }

The Fidget makes its own small WiFi network and shows its name and password. Your Fidget's name and password differ from the ones in this picture.

![Setup WiFi screen: Join CyberFidget-0b50, Password, the 8 digits, and BACK to finish](../assets/portal/setup-wifi.png){ width="384" }

On your phone or computer, join that network with the password on the screen. A page opens where you pick your home WiFi and type its password. [Setting up WiFi](../firmware/web-portal.md#setting-up-wifi) has the details.

## 7. Link it to your account

On the Fidget, open **Settings > Link**. It shows a short code.

![The Fidget's Settings list with Link highlighted](../assets/media/device-settings-link.png){ width="320" }
![Settings > Link on a Cyber Fidget: Type this code at, a six-character code, cyberfidget.com/my-fidget/link and the Fidget's name](../assets/media/device-link-code.png){ width="384" }

Type the code into the website, then press **OK** on the Fidget to confirm. [Link your Fidget](../software/link-your-fidget.md) explains each screen.

## You're set up

Your Fidget is ready. From here:

- Browse [The Archives](https://cyberfidget.com/explore/) and send games and apps to it.
- [Explore what it can do](explore.md), with a few lines of code for each part.
- [Build your first app](first-app.md) in your browser.

## If something isn't working

| What you see | What to try |
| --- | --- |
| The browser's device box is empty | Try a different USB-C cable - many only charge. Try another USB port. Close any other tab that is using your Fidget. On Windows, install the [Silicon Labs USB driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads), then unplug the Fidget and plug it back in. |
| No device box opens, or the page says connecting over USB isn't available | This browser can't connect to USB devices. Your computer's ports are fine: open the page in a [supported browser](../software/supported-browsers.md) on a computer. |
| The page says **The Fidget changed - pick it again.** | Press **Connect** and select the Fidget again. |
| Your Fidget has no **Settings**, or no **Setup WiFi** or **Link** in it | Its firmware is older than those features. Do the update in [step 3](#3-update-it-if-the-page-asks), then look again. |
| Linking doesn't finish | See [If linking does not finish](../software/link-your-fidget.md#if-linking-does-not-finish). |
