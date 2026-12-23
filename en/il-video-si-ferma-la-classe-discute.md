---
layout: post
lang: en
title: "The video stops, the class discusses"
date: "2026-10-21 12:00:00"
permalink: "/en/il-video-si-ferma-la-classe-discute/"
translation_of: "/il-video-si-ferma-la-classe-discute/"
ai_translated: true
original_url: "https://napo.medium.com/il-video-si-ferma-la-classe-discute-fdd2c50b424b"
render_with_liquid: false
tags: [scuola, education, quiz]
image: "/assets/images/qurioso/editor.jpeg"
---

**How a question during a course for teachers became Qurioso: quizzes with videos and questions, without the cloud, without accounts, without students' data floating around.**

During a course with some high school teachers, Linda came up with a request:

> *"Is there software that starts a video and stops it by itself to show students a question, so we can then discuss it in class?"*

She had been looking for it for a long time, without finding it. And I did not have a ready answer.

## What was missing

I know Mentimeter, Kahoot, Panquiz and the like: they run live quizzes, with leaderboards and scores.  
That specific combination - a video that pauses by itself, a question on the screen and a discussion in class - was not there.

Tools for inserting questions into videos do exist, such as [Edpuzzle](https://www.techlearning.com/how-to/what-is-edpuzzle-and-how-does-it-work) or [H5P Interactive Video](https://h5p.org/node/617). But they go through an account, an online platform or an LMS, and they are designed above all for each student to watch the video on their own.

Linda wanted something else: a single screen, the whole class in front of it, the video stopping and the question as a pretext to talk about it together.

## What if it worked without the cloud?

A thought came to me: what if it could be done without the cloud, without accounts, without the kids' data floating around?

At school, every new online service brings with it a registration, a privacy notice, minors' data on someone else's servers.  
I wanted a tool that a teacher could open and use right away, and that stayed under their control.

So, between Google AI Studio, Codex and Claude Code, I wrote the prompts and built Qurioso.  
It is open source, with an AGPL-3.0 licence, and the code is [on GitHub](https://github.com/napo/qurioso).

## How it works

You prepare the quiz, show it on the screen and choose how to collect the answers: together, with a single device, or each person from their own phone.

## 1. You prepare the quiz

Multiple-choice or true/false questions, with images from your computer or from Wikimedia Commons.  
If you want to accompany them with a video, you choose a file, a YouTube or Vimeo link, and set the points on the timeline where it should stop.

![The quiz editor with video and the pause points on the timeline](/assets/images/qurioso/editor.jpeg)

*The quiz editor with video: each orange dot is a point where the video will stop.*

## 2. In class, on a single screen

You project the quiz. The video starts and, at the chosen point, stops by itself: the question appears, with no time limit.

![The paused video shows a question to the class](/assets/images/qurioso/domanda.jpeg)

*The video has stopped at the first point: it is the class's turn.*

The class discusses it and the teacher selects the agreed answer. At that point Qurioso shows the correct one, and it is time to talk about it.

![The answer chosen by the class and the correct one](/assets/images/qurioso/risposta.jpeg)

*In orange the answer chosen by the class, with the check mark the correct one.*

## 3. Or, each person from their own phone

If you want everyone to answer on their own, you start Qurioso on your computer: there is an app for Windows, macOS and Linux that contains a small server.  
Students install nothing.  
They open their phone browser, scan the QR code or type in the address and PIN, then choose a nickname and an avatar.

![The teacher's screen with address, PIN, QR code and participants](/assets/images/qurioso/ingresso.webp)

*The teacher's screen before starting: address, PIN, QR code and who has already joined.*

Then the game goes on like this:

1. The question appears on the big screen, with the timer running. On the phone there are only letters and symbols: to read, you have to look at the board, not at the phone.
2. Each person taps their answer. When everyone has answered, or when the teacher closes the time, the screen shows how many chose each option.
3. The result arrives on the phone right away. After each question there is the partial leaderboard.
4. At the end, the podium and the full leaderboard, downloadable in CSV or JSON.

![The teacher's screen and a student's phone](/assets/images/qurioso/partecipanti.jpeg)

*On the left the teacher's screen, on the right a student's phone.*

![The screens on the student's phone](/assets/images/qurioso/telefono.jpeg)

From a student's phone: you join with PIN and nickname, choose the letter, see the result and, at the end, your own score.

![The distribution of answers for each option](/assets/images/qurioso/risultati.jpeg)

*After each question, how many answers for each option. It is time to ask why.*

![The final podium](/assets/images/qurioso/podio.jpeg)

The final podium.

## School network or Internet

By default everything goes through the local network. The teacher's computer acts as the server and the students' devices connect to the same Wi-Fi.

Sometimes, though, the network does not allow it: many guest networks isolate devices from each other. Or the students are at home. For these cases the desktop app can open a tunnel with Cloudflare: it generates a temporary public address on trycloudflare.com and the related QR code, without an account or any configuration. The game keeps running on the teacher's computer, but the traffic passes through Cloudflare's network.

The quiz and the video in these examples are built from the photo [Fimmvorduhals 2010 03 27 dawn.jpg](https://commons.wikimedia.org/wiki/File:Fimmvorduhals_2010_03_27_dawn.jpg) by Boaworm, CC BY 3.0.

## Where the data goes

In short:

- **No account.** Nobody registers, neither the teacher nor the students.
- **No installations for students.** The phone or computer browser is enough.
- **On the local network, the data stays at school.** Quizzes are saved on the teacher's computer and exported in JSON or in a ZIP backup. Nicknames and answers pass only through the school network.
- **With the tunnel, they pass through Cloudflare.** Qurioso saves nothing online, but for the whole game nicknames and answers transit over Cloudflare's network, and anyone with the link can open the page to take part. [Quick Tunnels](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/trycloudflare/) are meant for tests and demonstrations, with no guarantees of continuity. That is why the tunnel starts only if the teacher activates it, and it is best to use nicknames.

The only deliberate exception: YouTube or Vimeo videos require the Internet. If needed, you can use a video file from your computer.

## Try it

Maybe it will interest other teachers too. You can try it here, without installing anything: [qurioso.it](https://qurioso.it). For the networked quiz there is the version for Windows, macOS and Linux.  
If you want a [demo](https://qurioso.it/?app=classroom&quiz=tipi-di-vulcani) watch the volcanoes explained by geopop with Qurioso's questions ;)

![Geopop explains volcanoes and Qurioso asks the questions](/assets/images/qurioso/demo.png)

geopop explains volcanoes and qurioso asks questions

If you use it in class, tell me how it went: suggestions and reports are welcome [on GitHub](https://github.com/napo/qurioso).
