<!-- Cyber Fidget documentation - CC BY-SA 4.0 -->
# Set up your Fidget

After this page your Fidget has the latest firmware and a name, and (if you sign in) it is on WiFi and linked to your account, so games and apps you pick on the website reach it without a cable. You do this once, with a cable, and it takes a few minutes.

[Open the setup page](https://cyberfidget.com/my-fidget/){ .md-button .md-button--primary }

## What you need

- Your assembled Fidget, switched on (see the [Assembly guide](assembly/guide.md)).
- A USB-C cable that carries data. Some cables only charge, and they look the same.
- A computer with a [supported browser](../software/supported-browsers.md). A phone or tablet can't do the cable steps.
- For WiFi and linking: a GitHub account to sign in with, and the name and password of your WiFi network.

### Check this browser

Open this page on the computer you'll use. This box asks the browser right now whether it can connect to your Fidget over USB:

<div class="cf-usb-check" data-cf-usb-check role="status" aria-live="polite">Checking this browser...</div>
<noscript>This browser check needs JavaScript. Use a computer with Chrome, Edge or Firefox for the cable steps.</noscript>

## 1. Open the setup page

On the computer, open [cyberfidget.com/my-fidget](https://cyberfidget.com/my-fidget/). The first time, it shows **Set up your Fidget**.

![The website's Set up your Fidget page: three numbered steps (plug your Fidget into this computer, press Connect below, give it a name) and the pink Connect button](../assets/media/set-up-connect.png){ width="596" }

## 2. Plug it in and press Connect

Plug the Fidget into the computer with the USB-C cable, then press **Connect**.

Your browser opens a small box asking which device to connect to. The box comes from the browser, not the website, and on many computers its title says the website **wants to connect to a serial port** - that's the browser's name for talking to a gadget over USB.

Your Fidget is listed by the name of its USB chip, **CP2102N USB to UART Bridge Controller**, not as "Cyber Fidget". On Windows it ends with a port number such as `(COM18)`, which differs from computer to computer. Select it, then press **Connect** in the box.

![The browser's device box: cyberfidget.com wants to connect to a serial port, with CP2102N USB to UART Bridge Controller entries listed and the first one highlighted](../assets/media/set-up-browser-chooser.png){ width="400" }

If the list is empty, see [If something isn't working](#if-something-isnt-working).

## 3. Update it, if the page asks

The page checks which firmware (the Fidget's built-in software) it has. If there is a newer version, it says **There's a newer version for your Fidget**.

![There's a newer version for your Fidget: it has 1.3.2, the latest is newer, with Update and Not now buttons](../assets/media/set-up-update-offer.png){ width="556" }

Press **Update**. The **Settings** menu with **Setup WiFi** and **Link**, which the rest of this page uses, comes with newer firmware: if your Fidget doesn't have them, don't choose **Not now**.

The update takes about a minute. Keep the cable plugged in until it finishes; the Fidget restarts by itself. Saved WiFi and settings are kept.

![Updating your Fidget, a progress bar and don't unplug - it restarts by itself when done](../assets/media/set-up-updating.png){ width="596" }

## 4. Give it a name

Type a name and press **Save name**, or press **Skip** to keep the one shown. The name is how the website tells your Fidgets apart.

![The name box with My Fidget typed in, and the Save name and Skip buttons](../assets/media/set-up-name.png){ width="500" }

## 5. Choose about usage data

The page may ask **Help improve Cyber Fidget?**: whether the Fidget shares a record of its health and use. It explains what is in the record and links to the details. Choose **Yes, share**, **No thanks** or **Skip for now** - setup goes on either way, and you can change your answer later on the Fidget.

![Help improve Cyber Fidget?: what the device health and usage record covers, with Yes, share, No thanks and Skip for now](../assets/media/set-up-usage.png){ width="600" }

## 6. Sign in (optional)

Press **Sign in to use it without the cable** to sign in with GitHub. Signed in, the page goes on to WiFi and linking. If you're already signed in, it goes straight there.

![The Sign in to use it without the cable and Skip buttons](../assets/media/set-up-sign-in.png){ width="500" }

Press **Skip** to stay signed out. Everything keeps working over the cable: you plug in whenever you want to add or remove apps. You're done; skip to [You're set up](#youre-set-up).

## 7. Set up its WiFi

Keep the Fidget plugged in. The page asks **Which WiFi should** (your Fidget's name) **use?** and lists the networks the Fidget can see.

1. Pick your home WiFi under **Pick your WiFi**.
2. Type its password in **WiFi password**. It goes to the Fidget only, not to the website.
3. Press **Save to** (your Fidget's name).

![Which WiFi should My Fidget use?: three networks to pick from, the WiFi password box, and the Save to My Fidget button](../assets/media/set-up-wifi.png){ width="556" }

The Fidget checks that it can join, then the page says it joined. Press **Next**.

![My Fidget joined HomeNetwork, the saved network, and the Next button](../assets/media/set-up-wifi-saved.png){ width="556" }

??? note "Network not listed? Set up WiFi from the Fidget's own screen"
    If your network isn't in the list, press **Network not listed? Use** (your Fidget's name)**'s own Setup WiFi instead** and use the Fidget's screen:

    1. On the Fidget, open **Settings** from the menu, then **Setup WiFi**.

        ![The Fidget's menu with Settings highlighted](../assets/media/device-menu-settings.png){ width="320" }
        ![The Fidget's Settings list with Setup WiFi highlighted](../assets/media/device-settings-setup-wifi.png){ width="320" }

    2. The Fidget makes its own small WiFi network and shows its name and password (yours differ from this picture). On your phone or computer, join that network with that password. A page opens with nearby networks listed; if it doesn't, browse to `http://192.168.4.1`.

        ![Setup WiFi screen: Join CyberFidget-0b50, Password, the 8 digits](../assets/portal/setup-wifi.png){ width="384" }

    3. Pick your home network, type **its** password, and select **Connect**. When the Fidget's screen says **BACK to finish**, press Back on the Fidget and confirm **Exit portal?**. It restarts.
    4. Put your phone or computer back on its usual WiFi, then press **Done - next** on the website.

    [Setting up WiFi](../firmware/web-portal.md#setting-up-wifi) has more detail.

## 8. Link it to your account

The page asks **Add** (your Fidget's name) **to your account?**

1. On the Fidget, open **Settings > Link**. It shows a six-character code.

    ![The Fidget's Settings list with Link highlighted](../assets/media/device-settings-link.png){ width="320" }
    ![Settings > Link on a Cyber Fidget: Type this code at, a six-character code, cyberfidget.com/my-fidget/link and the Fidget's identifier](../assets/media/device-link-code.png){ width="384" }

2. Type the code into the boxes on the website and press **Link my Fidget**.

    ![Add My Fidget to your account?: six boxes for the code and the Link my Fidget button](../assets/media/set-up-link.png){ width="556" }

3. The Fidget asks to link to your account (`Link to @<account>?`). Check it's your account and choose **OK**.

The website then shows the Fidget on your account. [Link your Fidget](../software/link-your-fidget.md) explains each screen, and what to do if a code expires.

## You're set up

Your Fidget is ready. From here:

- Browse [The Archives](https://cyberfidget.com/explore/) and send games and apps to it.
- [Explore what it can do](explore.md), with a few lines of code for each part.
- [Build your first app](first-app.md) in your browser.

## If something isn't working

| What you see | What to try |
| --- | --- |
| The browser's device box is empty | Try a different USB-C cable - many only charge. Try another USB port. On Windows, install the [Silicon Labs USB driver](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads), then unplug the Fidget and plug it back in. |
| The page has no **Connect** button and offers to set it up over WiFi from its own screen | This browser can't connect to USB devices. Your computer's ports are fine: open the page in a [supported browser](../software/supported-browsers.md) on a computer. |
| **We couldn't reach your Fidget** | Another tab or app may be using the Fidget: close it there. Check the cable is plugged in, then try again. |
| **The update didn't finish** | Check the cable is still plugged in, then press **Try again**. |
| **The Fidget changed - pick it again.** | Press **Connect** and select the Fidget again. |
| The page shows your Fidgets instead of **Set up your Fidget** (your account already has a Fidget) | Open [cyberfidget.com/my-fidget/?setup=1](https://cyberfidget.com/my-fidget/?setup=1). |
| Your Fidget has no **Settings**, or no **Setup WiFi** or **Link** in it | Its firmware is older than those features. Do the update in [step 3](#3-update-it-if-the-page-asks), then look again. |
| Linking doesn't finish | See [If linking does not finish](../software/link-your-fidget.md#if-linking-does-not-finish). |
