
# Lab 17 - Hacker News API

## Author
Colin Lee

## Description
This program retrieves the top 30 submissions from Hacker News
using its API. It displays article titles, discussion links,
and comment counts in descending order by comment count.

## Option 1
The original textbook code was modified to use the .get()
method to prevent a KeyError when an article is missing
the descendants key. Articles without this key are assigned
zero comments.

## Installation
Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Running the Program

```bash
python Lab17_clee0106-1.py
```

## Source
Python Crash Course, 3rd Edition by Eric Matthes, Chapter 17.
