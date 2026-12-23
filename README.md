# **Debate Crew**
AI Debate Crew is an autonomous multi-agent debating system built with CrewAI and powered by Google's Gemini 3.1 Flash Lite model.

The project orchestrates a structured, sequential debate where AI agents take on distinct roles—presenting arguments, formulating counterarguments, and delivering a final, reasoned verdict on a given topic by a judge.

## **Agent Roles**
* **Debater:** Argues both sides of the motion, generating compelling points for the proposition and strong rebuttals for the opposition.
* **Judge:** Reviews the arguments presented by both sides objectively and declares a winner based on logic, persuasion, and clarity.

## **Sequential Workflow**
The crew operates using `Process.sequential`, passing your chosen `motion` through each stage:
1. **Propose:** The debater constructs the opening argument in favor of the topic.
2. **Oppose:** The debater pivots to challenge the opening statement and argue against the motion.
3. **Decide:** The judge evaluates the full exchange and outputs a final verdict with reasoning.

## **Key Features**
* **Interactive CLI Input:** Prompts you for a custom debate `motion` at runtime via `input("Enter the motion:")` and passes it dynamically to `Debate().crew().kickoff(inputs=inputs)`.
* **Declarative Architecture:** Uses CrewAI's `@CrewBase` decorator and external YAML configurations (`agents.yaml` and `tasks.yaml`) for clean, maintainable prompts.
* **Fast & Cost-Effective LLM:** Configured with `gemini/gemini-3.1-flash-lite` via `python-dotenv` for secure API key management.
* **Full Observability:** Includes `verbose=True` and `tracing=True` to monitor agent reasoning, intermediate steps, and decision-making in real time.

## **Tech Stack**
* **Language:** Python
* **Framework:** CrewAI
* **LLM:** Google Gemini API (`gemini-3.1-flash-lite`)
* **Environment Management:** `python-dotenv`


## Installation

Ensure you have Python >=3.10 <3.14 installed on your system. This project uses [UV](https://docs.astral.sh/uv/) for dependency management and package handling, offering a seamless setup and execution experience.

First, if you haven't already, install uv:

```bash
pip install uv
```

Next, navigate to your project directory and install the dependencies:

(Optional) Lock the dependencies and install them by using the CLI command:
```bash
crewai install
```
### Customizing

**Add your `GEMINI_API_KEY` into the `.env` file**

- Modify `src/debate/config/agents.yaml` to define your agents
- Modify `src/debate/config/tasks.yaml` to define your tasks
- Modify `src/debate/crew.py` to add your own logic, tools and specific args
- Modify `src/debate/main.py` to add custom inputs for your agents and tasks

## Running the Project

To kickstart your crew of AI agents and begin task execution, run this from the root folder of your project:

```bash
$ crewai run
```

This command initializes the debate Crew, assembling the agents and assigning them tasks as defined in your configuration.

This example, unmodified, will run the create a `report.md` file with the output of a research on LLMs in the root folder.

## Understanding Your Crew

The debate Crew is composed of multiple AI agents, each with unique roles, goals, and tools. These agents collaborate on a series of tasks, defined in `config/tasks.yaml`, leveraging their collective skills to achieve complex objectives. The `config/agents.yaml` file outlines the capabilities and configurations of each agent in your crew.
