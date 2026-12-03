# lumie buddy

> ### 📝 testers: [fill out the daily feedback form](https://forms.gle/uGwsyh7bCTzartZG7)
>
> two minutes, and be as harsh as you want. do it at the end of each day you use
> lumie, the honest stuff is what makes it better.

## install

it runs on a Mac with macOS 11 or newer, Apple silicon or Intel.

1. **have an older lumie buddy?** quit it first (click its icon in the menu bar, then quit)
   and drag it from **Applications** to the Trash. older versions can't update themselves.
2. go to [the latest release](https://github.com/Littlemowmow/lumie-buddy/releases/latest)
   and download **lumie-x.y.dmg** (the number changes).
3. open the downloaded file and drag **lumie buddy** into your **Applications** folder. if
   your Mac asks, choose **Replace**, not Keep Both.
4. open **Applications** and double click **lumie buddy**.

### the first time you open it

lumie buddy isn't signed by Apple yet, so the first time you open it your Mac says
*Apple could not verify "lumie buddy" is free of malware*. that's expected, and it only
happens once.

1. press **Done**. don't press Move to Trash.
2. right away, open **System Settings**, then **Privacy & Security**.
3. scroll **all the way down**, past the lists of apps, to the part called **Security**.
   you'll see *"lumie buddy" was blocked to protect your Mac*. press **Open Anyway**.
4. type your Mac password if it asks, then press **Open Anyway** again.

from then on it opens normally.

**don't see Open Anyway?** it only shows up for about an hour after your Mac blocks the
app. double click lumie buddy in Applications again, press Done, then go straight back to
Privacy & Security. still not there? open the **Terminal** app, paste this line, press
return, then open lumie buddy again:

    xattr -dr com.apple.quarantine "/Applications/lumie buddy.app"

## set it up

1. move your mouse to the notch at the top of your screen. a panel drops down.
2. sign in with your lumie account, or make one there.
3. to have lumie close distracting websites, install the lumie Chrome add-on from
   [lumielearn.com/addon](https://lumielearn.com/addon). without the add-on, lumie still
   runs your study sessions, but sites stay open.
4. if your Mac asks to let lumie buddy control your browser or other apps, press **Allow**.
   that is how it closes distracting apps and sites while you study, and only while you study.

## what is lumie buddy

lumie buddy is a small study companion that lives in your MacBook's notch. start a study
session, break it into steps, and a pixel elephant keeps you company. while you study, it
closes the apps and sites that pull you away.

![the lumie buddy welcome panel, dropped down from the notch](screens/welcome.png)

## what it does

- **study sessions with a timer.** pick what you're working on and a study-and-break
  rhythm. the countdown lives right in your notch, so you always know how long is left.
- **break the work into steps.** split a session into small steps and guess how long each
  takes. lumie learns whether your guesses are close, so planning gets easier.
- **closes what distracts you.** while a session runs, lumie quietly closes the apps and
  (with the free Chrome add-on) the websites that pull you away, and only while you study.
- **gentle breaks.** after each study block, lumie nudges you to stand up and get water,
  then starts the next block on its own.
- **study parties.** start a room and study alongside friends at the same time. it's
  body doubling, not a leaderboard race: you just see who else is heads-down right now.
- **a campus board.** see how many hours your school has studied this week, and where you
  land. only your friends ever see your name.
- **your week, your patterns.** a simple grid of when you studied, how your time guesses
  are trending, and progress toward small rewards.

no streaks, no shame, nothing red. a missed day is just a missed day.

## a quick look

**1. make an account.** move your mouse to the notch and a panel drops down.

![making a lumie account from the notch](screens/welcome.png)

**2. start a session.** say what you're working on and pick a study-and-break rhythm.

![the new study session screen](screens/start-session.png)

**3. while you study.** the timer and your steps stay in the notch. check off steps as
you go.

![a study session running, with steps and a countdown](screens/session-running.png)

**4. take a break.** lumie tells you when, and starts studying again on its own.

![the break screen](screens/break.png)

**5. see how it went.** at the end, lumie shows how long each step really took and asks
how the session felt. only you see this.

![the end-of-session summary](screens/session-done.png)

### study with friends

start a room and study together, or see who's heads-down right now.

![a study party with friends](screens/study-party.png)

see how your whole campus is doing this week.

![the campus board](screens/campus.png)

### your own patterns

a calm look at your week and your progress. no streaks to break.

![your week, a grid of study time](screens/your-week.png)

## updates

lumie buddy keeps itself up to date. you never download it again.

- once a day it quietly checks for a new version and installs it in the background.
- it never interrupts you. if you're in a study session, a study party, or looking at how a
  session went, it waits until you're between sessions, then updates.
- your account, your settings, and your study history all stay exactly as they were. it only
  swaps the app itself.
- nothing to click, nothing to re-install. no dragging to Applications again, no signing in
  again, and no "open anyway" a second time.
- the only sign anything changed is the version number ticking up in **me**, **settings**,
  **account**.

## remove it

quit lumie buddy from its menu bar icon, then drag it from **Applications** to the Trash.

## tell us what you think

you're one of our first testers, so the daily feedback form is the most useful thing you can
do: [fill it out here](https://forms.gle/uGwsyh7bCTzartZG7). bugs, ideas, things that felt
off, we want all of it, and the more honest the better. two minutes, as often as you like.
