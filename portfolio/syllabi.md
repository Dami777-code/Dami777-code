# Syllabi: offline dictation on Android

Syllabi is an Android dictation app for getting a thought into text without sending the recording to a transcription server. It builds on [openWispr](https://github.com/RohitAg13/openWispr). This repository is a case study, not the application source or a download.

**[Read the public case study](https://syllabi-case-study.naruto31100.chatgpt.site/)** · Android · Internal testing

## The problem

I wanted to dictate into the apps I already use. The hard part was not only turning speech into text. It was making sure the result survived when Android could not confirm where it belonged.

## What I worked on

I adapted the existing Android app for simpler setup and a review-first dictation flow. That included a one-tap model download, a place to review the transcript, a deliberate Copy action, and checks for whether direct insertion could safely target the active field. The speech model is [NVIDIA Parakeet TDT 0.6B v2](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v2). I did not build the upstream app or model.

## A decision that shaped the product

The app can offer to insert text into another app, but a visible cursor does not always give Syllabi enough information to verify the target. I kept Review and Copy available rather than making insertion guess. That makes the fallback slower than successful direct insertion, but the transcript stays available.

## What testing changed

- On a Samsung Galaxy S23, I installed the internal Google Play build, downloaded the model, then successfully dictated to Review offline.
- In a later internal build, I copied the reviewed text and pasted it into Telegram and Samsung Notes. That verified the manual route, not direct insertion.
- In follow-up tests, Telegram could show the dictation bubble without passing field verification. The Samsung Notes body could fail to show the bubble at all. I treated them as separate problems so a fix for one would not hide the other.

## Where I'm going next

The next test is whether the app can find the right field reliably in new drafts without guessing. I’m keeping offline transcription and manual copy/paste as separate checks so a delivery bug cannot be mistaken for a transcription failure.

## Current status

Syllabi is in internal Google Play testing. The model needs an initial download; the offline test was after that setup. Direct insertion across apps is still under test. The case study does not imply a public Play launch or universal compatibility.

Built by Damiyen Lane. This repo contains only public case-study material.
