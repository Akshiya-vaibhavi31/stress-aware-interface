# Stress-Aware Interface: Course Registration Demo

An HCI class project by **Git Girls** (Akshiya Vaibhavi Saravanan, Deeksha Manjunatha Bankapur, Aarya Prashant Patil), Northeastern University.

**Live demo:** https://akshiya-vaibhavi31.github.io/stress-aware-interface/

Three study tasks, each in two versions:

1. **Course registration:** register for three Spring 2027 courses
2. **Repetitive data entry:** copy five student records into a form
3. **Timed task with pop-ups:** confirm eight codes while pop-ups interrupt

Tasks 2 and 3 have two equivalent content sets (A and B), so each version can use different content. Versions:

- **Regular:** full of real-world frustrations, like unclear errors, hidden rules, timers and pop-ups.
- **Stress-aware:** notices frustration from typing, deleting, mouse movement and mistakes, then makes the task easier **without skipping any steps**.

## How it works

1. **Watch** typing, deleting, mouse movement and mistakes
2. **Score** stress from 0 to 100
3. **Help** with clearer messages, fixed formats, saved work and fewer pop-ups
4. **Pause** by offering a short break if stress stays high

Every change is shown to the user and can be undone.

## Quick links

- `?v=frustrating` opens the regular version
- `?v=adaptive` opens the stress-aware version
- `?meter=1` shows the live stress meter
- `?pid=P07` fills in the participant ID
- `?task=entry` or `?task=timed` (with `?v=`) jumps straight to Task 2 or 3
- `?set=B` picks content set B

## Running a study session

1. Enter the participant ID on the start page (or open the link with `?pid=P07`).
2. Pick the content set, then run each task in both versions (use Set A for one version and Set B for the other).
3. Each finished session is saved in this browser. Use **Download all results (CSV)** on the start page to export every session, or **Download this session** on the results screen.

The stress check-in uses a 1 to 7 scale. A rating of 6 or 7 offers the Level 3 break.

## Privacy

Only timing is measured. What people type is never recorded.

> Class prototype only. Not an official Northeastern University page. Use made-up details.
