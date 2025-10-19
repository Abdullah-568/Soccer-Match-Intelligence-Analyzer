![soccer](https://github.com/user-attachments/assets/b967fb17-c9d8-4469-bd97-b82ac4d647ec)




Soccer Match Intelligence Analyzer
Overview

Soccer Match Intelligence Analyzer is an AI-powered Retrieval-Augmented Generation (RAG) workflow that analyzes soccer matches and generates betting predictions based on both historical and current data.
It automatically extracts team names, retrieves relevant data from Supabase, evaluates historical performance, and delivers detailed betting insights through Telegram.

System Workflow:

1. Input and Team Extraction

Accepts match details or statistics as user input.

Uses an OpenAI GPT-4o agent to identify and normalize team names.

Validates names against the database to ensure accuracy.


2. Data Retrieval

Queries Supabase for all historical head-to-head matches.

Merges home and away data for complete coverage.


3. Historical Data Analysis

Calculates key statistics such as:

Total matches played

Average goals and Over/Under counts

GG/NG frequency

Shots per goal efficiency

Goal timing distribution

Determines home/away win ratios and recurring match patterns.


4. Prediction Generation

Uses GPT-4o to combine current and historical data.

Generates insights and predictions including:

Over/Under outcomes

GG/NG and 1X2 results

Likely exact scores

Goal timing trends

Betting strategy confidence ratings


5. Strategy Evaluation

Fetches past betting strategies from connected Google Sheets.

Calculates historical win ratios per team and per strategy.

Summarizes the most effective patterns.


6. Output Delivery

Sends a structured summary to the Telegram bot including:

Match overview and insights

Historical comparisons

Predictions with confidence levels

Strategy performance summary

Technology Stack

n8n – Workflow orchestration

OpenAI GPT-4o – AI reasoning and text generation

Supabase – Historical match data storage

Google Sheets – Strategy data source

Telegram Bot API – Chat-based interaction



Summary

This project automates end-to-end soccer match analysis by integrating AI reasoning with retrieval-based insights.
It provides data-backed betting predictions, confidence levels, and strategy performance summaries—delivered directly to users in real time through Telegram.
