# 60-Second Eye Break

A 60-second eye-relaxation game for Hong Kong secondary students. Tired eyes get a break between classes.

Track: Healthcare & Environmental.

## Inspiration

Hong Kong secondary school runs as one 6-year system, Forms 1 to 6, ages about 12 to 18. Students read and stare at screens for hours a day. The Department of Health Student Health Service Myopia page (studenthealth.gov.hk, revised June 2022) says about 18% of 6-year-olds have myopia, rising to about 62% at age 12. The precise figures behind those rounded numbers are 18.3% and 61.5%, from a Hong Kong Polytechnic University study of 2,651 children screened in 2005-2010 (Lam et al., Ophthalmic Physiol Opt 2012). A Legislative Council question of 22 October 2025, citing Department of Health information for 2023-24, says 53.8% of Primary Six students wore glasses, and secondary students were higher, at 63%. Those are students wearing glasses, not a myopia rate. The Department of Health press release of 21 August 2025 tells students to follow the 20-20-20 rule, blink frequently, and keep the 30-40-50 distances: computer 50 cm, tablet 40 cm, smartphone 30 cm. The Student Health Service Myopia page adds: rest 20 to 30 seconds after every 20 to 30 minutes of screen use. None of these tell students what to do in those 20 to 30 seconds. This started as a Form 2 group project. I built it for all Hong Kong secondary students, not only Form 2.

Eye exercises do not cure myopia and do not improve eyesight. They relieve tired, dry eyes. Blinking restores the tear film, following a moving dot moves the eye muscles, and near-far switching relaxes the focusing muscle. The fatigue rating is self-reported comfort, not a vision test.

Sources:

- Department of Health, Student Health Service — Myopia: https://www.studenthealth.gov.hk/english/health/health_ev/health_ev_nea.html
- Lam et al., Hong Kong Polytechnic University, "Prevalence of myopia among Hong Kong Chinese schoolchildren", Ophthalmic Physiol Opt 2012: https://pubmed.ncbi.nlm.nih.gov/22150587/
- Legislative Council LCQ2, 22 October 2025: https://www.info.gov.hk/gia/general/202510/22/P2025102200673.htm
- Department of Health press release, 21 August 2025: https://www.info.gov.hk/gia/general/202508/21/P2025082100784.htm

## What it does

You tap once and a 3-2-1 countdown starts. There are no instructions to read first.

- Blink, 10 seconds. A large circle scales, you blink hard along with it and tap once per blink, about 5 forceful blinks.
- Follow the dot, 30 seconds. The dot moves up and down, side to side, diagonally, then in a figure-8. A star appears on the dot and you tap to catch it. The game counts stars caught and reaction time.
- Near / far, 20 seconds. You look at a real near object, then a real far object in the room. The screen only sets the rhythm, switching every 5 seconds, with a low sound for near and a high double sound for far. You tap nothing here. You look away from the phone.

You finish by tearing off a boarding-pass ticket to reveal the score: time, blinks, stars, fatigue before and after (1 to 5), and today's count. Then a 3-question quiz. The five daily rules sit up front: 20-20-20, palming, outdoor far-gazing, posture "three ones", screen distance 30 cm and over. English / Traditional Chinese toggle. No account, no camera, no eye-tracking.

## How we built it

One static HTML page, plain JavaScript, no backend, no framework, no new libraries. Students use school Wi-Fi and cheap phones, so the page has to load fast and run anywhere. Web Audio makes the sound cues, with no audio files. localStorage on the device holds the daily count. I designed this myself and wrote the code myself, in plain JavaScript. The look, the layout and the game are my own.

## Challenges we ran into

- The game told students to look away from the phone, then made them look back to tap. Near/far is now listen-and-look, with no tapping.
- Sound was too quiet on a phone speaker. The cues are louder and longer now, on two audio channels, with a test-sound button on the start screen and vibration as a backup.
- The dot and star looked bigger than they were because of glow. I measured the visual size, not the box size (dot 40px, star 44px).
- Dark mode was unreadable. It now uses a night palette of warm dark paper, cream text, and gold accents.

## Accomplishments that we're proud of

- The game is designed so a whole class can do one 60-second round together between lessons, with no teacher dashboard and no setup. No class has tried it yet, so this is a design claim, not a tested result.
- The tearable ticket at the end gives the score a physical feel.

## What we learned

- Students finish a 60-second game. They never open a longer programme.
- "Feels more comfortable" is an honest claim. "Vision improved" is not.

## What's next

- 8-10 real secondary students play once, record fatigue before/after and one line of feedback each. This is not a GenHack rule, only a way to raise Impact.
- Demo video (3 min or less).

## Built with

HTML, CSS, JavaScript, Web Audio, localStorage. No backend. Design and code are Anna's own.

AI tools: Muse (Ren).

## About me

TODO — Anna to fill in her own words: who she is, where she studies, why this is her community.

## How to use

Open `index.html` in a browser (or serve the folder with any static server). Tap START, play one 60-second round. A teacher can run one round with the whole class between lessons: say start, everyone does the three moves together, then class resumes. No teacher dashboard, no group account, no setup.
