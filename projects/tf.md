---
layout: project
type: project
image: img/tf.png
title: "TableFor"
date: 2026
published: true
labels:
  - Software Engineering
  - Kotlin
  - JavaScript
  - Firebase
summary: "A semester long group project for my ICS 466 class where 3 of us built and designed a mobile app made with the purpose of helping young adults meet people in low pressure social environments."
---

<div class="text-center p-4">
  <img width="1000px" src="../img/tfsignin.png" class="img-thumbnail" >
</div>

## Overview

Meeting new people and making new friends as a young adult outside of school or work can be difficult, especially when most social apps focus on dating. TableFor is a full-stack mobile app meant to help young adults connect through low pressure, public dinners. To build the app we used Kotlin for the Android frontend, JavaScript for some of the background logic, and Firebase for user authentication and database storage (Cloud Firestore).
Our app has 5 main features:

- Creating and customizing your profile
<div class="text-center p-4">
  <img width="1000px" src="../img/tfprofile.png" class="img-thumbnail" >
</div>
Users can set their dining budget preferences, dietary restrictions, and preferred cuisines. The About Me section helps other users know more about someone before they meet.

- Setting your schedule and availability
<div class="text-center p-4">
  <img width="1000px" src="../img/tfschedule.png" class="img-thumbnail" >
</div>
The schedule dynamically updates each time the user opens the app to let them set their availability for the next 7 days. This is the primary criteria for matching people together.

- Automatic group matching
<div class="text-center p-4">
  <img width="1000px" src="../img/tfmatching.png" class="img-thumbnail" >
</div>
After setting their schedule, users can read how the matching works and tap the Start Matching button to automatically be matched. Groups are made to be between 3-6 people as that is the sweet spot for group dining. The matching tries to put users into a compatible group and if there is none, creates a new group.
<div class="text-center p-4">
  <img width="1000px" src="../img/tfmatched.png" class="img-thumbnail" >
</div>
Once a match is found, users can see who they are matched with, open the group chat, and decide the restaurant, date, and time.

- Group chat
<div class="text-center p-4">
  <img width="1000px" src="../img/tfchat.png" class="img-thumbnail" >
</div>
Users can chat with the members of their group before the dinner. They can discuss dates, times, restaurants, menus, coordinate where to meet, and let each other know about anything else that comes up. The group chat allows users to do all of this without sharing their phone numbers. The messages also have read receipts.

- User rating and reviews
<div class="text-center p-4">
  <img width="1000px" src="../img/tfrating.png" class="img-thumbnail" >
</div>
After the dinner is over, users can rate the people they met based on 3 criteria. Punctuality for whether they were on time, Friendliness for how fun they were to talk to, and Reliability for whether they properly paid for their own meal. There is also a toggle for whether a person showed up or not and a small text box for any other important comments/notes. All of the ratings are anonymous and are used to create each users' overall reputation score.

## Responsibilities

Each of us on the team worked on various parts of the app, both frontend and backend. We did not divide up the parts cleanly like you would typically in larger team projects. I contributed to:
- Brainstorming the app concept
- Designing the UI
- Implementing the matching logic
- Refining the UI
- Refining the backend logic

## Developers

- Codie Nakamura
- Dmitry Gordeev
- Kent Burgess

You can learn more at [Our GitHub Repo](https://github.com/codie-n/TableFor).
