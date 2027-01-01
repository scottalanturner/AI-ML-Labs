# Example Homework: Can a Spam Filter Be Fooled?

**GitHub username:** sample-student  
**Course:** Introduction to AI and Machine Learning  
**Date:** January 20, 2027

> This is a made-up example with made-up data. Copy the format, not the content.

## About this homework

Email services use machine learning to sort spam from normal mail. The goal of this homework was to test how well one spam filter does that job, and to find out what kinds of email fool it.

## What I did

1. I wrote 10 short emails: 5 that looked like spam and 5 normal ones.
2. I sent all 10 to a new test account.
3. I recorded whether each one landed in the inbox or the spam folder.
4. I compared where each email landed with where it should have gone.

## Files in this folder

- `results.csv`: one row per email, with its subject, its actual type, where it landed and whether the filter was right
- `screenshot.png`: my spam folder after the test, showing the 5 emails the filter caught

## Results

The filter sorted 8 of 10 emails correctly. It missed one spam email and flagged one normal email by mistake.

| | Landed in spam | Landed in inbox |
| --- | --- | --- |
| **Spam emails** | 4 | 1 |
| **Normal emails** | 1 | 4 |

![My spam folder after the test](screenshot.png)

The two mistakes:

- **Spam that got through:** "Quick question about the invoice" had no links and read like a note from a coworker.
- **Normal email that was blocked:** "Robotics club newsletter" had many links in it.

In this test, links seemed to matter more than the topic of the email. Ten emails is a small sample and I wrote them all myself, so these results are a starting point, not proof.
