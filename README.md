# TALKABLE
### A Personal AI Companion Built Around Voice, Memory, Automation, and Everyday Productivity

TALKABLE is a customizable AI desktop companion designed to go beyond traditional chatbot interactions. Instead of simply responding to questions, it brings together conversational AI, persistent memory, voice interaction, browser automation, computer control, and integrations with external applications into one environment.

The goal is to make AI more useful in everyday workflows: something that can understand context, assist with multi-step tasks, interact with tools, and help users get things done.

This project is an ongoing development effort (and will forever be) focused on extending an existing open-source AI companion foundation with a distinct identity, additional capabilities, and improvements to reliability, usability, and security.

---

## What Inspired Me to Build TALKABLE?

I have always been interested in the gap between what AI can say and what it can actually do.

Traditional chatbots are useful for answering questions, explaining concepts, and generating ideas. However, I wanted to explore something beyond that: an AI companion that could interact with its environment, remember useful information across conversations, assist with real tasks, and communicate naturally.

I chose to work on TALKABLE because I wanted to explore how different areas of software engineering could come together in one product.

Rather than building another chatbot with a simple conversation interface, I wanted to work on a more complete AI system involving:

- Natural language processing and conversational AI.
- Context retention and persistent memory.
- Voice recognition and speech generation.
- Browser and computer automation.
- API integrations and external tools.
- Background task execution.
- Desktop application development.
- Security, permissions, and reliability.

I also wanted to challenge myself to understand how a complex software project works beyond individual features. Building something like this requires thinking about how different components communicate, how errors are handled, and how the overall experience feels to the person using it.

## Core Features

### 1. Conversational AI and Multiple Model Providers

TALKABLE supports multiple AI model providers and customizable model configurations.

Users can configure different providers, choose models, and connect compatible API endpoints rather than being restricted to one AI service.

**Why I integrated this:**

I didn't want the application to depend entirely on one AI provider. Different models have different strengths, costs, response speeds, and capabilities.

Supporting multiple providers makes the application more flexible and allows users to experiment with different models depending on their needs.

### 2. Persistent Memory and Context Awareness

TALKABLE includes a memory system designed to retain useful information across conversations.

Its memory capabilities include:
- Storing relevant personal facts and preferences.
- Recalling information from previous interactions.
- Semantic memory retrieval through embeddings.
- Detecting potentially conflicting information.
- Reducing duplicate memories.
- Organizing project-related context and decisions.

**Why I integrated this:**

One limitation of traditional chatbot interactions is that conversations can feel disconnected. Users repeatedly have to explain their preferences, projects, and previous decisions.

I wanted TALKABLE to have better continuity between interactions.

Persistent memory makes conversations more contextual and reduces the need to repeatedly provide the same information.

### 3. Voice Interaction

TALKABLE supports voice-based interactions, including speech recognition, text-to-speech, and hands-free conversation workflows.

Features include:
- Speech-to-text processing.
- Text-to-speech responses.
- Wake-word activation.
- Voice activity detection.
- Interrupting an ongoing response through barge-in.
- Follow-up conversations without repeatedly activating the wake word.
- Voice-based task execution.

**Why I integrated this:**

I wanted interaction with an AI companion to feel more natural than constantly typing messages.

Voice also introduces interesting engineering challenges involving audio processing, timing, speech recognition, and real-time communication.

### 4. Browser and Computer Automation

TALKABLE can interact with websites and computer environments through its browser and computer-use integrations.

Depending on the configured tools and permissions, it can:
- Navigate websites.
- Interact with browser interfaces.
- Read and work with web content.
- Perform computer interactions.
- Capture and inspect screenshots.
- Execute supported actions through connected tools.

**Why I integrated this:**

This is one of the biggest differences between a conventional chatbot and an AI agent.

I wanted to explore how an AI system could move from providing instructions to actually carrying out tasks through software interfaces.

### 5. External Application Integrations

TALKABLE supports integrations with external applications through Composio and the Model Context Protocol (MCP).

These integrations provide access to supported services and tools, including applications such as GitHub, Gmail, Slack, and Notion, depending on configuration and available connections.

MCP support also allows users to connect compatible external tool servers.

**Why I integrated this:**

Most people use multiple applications throughout their day. Having an AI assistant that can work with different services creates opportunities for more useful workflows.

Instead of treating every application as a separate environment, I wanted to explore how an AI agent could coordinate tasks across connected tools.

### 6. Skills and Reusable Workflows

TALKABLE includes a skill system that provides reusable instructions for specific tasks.

Examples include:
- Web research.
- Codebase exploration.
- Meeting preparation.
- Browser workflows.
- Bug reproduction.
- Commit reviews.
- Release notes.
- Workspace operations.

**Why I integrated this:**

Not every task should require explaining the entire workflow from scratch.

Reusable skills help organize instructions, encourage consistent execution, and make specialized workflows easier to reuse.

### 7. Background Tasks and Delegated Work

TALKABLE supports long-running tasks and delegated work through its background task system.

Capabilities include:
- Running tasks beyond the initial conversation turn.
- Delegating work to sub-agents.
- Tracking active tasks.
- Receiving completion notifications.
- Stopping individual tasks.
- Handling task completion without losing the original conversation.

**Why I integrated this:**

Some tasks take longer than a normal chatbot response.

I wanted to explore how an AI companion could manage work that continues in the background without forcing users to keep a conversation open and wait for every operation to finish.

### 8. Security and Permission Management

Automation introduces an important question: how much control should an AI agent have?

TALKABLE includes three permission modes:

- **Ask:** Requests approval before actions that require permission.
- **Auto (workspace):** Allows supported actions within the selected workspace while retaining safeguards for sensitive operations.
- **Full access:** Provides broader access after explicit confirmation.

Other safeguards include workspace boundaries, approval handling, credential protection, and restrictions on background and remote operations.

**Why I integrated this:**

An AI agent that can interact with files, applications, and computer environments needs more than functionality. It needs boundaries.

I wanted permissions to be an important part of the product rather than something added as an afterthought.

### 9. Desktop and Mobile Connectivity

TALKABLE includes an Electron-based desktop application and a phone integration system.

The phone functionality supports:
- Pairing a phone with the desktop.
- Viewing and interacting with conversations.
- Monitoring task activity.
- Responding to approval requests.
- Sending messages.
- Receiving optional push notifications.
- Supported phone-to-desktop voice and call workflows.

**Why I integrated this:**

I wanted to explore how an AI companion could extend beyond one screen.

Connecting mobile and desktop environments makes it possible to interact with the same assistant from different devices while maintaining appropriate security boundaries.

---

## Engineering Challenges and What I Learned

Developing TALKABLE involved working with a complex, interconnected software system. Some of the biggest engineering challenges were not simply implementing individual features, but making sure they worked together reliably.

### 1. Managing a Complex Codebase

One of the first challenges was understanding how the different parts of the application communicated.

The project contains multiple subsystems, including:
- AI providers and model communication.
- Conversation management.
- Tool execution.
- Browser and computer integrations.
- Voice processing.
- Memory management.
- Desktop application interfaces.
- Background workers.

Understanding the relationships between these components was important before making changes.

**What I learned:** Working on an existing codebase requires more than understanding individual functions. It requires understanding architecture, dependencies, and how changes affect other parts of the system.

### 2. Reliability Across Different Systems

An AI companion depends on several external services, libraries, and tools.

A feature can work correctly in isolation but fail when connected to another component.

For example, voice interactions involve speech recognition, model responses, audio processing, and response playback. Browser automation involves communication between the AI model, browser tools, and the actual browser environment.

**What I learned:** Reliability needs to be considered across the entire workflow, not just individual functions.

### 3. Managing Permissions and Security

Giving an AI agent access to external applications, files, and computer controls creates security concerns.

The challenge is balancing useful automation with appropriate restrictions.

This involved understanding permission boundaries, approval workflows, workspace access, credential handling, and the risks of background execution.

**What I learned:** Building capable AI systems also means thinking carefully about what they should and should not be allowed to do.

### 4. Working With Multiple AI Providers

Different providers have different API formats, model capabilities, response behaviors, and configuration requirements.

Supporting multiple providers requires a flexible architecture that can accommodate these differences without making the rest of the application unnecessarily complicated.

**What I learned:** Abstraction and consistent interfaces are important when integrating multiple external services.

### 5. Testing and Verification

Testing an AI application is more complicated than checking whether a function returns the expected value.

Some features depend on external services, installed software, browser environments, operating systems, or physical devices.

I focused on improving code reliability through syntax checks, focused tests, regression testing, and examining areas where functionality still needed real-environment verification.

**What I learned:** Passing a test does not automatically mean an entire feature works in a real environment. Testing needs to reflect how people will actually use the application.

---

## How I Used AI During Development

I used Claude and GitHub Copilot during development.

They helped me occasionally with:

* Understanding unfamiliar code and technical concepts.

* Exploring solutions to development challenges.

* Getting suggestions while debugging and reviewing code.

AI tools were used as supplementary development resources, while I remained involved in the project's development, decisions, and implementation.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Primary language | JavaScript (ES Modules) |
| Desktop application | Electron |
| Frontend | React |
| Frontend tooling | Vite |
| AI integration | Multiple LLM providers, OpenAI-compatible APIs |
| Tool integration | MCP, Composio |
| Browser automation | Playwright, browser integrations |
| Voice and audio | Speech-to-text, text-to-speech, WebRTC |
| Testing | Node.js built-in test runner, Playwright |
| Package management | npm |
| Version control | Git and GitHub |

---

## Getting Started

### Prerequisites

- Node.js 20.19+, 22.12+, or 23+.
- npm.
- Git (if cloning the repository).

### Installation

Clone the repository:

```bash
git clone https://github.com/evapatel123/Talkable.git
cd Talkable
```

Install dependencies:

```bash
npm ci
```

Create your environment configuration:

```bash
cp .env.example .env
```

Configure the AI provider and any optional integrations you want to use.

Start TALKABLE:

```bash
npm start
```

### Useful Commands

| Command | Description |
|---|---|
| `npm start` | Start the CLI |
| `npm run models` | List available models |
| `npm run config` | Open configuration |
| `npm test` | Run the complete test suite |
| `npm run test:unit` | Run unit tests |
| `npm run test:browser` | Run browser tests |
| `npm run desktop:dev` | Start desktop development |

For additional setup information, refer to the project documentation.

---

## Project Status

TALKABLE is an ongoing development project.

Its architecture and feature set continue to evolve as I explore improvements to AI interaction, automation, memory, security, and overall reliability.

Not every optional integration works out of the box. Some features require additional configuration, external services, credentials, or supported devices.

The project should not be considered fully production-verified until its complete test suite and relevant real-world workflows have been validated.

---

**Built and developed by Eva Patel**

 [My GitHub Profile](https://github.com/evapatel123)
