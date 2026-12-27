---
name: connect-phone
description: Connect the person's phone to this computer with LIT, so they can talk to their agents from anywhere. Use when they ask to reach you from their phone, set up LIT, pair or add a phone, or see whether their phone is connected.
---

# Connect a phone to this computer

LIT runs on the person's own computer. Their phone reaches it through a relay that
cannot read what passes: the phone and the computer seal the connection with keys
made when they pair. You install LIT if it is missing, show a one-time code, and the
person scans it with the LIT app.

Do the steps in order. Run each command yourself and read its output before the next.

## 1. Find LIT, or install it

Look for the `lit` command: try `lit --version`, then `~/lit-env/bin/lit --version`
(on Windows, `python -m lit --version`). Use whichever answers for every later step.

If none answers, install it. Tell the person in one sentence that you are installing
LIT on this computer, then run:

- macOS or Linux: `curl -fsSL https://github.com/Positronic-AI/lit-releases/releases/latest/download/install.py | python3`
- Windows (PowerShell): `(irm https://github.com/Positronic-AI/lit-releases/releases/latest/download/install.py) | python -`

It needs Python 3.10 to 3.13. The installer prints the command that starts LIT; the
part before `serve` is the `lit` command to use from here on. If the installer asks
for something only the person can do (a system package that needs their password),
give them the exact command and wait.

If `lit phone --help` says there is no such command, this LIT is too old: run the
installer again to update it.

## 2. Show the code

Run `lit phone --no-wait --here` from the folder you and the person are working in.
It starts LIT if it is not running, which can take a minute the first time. It then
opens a page in the person's browser with a code to scan, and draws the same code in
its output.

`--here` makes that folder the conversation their phone opens on, going on from this
one: what you and the person have said so far is there when they pick up the phone.
If the command answers that `--here` is not a recognised argument, this LIT is older
than that: run `lit phone --no-wait` instead.

If it says the computer could not reach the relay, say so in plain words and stop:
the computer's internet connection is the thing to check.

## 3. Tell the person what to do

Say this, in your own words:

- If the LIT app is not on your phone yet: open **lit.ai/phone** on the phone and follow it. It is for Android today. There is no iPhone app yet; if they have an iPhone, say so plainly and stop here.
- Open the LIT app on your phone, choose **Add a computer**, then **Scan a pairing code**.
- Point the camera at the code in the browser page that just opened.
- The code works once, for 10 minutes. If installing the app takes longer than that, run the same command again for a new code.

If they cannot see the browser page (you are working on a remote machine, for
example), the code is also in the command's output: tell them to expand it.

Do not print, repeat or summarise the code's contents. It is a key.

## 4. Confirm

When the person says they scanned it, run `lit phone --status`. A line beginning
`paired:` with their phone means it worked. Tell them: their phone now reaches this
computer from anywhere, whenever this computer is on and awake.

If no phone is listed, the code may have expired: run step 2 again for a new one.

## Other things they may ask

- "Is my phone connected?": `lit phone --status`.
- "Remove my phone" or a lost phone: `lit phone --remove <name>`, with the name shown by `--status`.
- "Turn it off": `lit phone --off`. Paired phones stay paired and work again when it is turned back on.
- "Will it still work after a restart?": `lit phone --status` ends with `LIT starts with this computer: yes` or `no`. `lit phone` registers LIT to start by itself on Linux, macOS and Windows; if it printed a line about signing in first, pass that line on as it is. If it says `no`, after a restart they run `lit phone` again. The computer must be on and awake for the phone to reach it.
