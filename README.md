# Attendance Bot

Automatically checks my college portal attendance and sends a report to Telegram.

## How it works
- A Selenium script logs in to the college portal and reads the attendance.
- A vision model (OpenRouter free tier) reads the attendance data.
- The report is sent to Telegram.
- GitHub Actions runs it on a schedule, so no manual work.

## Tech
Python, Selenium, GitHub Actions, Telegram Bot API, OpenRouter

## Setup
1. Add your credentials as GitHub Actions secrets (never in the code).
2. Enable the workflow in the Actions tab.

## Author
Aleemuddeen K
