🤖 Kaggle × Google | 5-Day AI Agents Intensive
DAY 1b – Agent Architecture & Multi-Agent Workflows

This repository contains my recreated version of the Day 1b assignment from the official Kaggle × Google “5 Days of AI Agents” workshop.

I followed the original notebook structure and customized the content to deeply understand:

How multi-agent systems are structured

How different agents collaborate

How the Gemini API integrates with ADK

How workflows change across Sequential, Parallel, and Loop architectures

This version is recreated only for learning and practice, with modified examples, renamed agents, cleaner prompts, and detailed explanations to strengthen my understanding of agent collaboration.

✔️ Setup & Components Used
🔐 1. Gemini API Key Setup

Configured the GOOGLE_API_KEY using Kaggle Secrets to authenticate and run the Gemini-powered agents.

🧰 2. ADK Components Imported

Worked with essential ADK modules including:

Agent – defines agent behavior

Runner – executes workflows and manages sessions

Gemini Models – LLM backbone for all agents

SequentialAgent, ParallelAgent, LoopAgent – workflow orchestration

Utilities & Tools – support configuration, retries, and interactions

🔄 3. Retry / Execution Configuration

Configured basic retry logic to ensure stable agent execution.

📌 What This Notebook Covers
1️⃣ Simple Multi-Agent System

A basic setup where two agents collaborate by exchanging information.

🧩 Original Example:

A Research Agent → collects information
A Summarizer Agent → creates a concise summary

🧳 My Modified Version: Travel Guide System

To learn more practically, I recreated this module with:

Travel Guide Agent — recommends places, activities, locations

Travel Summary Agent — condenses the travel plan into a short summary

This helped me understand role specialization and information handoff.

2️⃣ Sequential Workflow (Step-by-Step Pipeline)

A workflow where each agent runs strictly in order, and the output of one becomes the input for the next.

📝 Original Example:

Blog Pipeline — Outline → Draft → Edit

🏋️‍♀️ My Modified Version: Fitness Routine Pipeline

I recreated this using a fitness theme:

Fitness outline Agent

Fitness writer Agent

Fitness editor Agent


This illustrated how SequentialAgents enforce order and ensure linear flow.

3️⃣ Parallel Workflow (Run Agents Simultaneously)

Multiple agents run at the same time, ideal for independent tasks.

🍥 Original Example:

Multi-topic research — Tech, Health, Finance → Aggregator Agent

🍽️ My Modified Version: Multi-Cuisine Recipe Research System

To make it more relatable, I recreated it using:

Indian Recipe Research Agent

Italian Recipe Research Agent

Japanese Recipe Research Agent

Aggregator Agent — merges everything into a single recipe collection

This helped me understand ParallelAgent orchestration and merging outputs.

4️⃣ Loop Workflow (Refinement Cycle)

Agents run repeatedly until results meet a certain standard.

✍️ Original Example:

Writer Agent ↔ Critic Agent — story refined until final quality is achieved.

📅 My Modified Version: Daily Habit Plan Refinement

I recreated the loop as:

Habit Planner Agent — creates a daily routine

Habit Reviewer Agent — evaluates practicality & balance

The loop continues until the plan becomes clear, structured, and achievable.

🎯 Key Takeaways from Day 1b

Through this assignment, I learned:

How multi-agent systems collaborate

How Sequential, Parallel, and Loop workflows differ

How to design clean, structured pipelines

How agent roles define task quality

How ADK provides visibility and traceability through the workflow

Day 1b gave me a strong foundation for advanced topics like memory, evaluation, and production deployment in later sessions.

📝 Reference

This notebook is inspired by the official
Kaggle × Google “5 Days of AI Agents” — Day 1b workshop.
All modifications were made solely for learning, clarity, and practice.