<!-- Cyber Fidget documentation - CC BY-SA 4.0 -->
# The class creature game

After this page you can collect students' creatures, publish a class game and help students play it in their browser or on a Cyber Fidget. For setting up and running the class, see [Host a class](host-a-class.md).

[Open the host page](https://cyberfidget.com/class/host/){ .md-button }
[Open the class game page](https://cyberfidget.com/class/game/){ .md-button }

## What the class makes

The game is an adventure built from classmates' drawings and creature personalities. Each run is for one sitting; leaving the app does not save the run for another visit. Students choose a creature to travel with, then find and befriend others across three areas.

- Finding creatures: a **Shy** creature needs a quiet approach. Tap the direction buttons to tiptoe; holding them runs. A **Zippy** creature needs a well-timed hello as it lands.
- **Duel**: use your companion's moves in a face-off. **Bonk** beats **Dash**, **Block** beats **Bonk**, and **Dash** beats **Block**.
- **Copy my lights**: watch the lights, then repeat the pattern with the direction buttons.
- **Keepers**: making three friends in an area wakes its Keeper. The three gifts help you cross the stream, see in the caves and reach the ending.
- **Bell**: bring it to the hilltop and ring it to finish the run, with the creatures you befriended.

The game uses twelve creatures in each run. Cyber Fidget supplies creatures to fill out a small class's game, plus the three Keepers. Finding and befriending a creature gets easier after unsuccessful attempts.

## Give a creature a personality

In **First light**, step 6, **Catch your creature**, students draw and name a creature, try catching it in the net, then give it a personality in their code.

| Choice in the lesson code | What it changes |
| --- | --- |
| `CREATURE_MEETS`: `DUEL` or `PATTERN` | How other players earn its trust: **Duel** or **Copy my lights**. |
| `CREATURE_HIDES`: `SHY` or `ZIPPY` | Whether players sneak up on it or meet it as it lands. |
| `creatureMight` | **Might**: makes Bonk hit harder and the light pattern longer. |
| `creatureShell` | **Shell**: makes Block bounce harder and allows fewer slips in the light pattern. |
| `creatureZip` | **Zip**: makes Dash hit harder and the lights flash faster. |

These code names are settings students edit in the lesson's starting app. Each stat (a number describing an ability) starts at 1. Students have five points to add, must use all five, and keep each stat between 1 and 5. The three final values add up to 8; for example, 3, 3 and 2.

Ask students to move one point from one stat to another and predict the effect. After building and running their lesson app, **Up** (top left) opens the stat card. It shows the three stats, their moves and the point budget. **Right** shows the creature's meeting and hiding choices; **Up** returns to catching. Have students check the card before sending their creature from the class game page.

## Publish the first edition

An edition is a numbered, built copy of the class game. Students' edits go into an edition when you publish it, rather than changing a game someone is already playing.

1. Find the **Class creature game** section in the host view, alongside or below **Shared screen** (on a narrow screen, choose the **Game** tab). The game starts at the creature step in your lessons. Students send their creatures from [the class game page](https://cyberfidget.com/class/game/).
2. Choose **Look at it** beside a creature. Check its name, maker name, every drawing frame and personality. **Approve** accepts it. You can also choose **Send it back** with a private **Ask for a change** note, or **Leave it out**.
3. Choose **Build and publish edition 1** after approving at least one creature. The host's browser builds the game, then the website checks and publishes it.

If a build or its checks fail, the edition is not published. When an edition is already available, it stays available after a failed build.

## Collect changes at a checkpoint

A checkpoint is a period when students can send changes for the next edition.

1. After publishing the first edition, choose **Open a checkpoint**.
2. Students edit their own creature, then open **Class game**. The page shows what would change. They choose **Send my changes**, or **No change this time**.
3. Review names and drawings waiting for you. Choices from the fixed personality lists go straight in when the creature's name, the maker's name and every drawing frame still match what you approved.
4. Choose **Close and build edition N**, where N is the next edition number. To end the checkpoint without publishing its changes, use **Close, change nothing** and confirm.

You can also use **Build and publish edition N** between checkpoints. Publishing does not interrupt a browser game or replace a game installed on a Cyber Fidget.

## Play, preview and install

Students use [cyberfidget.com/class/game/](https://cyberfidget.com/class/game/). They can choose **Play here**, **See the code**, or **Install edition N on my Fidget** when **Class installs** is on in **Class setup**. Installing needs a computer with a [supported browser](../software/supported-browsers.md) and a USB cable (Universal Serial Bus, the device's cable connection).

When another edition is published, students can choose **Finish my run first** before switching. An installed game changes when the student installs another edition. The page offers the latest available edition and the one before it. After the class ends, students can return with their class key to open the last edition.

The host has three controls beside the edition's download count:

| Control | What it does |
| --- | --- |
| **Open game** | Opens your **HOST PREVIEW** in a new tab. Play or install the published game without taking a student place or counting toward class downloads. |
| **Ask all to install** | Sends an announcement to class pages and the shared screen asking students to install that edition. If it would replace your announcement, you choose **Replace it** or **Keep mine**. It does not install on students' devices. |
| **Install here** | Opens a panel for installing the published edition on Fidgets plugged into your computer, one at a time. It appears when **Class installs** is on. |

In **Install here**, plug in one Fidget and choose **Install on this Fidget**. Read the result, unplug it, plug in the next and choose **Connect the next Fidget**. Choose **Done** when finished. These installs do not count toward class downloads.

A download count records downloads from class pages. It does not confirm that each student finished installing, or show what is currently on their Fidget.

### Choose what the shared screen shows

In the host view's **Shared screen** section (the **Screen** tab on a narrow screen), **Show** offers these choices after an edition is published:

| Choice or setting | What the room sees |
| --- | --- |
| **Lesson step** / **Welcome** | The current lesson step, or the welcome view for a class without lesson steps. |
| **Class game** | The published game playing on the shared screen. |
| **All creatures** | The edition's creatures together, at the same size. |
| **Checkpoint** | Checkpoint instructions and how many students have sent changes. Offered while a checkpoint is open, or while this view is still selected. |
| **Makers' names on the shared screen** | Shows or hides maker names on the shared screen. The game itself credits each maker. |
| **Show the code** | Shows code beside the game. This setting appears while **Class game** is selected. |

### Where students find the game

- In the class bar, **Class game** opens the game page. It appears when the class's lessons include the creature step, including before the first edition is published.
- The device rail, the panel beside the workspace, has a class game card. Its link reflects whether a game or checkpoint is available. It also offers **Install edition N on my Fidget** when allowed.
- Inside an editor, the **Class** menu includes **Class game**. During a checkpoint it reads **Class game - checkpoint open**.

## Editions and the backup catching game

The host's **Editions, taking one down, and the backup game** section starts closed. Open it to see who downloaded each edition or take an edition down. Taking one down prevents further opens and installs from class pages; it does not remove copies already on Fidgets.

Under **The backup game**, **Build the catching game instead** builds a net-catching game from the same approved creatures and puts it on the shared screen. This game does not use the creature personality choices. Students install the catching game themselves; games already installed stay as they are.

For families after the class: [Keep your class work](keep-your-class-work.md) shows how to install the game at home and keep a student's projects and creature drawing.
