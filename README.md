DailySense (K9)

**A wearable preventive health tracker for dogs.** DailySense K9 learns each dog's normal heart rate, temperature, activity, sleep, and behavior, then flags lasting changes so owners can notice early signs of illness before symptoms are obvious.

> **Status:** Completed semester project, Jan – May 2026 · Open Project, UC Berkeley
> **Team:** 15 people across hardware, software, and design

<!-- TODO: add a photo of the collar prototype and 1–2 app screenshots here -->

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

Built on [TODO: ESP32 / Arduino — confirm which you used], with Bluetooth Low Energy to connect to the owner's phone.

<!-- TODO: remove any sensor above that wasn't actually built. If the microphone was built, add it here. -->

### 2. Detection: deviation from the dog's baseline

The system doesn't diagnose illness. It looks for meaningful changes from what's normal for that dog:

- **Build a baseline** from the first 7–14 days of data, by time of day.
- **Flag persistent changes,** not one unusual day.
- **Combine signals for confidence.** For example, a higher resting heart rate, less activity, and more disrupted sleep together suggest something may be off.

### 3. The app

- **Dashboard:** daily activity, rest, sleep, and vitals trends
- **Check-in alerts:** calm, non-alarming messages such as "Resting heart rate has been higher than normal for 3 days," rather than "Your dog may be sick"
- **Vet-ready export:** [TODO: confirm built or planned] a 7–30 day summary of trends, flagged changes, and owner notes to share with a veterinarian

## Key product decisions

- **Pivoted mid-semester** from monitoring for caregivers to monitoring pet health because [TODO: the reason, e.g., what you learned that made pet health the stronger direction]. We redefined requirements, adjusted the roadmap, and realigned each subteam's deliverables.
- **Wellness insights, not diagnosis.** Alerts are worded to prompt a check-in rather than cause alarm, and the app makes clear it isn't a medical tool.
- **Supporting vets, not replacing them.** The export is designed to fit into an actual vet visit.

## Testing

[TODO: choose the option that's true and delete the other.]

- **If you ran a pilot:** Tested with [N] dog-owner pairs from UC Berkeley Paws for Mental Health over [N] weeks, measuring wear time, heart rate signal quality, and whether owners found alerts helpful. [Add results.]
- **If not:** A pilot with UC Berkeley Paws for Mental Health was planned as the next step. [Describe whatever testing you did, such as bench tests or a demo with one dog.]

## Repository structure

<!-- TODO: update to match the actual folders -->
```
/firmware   – collar code ([TODO: language/framework])
/app        – owner-facing app ([TODO: framework])
/analysis   – baseline and anomaly detection
```

## Running the project

<!-- TODO: add setup steps, or delete this section if the repo is for reference only -->

## Team

**Ashley Iattoni** — Co-Project Manager: product strategy, feature prioritization, design direction, and development milestones
Yonatan Herrera, Miles Petrick, Clara Ng, Matthew Deng, Natalie Mai Phan, Navya Lella, Sora Sawa, Erick Hernandez Hidalgo, Josh Saldaña, Brian Abanise, Janice May Lin, Tyler Pak, Iris Wang, Kayla Choi, Rohan Kumar

## What's next

Calibrating for breed and size, supporting senior dogs, monitoring post-surgery recovery, and multi-dog households.

