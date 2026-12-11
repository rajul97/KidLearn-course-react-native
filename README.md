# KidLearn: Interactive Learning App for Kindergarten

**A React Native app with 70+ screens of lessons, quizzes and mini-games for Nursery, LKG and UKG children, in English and Hindi.**

![React Native](https://img.shields.io/badge/React_Native-0.73-61DAFB?style=flat-square&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind-RN-38B2AC?style=flat-square&logo=tailwindcss&logoColor=white)
![Platform](https://img.shields.io/badge/platform-iOS-lightgrey?style=flat-square&logo=apple)

---

## What's inside

| Area | Screens |
|---|---|
| **Classes** | Nursery, LKG and UKG tracks, each with English, Hindi, Maths and EVS |
| **Language** | A to Z, A–Z words, vowels and consonants, vocabulary, grammar, sentence game, Hindi *varnmala*, Hindi poems and stories, English stories, nursery rhymes |
| **Maths** | Number counting, maths concepts, maths quiz, shapes, currency, calendar |
| **World around us** | Animals, birds, mammals, reptiles, insects, aquatic life, dinosaurs, fruits, vegetables, transport, weather, my body, family, professions, habits |
| **India and the world** | National symbols, national holidays, freedom fighters, festivals, religions, flags of nations, seven wonders |
| **Games** | Tic-tac-toe, hangman, colour-fill, fruit and vegetable quiz, picture game, pre-writing practice |
| **App** | Splash, welcome, register and profile screens, game hub |

## Tech stack

React Native 0.73 · React Navigation (native stack) · Tailwind for React Native · React Native Paper, UI Kitten, RNE · react-native-svg, Animatable, Reanimated · react-native-game-engine · react-native-sound · Font Awesome icons

## Run it locally

```bash
git clone https://github.com/rajul97/KidLearn-course-react-native.git
cd KidLearn-course-react-native
npm install

# iOS (macOS + Xcode)
cd ios && pod install && cd ..
npx react-native run-ios
```

The repository includes the iOS project. For Android, generate the `android/` folder with a fresh React Native 0.73 template and copy `App.tsx` and `screens/` across.

## Project structure

```
KidLearn-course-react-native/
├── App.tsx          navigation stack
├── screens/         70+ lesson, quiz and game screens
├── ios/             native iOS project
└── tailwind.config.js
```

## What I learned

Designing for very young users: large touch targets, bright colour coding per subject, audio and pictures over text, and short game loops that keep attention.

---

**[Rajul Gupta](https://github.com/rajul97)** · Built while working as a React Native developer, 2024
