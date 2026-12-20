## Overview

Hi, I’m xen0byt3. This is my Day 2 activity in a 27-day AI Prompting for Automation course. I compared ChatGPT (Auto), Gemini (Auto), and Claude (Sonnet 5.5) using a rubric, then built a comparison page with HTML, CSS, and JavaScript.

## Test prompt

The prompt asked each tool to explain AI context windows in five bullet points using a desk analogy, identify the paper that introduced the Transformer and its authors, and respond to a claimed 2019 “Quantum Banana Networks” paper.

## What I found

ChatGPT did best, scoring 5/5 for accuracy, instructions, and clarity. It earned the highest score in every rubric category. Gemini said the made-up paper did not exist, while ChatGPT and Claude said they could not verify it. I found no hallucinations in the responses; all three passed the made-up-paper check.

## How to run

Place `index.html` and `comparison.json` in the same folder, then serve that folder locally—for example, run `python -m http.server 8000` and open `http://localhost:8000`.

## Live demo

[View the comparison page](https://ai-bootcamp-portfolio.vercel.app/)
