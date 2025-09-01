# Build CrewAI-based AI Agent system

Step-by-step tutorial to create a AI Agent Research Team that works together to solve complex problems.

## Docs
### Based on CrewAI documentation example: 
- https://docs.crewai.com/en/installation
- https://docs.crewai.com/en/guides/crews/first-crew

## Tools:
1. Cursor IDE
2. LLMs Models (Anthropic Sonnet 3.5 and OpenAI gpt-4o-mini)
3. AI Framework (CrewAi)
4. Multi-agent AI system (CrewAi)
4. Code (Python)

## Prerequisites
Before starting, make sure you have:
- Installed CrewAI following the installation guide
- Set up your LLM API key in your environment, following the LLM setup guide
- Basic understanding of Python

## Dependencies
1. Python >=3.10 and <3.14  [Python 3.12.3]
2. uv - An extremely fast Python package manager. [uv self version]  # https://docs.astral.sh/uv/getting-started/installation/

## Install CrewAI  
https://docs.crewai.com/en/installation
```yaml
$ uv tool install crewai
$ uv tool list
crewai v0.175.0
- crewai
```
You’re ready to create your first crew! 🎉

## Verify CrewAI CLI
```yaml
$ crewai --version
crewai, version 0.175.0
```

## Creating a CrewAI Project

$ crewai create crew ai-agent-research-team

This will generate a project with the basic structure needed for your crew. The CLI automatically creates:
A project directory with the necessary files
Configuration files for agents and tasks
A basic crew implementation
A main script to run the crew

```yaml
devops@DESKTOP-15UMDA5:/mnt/c/Users/VISHVENDRA/Desktop/AiLabs/ai-code/ai-agents$ crewai create crew ai-agent-research-team
Folder ai_agent_research_team already exists. Do you want to override it? [y/N]: y
Overriding folder ai_agent_research_team...
Creating folder ai_agent_research_team...
Select a provider to set up:
1. openai
2. anthropic
3. gemini
4. nvidia_nim
5. groq
6. huggingface
7. ollama
8. watson
9. bedrock
10. azure
11. cerebras
12. sambanova
13. other
q. Quit
Enter the number of your choice or 'q' to quit: 1
Select a model to use for Openai:
1. gpt-4
2. gpt-4.1
3. gpt-4.1-mini-2025-04-14
4. gpt-4.1-nano-2025-04-14
5. gpt-4o
6. gpt-4o-mini
7. o1-mini
8. o1-preview
q. Quit
Enter the number of your choice or 'q' to quit: 6
Enter your OPENAI API key (press Enter to skip): xxxxxxxx
API keys and model saved to .env file
Selected model: gpt-4o-mini
  - Created ai_agent_research_team\.gitignore
  - Created ai_agent_research_team\pyproject.toml
  - Created ai_agent_research_team\README.md
  - Created ai_agent_research_team\knowledge\user_preference.txt
  - Created ai_agent_research_team\pyproject.toml
  - Created ai_agent_research_team\README.md
  - Created ai_agent_research_team\knowledge\user_preference.txt
  - Created ai_agent_research_team\README.md
  - Created ai_agent_research_team\knowledge\user_preference.txt
  - Created ai_agent_research_team\knowledge\user_preference.txt
  - Created ai_agent_research_team\src\ai_agent_research_team\__init__.py
  - Created ai_agent_research_team\src\ai_agent_research_team\main.py
  - Created ai_agent_research_team\src\ai_agent_research_team\crew.py
  - Created ai_agent_research_team\src\ai_agent_research_team\tools\custom_tool.py
  - Created ai_agent_research_team\src\ai_agent_research_team\tools\__init__.py
  - Created ai_agent_research_team\src\ai_agent_research_team\config\agents.yaml
  - Created ai_agent_research_team\src\ai_agent_research_team\config\tasks.yaml
```
Crew ai-agent-research-team created successfully!

## Configure Your Agents
For our research crew, we’ll create two agents:
- A researcher who excels at finding and organizing information
- An analyst who can interpret research findings and create insightful reports

## Define Your Tasks
For our research crew, we’ll define two main tasks:
- A research task for gathering comprehensive information
- An analysis task for creating an insightful report

## Configure Your Crew
Now it’s time to bring everything together by configuring our crew. The crew is the container that orchestrates how agents work together to complete tasks.
crew.py
In this code, we’re:
Creating the researcher agent and equipping it with the SerperDevTool to search the web
Creating the analyst agent
Setting up the research and analysis tasks
Configuring the crew to run tasks sequentially (the analyst will wait for the researcher to finish)

## Set Up Your Main Script
Now, let’s set up the main script that will run our crew. This is where we provide the specific topic we want our crew to research.
main.py
This script prepares the environment, specifies our research topic, and kicks off the crew’s work. The power of CrewAI is evident in how simple this code is - all the complexity of managing multiple AI agents is handled by the framework.

## Set Up Your Environment Variables

```yaml
Create a .env file in your project root with your API keys:
SERPER_API_KEY=your_serper_api_key
# Add your provider's API key here too.
```

## Install Dependencies
```yaml
$ crewai install
```
This command will:
- Read the dependencies from your project configuration
- Create a virtual environment if needed
- Install all required packages

## Run Your Crew
it’s time to run your crew and see AI collaboration in action!
```yaml
$ crewai run
```
When you run this command, you’ll see your crew spring to life. The researcher will gather information about the specified topic, and the analyst will then create a comprehensive report based on that research. You’ll see the agents’ thought processes, actions, and outputs in real-time as they work together to complete their tasks.