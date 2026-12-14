DailySense (K9)

**A wearable preventive health tracker for dogs.** DailySense K9 learns each dog's normal heart rate, temperature, activity, sleep, and behavior, then flags lasting changes so owners can notice early signs of illness before symptoms are obvious.

> **Status:** MVP complete. Built as a semester project (Jan – May 2026). Not in active development.
> **Team:** 15 people across hardware, software, and design

---

## The problem

Most pet care is reactive: an owner notices something is wrong, then goes to the vet. Early warning signs are easy to miss, such as a resting heart rate creeping up over a week, more restless sleep, or a drop in activity without obvious limping.

DailySense K9 aims to catch these subtle changes early by comparing each dog to its own baseline instead of to a generic standard.

## How it works

### 1. The collar

A lightweight collar module with prototype-friendly sensors:

| Sensor | What it tracks |
|---|---|
| PPG optical sensor | Heart rate |
| IMU (accelerometer + gyroscope) | Activity, sleep movement, scratching, shaking, pacing |
| Temperature sensor | Skin and ambient temperature, for fever and heat-stress signals |

Built on Arduino, with Bluetooth Low Energy to connect to the owner's phone.

### 2. Detection: deviation from the dog's baseline

The system doesn't diagnose illness. It looks for meaningful changes from what's normal for that dog:

- **Build a baseline** from the first 7–14 days of data, by time of day.
- **Flag persistent changes,** not one unusual day.
- **Combine signals for confidence.** For example, a higher resting heart rate, less activity, and more disrupted sleep together suggest something may be off.

### 3. The app

- **Dashboard:** daily activity, rest, sleep, and vitals trends
- **Check-in alerts:** calm, non-alarming messages such as "Resting heart rate has been higher than normal for 3 days," rather than "Your dog may be sick"
- **Vet-ready export:** Planned a 7–30 day summary of trends, flagged changes, and owner notes to share with a veterinarian

## Key product decisions

- **Pivoted mid-semester** from monitoring for caregivers to monitoring pet health because there were logistial testing blockers. We redefined requirements, adjusted the roadmap, and realigned each subteam's deliverables.
- **Wellness insights, not diagnosis.** Alerts are worded to prompt a check-in rather than cause alarm, and the app makes clear it isn't a medical tool.
- **Supporting vets, not replacing them.** The export is designed to fit into an actual vet visit.

## Testing

A pilot with UC Berkeley Paws for Mental Health was planned as the next step.

## Repository structure

/frontend   – owner-facing mobile app (React Native with Expo, TypeScript)
/backend    – health data analysis and risk-prediction models (Python: pandas, scikit-learn)
/firmware   – collar hardware schematics (KiCad)

## Running the project

## Running the project

### Mobile app

Requires [Node.js](https://nodejs.org/) and the [Expo Go](https://expo.dev/go) app on your phone (or an iOS/Android simulator).

```bash
cd frontend
npm install
npx expo start
```

Scan the QR code with Expo Go to open the app, or press `i` (iOS simulator), `a` (Android emulator), or `w` (web browser).

### Risk-prediction models

Requires Python 3.14 and [pipenv](https://pipenv.pypa.io/).

```bash
cd backend
pipenv install
pipenv install scikit-learn notebook
pipenv run jupyter notebook
```

The model notebooks are in `backend/data/`. Note that `Final Dog Risk Prediction Models.py` is a Jupyter notebook saved with a `.py` extension, so rename it to `.ipynb` to open it in Jupyter.

## Team

**Ashley Iattoni** — Co-Project Manager: product strategy, feature prioritization, design direction, and development milestones, Yonatan Herrera, Miles Petrick, Clara Ng, Matthew Deng, Natalie Mai Phan, Navya Lella, Sora Sawa, Erick Hernandez Hidalgo, Josh Saldaña, Brian Abanise, Janice May Lin, Tyler Pak, Iris Wang, Kayla Choi, Rohan Kumar

## What's next

Calibrating for breed and size, supporting senior dogs, monitoring post-surgery recovery, and multi-dog households.

