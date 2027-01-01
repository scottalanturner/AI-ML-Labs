# Example Homework: Can a Spam Filter Be Fooled?

**GitHub username:** sample-student  
**Course:** Introduction to AI and Machine Learning  
**Date:** January 20, 2027

> This is a made-up example with made-up data. Copy the format, not the content.

## What I did

I wrote 10 short emails, 5 spam and 5 normal, and sent them to a test account. I recorded whether each one landed in the inbox or the spam folder.

## Files in this folder

- `results.csv`: the 10 emails and where each one landed
- `screenshot.png`: my spam folder after the test

## Results

The filter sorted 8 of 10 emails correctly. It missed one spam email and flagged one normal email by mistake.

| | Landed in spam | Landed in inbox |
| --- | --- | --- |
| **Spam emails** | 4 | 1 |
| **Normal emails** | 1 | 4 |

![My spam folder after the test](screenshot.png)

## Reflection

### 1. What surprised you?

The spam email it missed had no links and read like a note from a coworker. The normal email it flagged was a club newsletter with a lot of links in it. I expected the topic of an email to matter more than the links, but in my test the links seemed to matter more.

### 2. What are the limits of your test?

Ten emails is too few to judge a spam filter. I also wrote them all myself, so they sound alike. Real spam comes from many senders and is more varied than mine.
