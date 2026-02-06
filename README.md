Agentic Blog Writing AI using LangGraph
Project Overview

This project implements an Agentic AI system for automated blog writing using LangGraph.
The system decomposes blog generation into multiple reasoning-driven steps such as topic understanding, research, outlining, content generation, and refinement.

Unlike a single-prompt chatbot, this project demonstrates agent-based workflows, where each agent performs a specific role and collaborates to produce high-quality blog content.

Key Features

Agent-based architecture using LangGraph

Multi-step blog generation pipeline

Context-aware and goal-driven content creation

Modular and extensible design

Suitable for long-form, structured writing

Tech Stack

Python

LangGraph

LangChain

Large Language Model (LLM)

Prompt Engineering

Agent Workflow

The blog writing process is handled through multiple agents:

Topic Analysis Agent

Research Agent

Outline Planning Agent

Content Writing Agent

Editing and Refinement Agent

Each agent operates as a node in the LangGraph workflow, enabling controlled reasoning and state transitions.
