# Honey Tilt

**Word pinball for ModRetro Chromatic and Game Boy Color.** Flip the ball into letter bumpers to spell a word, then sink it in the red BANK cup to score it. Each hive has seven letters, and the gold center belongs in every word.

**[Play in your browser](https://the-color-pages.github.io/your-honey-tilt/)** · [Download the Game Boy Color ROM](HoneyTilt/build/HoneyTilt.gbc?raw=true) · [Release notes](release-notes/v1.1.0.md)

## What's inside

- **Eight hives** of seven letters each, with 928 accepted words between them.
- **A daily hive** that turns over at midnight on the cartridge clock, with 366 hives of its own.
- **Live pinball** with a spring plunger, two scrolling decks, four flippers and a two-ball bonus for pangrams.
- **A bump and a tilt.** Shove the table to save a ball, but not too often.
- **A scramble** that moves the six outer letters to new bumpers.
- **Three ranks** for every hive: Hive Cleared, Gold Hive and Queen Bee. There is no time limit.
- **Auto-catch** for lining up one letter at a time, and **five display modes**. The cartridge remembers both.
- **A ledger** for each hive and an automatic save after every bank.

## First ball

Press Start, choose a hive with Left or Right, and press A. In **Live Pinball**, hold A to compress the spring and release to launch. The view follows the ball between decks while the scorecard stays at the top. D-pad Left controls both left flippers and A controls both right flippers. A drain keeps your word in progress.

The scorecard lists the seven letters and **BANK** in selection order. The `*` beside your draft marks the gold key, which every word must include. The `>` points to your current choice, even when its bumper is offscreen. Press Right or tap B to move forward, or press Down to go back.

A direct bumper hit always works when the matching lamp is lit. A flipper stroke that sends the ball back up also earns a **WILD**. Cross a starred gate to collect the selected letter. The check mark beside a bumper means you already collected that letter on this shot. Choose another letter or press either flipper to light it again.

Try **BALL** in Brass Arcade. Select B before launching and release A when **FULL** points to B. Releasing at **MID** reaches I. After B, collect the key A and then L. Flip to light L again for the second hit. Press Right once from L to select **BANK**. Follow the flashing arrows across the table to the lower left cup, or use a WILD gate showing a cup. Both routes require BANK. If another letter is lit the cup returns the ball without submitting.

| On the table | Game Boy | Keyboard |
| --- | --- | --- |
| Pull and release the plunger | Hold and release A | Hold and release Z or J |
| Both left flippers | D-pad Left | Left arrow or A |
| Both right flippers | A | Z or J |
| Light the next lamp | Right or tap B | Right arrow, or tap X or K |
| Light the previous lamp | Down | Down arrow |
| Bump the table | Up | Up arrow |
| Scramble the outer letters | Hold B | Hold X or K |
| Erase one letter / clear the word | Tap / hold Select | Tap / hold P or Shift |
| Pause, read the ledger or field guide, change modes | Start | Enter |

Either thumb can move the lamp, so you can hold a ball on one flipper and choose a letter with the other hand.

**Up bumps the cabinet.** A loose ball is shoved up the table and a little toward the nearer flipper. A mark beside your word shows a warm table, and two marks mean the next bump will tilt it. A tilt kills the flippers until the ball drains and costs you the word you were spelling. The table cools in about three seconds.

**Hold B for about a third of a second to scramble.** All six outer letters move to new bumpers and the ball is left alone. The gold letter and your word stay put, and the lamp follows its letter.

**Prefer auto-catch?** Choose it with Up or Down on the hive selection screen, or switch in the pause menu. A returning ball settles on a flipper. Use Left or Right to aim, Up for the required letter, Down for BANK and A to shoot. A bank shot in the gold timing zone adds two points, and a rim-out leaves the word on the table. Auto-catch keeps its own buttons: B erases, a tap of Select opens the ledger, and a hold of Select nudges and shuffles.

## Two decks and three gates

The shooter lane sends each ball up to three letter bumpers and a pair of flippers. The lower deck has four bumpers, including the gold key, and a second pair of flippers. Shoot back up from below to reach the top three letters again. For a cross-table shot, let the ball roll toward the tip of a flipper before you flip.

Look for the three gates under the upper middle bumper, beside the upper left flipper and above the lower right bumper. Each gate lights one pip next to the hive number. Cross all three to show **+2**. The next successful word takes the bonus and resets the lights. A drain or rejected bank keeps them.

**Center post.** Lighting all three gates also raises a post between the lower flippers. The first ball to hit it bounces back and uses up the post. The points stay lit even after a save.

**Spring save.** On the first ordinary drain of each word, watch the spring compress below the flippers. Tap A at **SPRING! TAP A NOW!** to jump straight back in. Release A before tapping. A miss gives you another serve with your draft intact. A tilt clears the draft and skips the spring.

## Pangram multiball

Bank a new word containing all seven letters in Live Pinball. The word and its points save immediately. Two balls launch together and the clock starts after **PANGRAM!**. Both pairs of flippers still use Left and A. Watch the lower ball. An arrow along the top edge marks the other one when it goes out of view.

Both balls collect nectar only. Each of the three gates adds one point once. A check replaces each collected drop. The round ends after 12 seconds, when both balls drain or as soon as you collect all three. The bonus saves then. A fresh ball waits in the shooter lane. Start pauses the clock. You can check the ledger and guide or change the display while paused. Choose another hive or change play modes after the bonus.

**Example.** PINBALLS in Brass Arcade scores eight letters plus seven for the pangram. Complete the gates before banking to make 17, then collect all three drops during multiball to finish with 20.

## Display modes

During regular play, press **Start**, then **Up twice** to highlight the current display mode. Press **Left** or **Right** to change it and see the new colors immediately. **A** also moves forward. Press **B** to resume. The cartridge saves the setting for the whole game, including the title screen.

| Mode | What to look for |
| --- | --- |
| Full Color | The original mint, gold and coral table |
| Grayscale | Gray tones with bright flippers and a darker center letter |
| Deuteranopia | Blue bumpers and an amber center letter |
| Protanopia | Teal bumpers and a bright yellow center letter |
| Tritanopia | Turquoise bumpers and a rose center letter |

Earlier **Black + White** saves open in **Grayscale**. In every mode, arrows point at the lit target and the HUD names the required center letter beside **KEY** in Auto-catch and beside `*` in Live.

## Daily hive

Press Left from the first hive, or Right from the last, to open the daily hive. There is a different hive for each of 366 days, each with seven letters, 20 to 50 words and at least one word that uses all seven.

On a cartridge with a clock, the game asks for the date and time once. Left and Right move between the fields, Up and Down change one, and A saves. From then on a new hive opens at midnight. Left and Right step back through earlier days, Up and Down move a week, and tomorrow stays closed. Select opens the clock again if it needs correcting.

With no clock, the same screen lets you choose any day and remembers the last one you played. The browser player takes the date from your device each time it starts, so there is nothing to set.

The daily hive keeps its own words, score and ranks for one day at a time. Starting a different day asks first, then drops the earlier day's game.

## Scorecard

| Word | Points |
| --- | --- |
| Four letters | 1 |
| Five letters or more | 1 per letter |
| Pangram, all seven letters | +7 |
| Three different nectar gates before banking in Live | +2 |
| Each distinct gate in pangram multiball | +1, up to +3 |
| Auto-catch bank shot near the center of the meter | +2 |

Each word scores once per hive. A word only counts once it's banked.

| Rank | Earned at |
| --- | --- |
| Hive Cleared | 15% of the hive's points |
| Gold Hive | 40% of the hive's points |
| Queen Bee | Every word in the hive |

The hive card shows your points against the hive's total and the next goal. The cartridge saves your banked words, score and last hive on its own.

## Get it running

- **Browser.** [Play Honey Tilt](https://the-color-pages.github.io/your-honey-tilt/) with the keyboard or touch controls. Saves stay in this browser.
- **ModRetro Chromatic or Game Boy Color.** Put `HoneyTilt.gbc` on a homebrew cartridge that supports MBC3 with battery-backed save RAM. A cartridge with a real-time clock turns the daily hive over by itself, and one without still plays every hive. Back up any save on the cartridge first, since writing a ROM can erase it.
- **Emulator.** Open `HoneyTilt.gbc` as a Game Boy Color game and turn on battery saves. Turn on the emulated cartridge clock if your emulator has one.

To run the browser player locally, serve the repository root with any static HTTP server, such as `python3 -m http.server`, and open `/web/`.

## License and credits

Gregory Stevens created Honey Tilt. The [MIT License](LICENSE) covers all original work in Honey Tilt, including the source and compiled code, tools, artwork, puzzles, text, screenshots and documentation.

The SCOWL word lists and other [third-party components](THIRD_PARTY_NOTICES.md) retain their own licenses.

Honey Tilt is one of the games in [The Color Pages](https://the-color-pages.github.io/the-color-pages/).
