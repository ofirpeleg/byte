# Byte

I made Byte so I could learn security without forgetting it a week later.

It gives you one small idea a day. A short bit of text, a little picture, a real example, and one question. That is the whole thing. Then the idea comes back a few days later, and you have to say the answer in your own words before you get to see it. If you still know it, it waits longer the next time. If you don't, it shows up again tomorrow.

**[Open Byte](https://ofirpeleg.github.io/byte/)**

<p align="center">
  <img src="screenshots/today.png" width="195">
  <img src="screenshots/lesson.png" width="195">
  <img src="screenshots/question.png" width="195">
  <img src="screenshots/ideas.png" width="195">
</p>

## The idea

Most of what I read, I lose. Byte is built so that doesn't happen. Every idea has a ring. The ring is full when you know it, and it empties slowly over time. A question fills it back up. So really the app is just a pile of rings that you keep topped up, a couple of minutes a day.

There is never a wall of stuff to get through. One new idea, plus up to three old ones that are due. Four at most, ever.

## What is in it

112 small lessons, in four tracks:

- **Hacking.** The offensive side. Linux, networks, scanning, finding things out, breaking in, climbing to root, Windows.
- **Blue team.** The defender's side. Windows logs, Sysmon, PowerShell, the SIEM, catching phishing, cleaning up after an attack.
- **Crypto.** Keys, hashes, AES, TLS, signatures, certificates, and all the ways they quietly go wrong.
- **Real attacks.** The famous ones, from 1988 to this year. What happened, how it was actually pulled off, and what would have caught it.

Every lesson also has a harder question tucked behind it, for when you feel like actually thinking.

<p align="center">
  <img src="screenshots/attack.png" width="230">
</p>

## Small things I care about

- It works with no internet. Put it on your home screen and it just opens.
- Nothing leaves your phone. Your progress sits in the browser, and you can save it as a tiny file if you ever want to move it.
- Light by default. Dark and automatic live under **You**. The full ring takes a different colour each day of the week, just because it's nicer that way.

## Running it yourself

It is one self-contained HTML file. Open `Byte.html` and you are done. The source lives in `source/` if you want to poke at it, and `HOW-TO-DEPLOY.md` has the build and deploy steps.

Open it twice the first time, by the way. That is when it saves itself for offline.
