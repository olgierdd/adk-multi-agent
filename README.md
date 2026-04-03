# ADK Multi-Agent Demo

## Project Description

This is a demonstration project showcasing the **Google ADK (Agent Development Kit)** Python library with the **A2A (Agent-to-Agent) protocol**. The project implements a hierarchical multi-agent system with a manager agent that intelligently delegates tasks to specialized sub-agents based on user requests.

### Architecture

- **Manager Agent**: An orchestrator agent that receives user requests and delegates them to the most appropriate sub-agent
- **Sub-Agents**:
  - **Book Recommender Agent**: Provides book recommendations based on specified genres
  - **Crypto Analyst Agent**: Fetches and reports current cryptocurrency prices (Bitcoin, Ethereum, Solana, etc.)
  - **Weather Analyst Agent**: Retrieves weather information for specified cities

The agents communicate using the A2A protocol, allowing seamless delegation and inter-agent collaboration.

## Setup Instructions

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
cp dot_env manager\.env
# configure .env file
adk web --port 8003
```

## Test Scenarios

The following test scenarios demonstrate the capabilities of the multi-agent system:

1. **Agent Capabilities Discovery**
   - Query: "what can you do for me?"
   - Expected:
    I'm the manager agent. I can direct your request to the most suitable specialized agent based on what you need.
    Here’s what I can do for you:
    If you need up-to-date prices or information about cryptocurrencies (like Bitcoin, Ethereum, Solana, etc.), I can transfer your request to the crypto analyst.
    If you’re looking for book recommendations based on your favorite genre, I can connect you to the book recommender.
    I can also provide current weather sentiment analysis or get the current date and time.
    Let me know what you’d like help with!

2. **Book Recommendation**
   - Query: "Please recommend me a book"
   - Query: "self-help"
   - Expected: Here’s a great self-help recommendation:
   📚 Atomic Habits by James Clear
   Why: A practical and proven framework for building life-changing habits.

3. **Cryptocurrency Price Queries**
   - Query: "tell me the current price of bitcoin"
   - Expected: BTC: $66,610 (updated 2026-04-03 15:10:57)

4. **Weather Information**
   - Query: "what is the weather at Paris"
   - Expected: The weather in Paris is sunny with a temperature of 25 degrees Celsius.
   If you have any thoughts about the weather, feel free to share!
