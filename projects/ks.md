---
layout: project
type: project
image: img/ks.png
title: "Kukui Studio"
date: 2026
published: true
labels:
  - Software Engineering
  - React
  - TypeScript
  - Zod
  - Firebase
  - SCORM
summary: "A semester long project for my ICS 496 class where 2 of us were tasked with contributing new learning activities to the John A. Burns School of Medicine's project Kukui Studio."
---

<div class="text-center p-4">
  <img width="1000px" src="../img/kshome.png" class="img-thumbnail" >
  <img width="1000px" src="../img/ksflash.png" class="img-thumbnail" >
</div>

## Overview

Kukui Studio is an interactive learning activity authoring platform developed for the John A. Burns School of Medicine (JABSOM). It allows class instructors to build, preview, and export interactive activity modules to be uploaded to a learning management system (LMS), such as Lamaku (UH's LMS). The platform is built with React and TypeScript for the actual activities, uses Zod schemas to validate the configurations, and SCORM 1.2 to package the file for uploading.

## Responsibilities

My partner and I were each responsible for contributing 2 new types of learning activities. 1 was completely of our own design and the other was to fulfill a request from JABSOM faculty. 

### Evidence Weighing
<div class="text-center p-4">
  <img width="1000px" src="../img/ewstudio.png" class="img-thumbnail" >
  <img width="1000px" src="../img/ewstudio2.png" class="img-thumbnail" >
</div>
Evidence Weighing allows students evaluate and weigh a set of evidences in relation to a claim or hypothesis. Instructors can customize the rating scale and optional feedback for each piece of evidence. The activity can be configured to have a show solution button and a retry button as well. The SCORM zip allows the activity's scores to automatically be inputted into the LMS's gradebook.

### Infinite Scroll
<div class="text-center p-4">
  <img width="1000px" src="../img/isstudio.png" class="img-thumbnail" >
  <img width="1000px" src="../img/isstudio2.png" class="img-thumbnail" >
</div>
Infinite Scroll is an activity prototype requested by a member of JABSOM's faculty. The request was for a social media like discussion feed where students can create and scroll through posts. The prototype uses anonymous browser session based authentication via Firebase and the post data is stored in Cloud Firestore. Students can create posts, reply to posts, and like posts. The prototype does not have support for images, video, or WYSIWYG.

You can learn more at the [Kukui Studio Live Site](https://kukuistudio.com/) and the [GitHub Repo](https://github.com/UHMed-OME/kukui-studio).
