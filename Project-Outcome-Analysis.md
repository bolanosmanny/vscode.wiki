# Project Outcome Analysis

## Screenshot 1: Fork Verification
![Fork verification](https://github.com/bolanosmanny/vscode/blob/main/docs/project-outcomes-analysis/Screenshot%202026-09-02%20at%2010.02.05%E2%80%AFAM.png?raw=true)
## Screenshot 2: Local Clone Verification
![Local clone verification](https://github.com/bolanosmanny/vscode/blob/main/docs/project-outcomes-analysis/Screenshot%202026-09-02%20at%2010.03.18%E2%80%AFAM.png?raw=true)
## Screenshot 3: AI Assistant Reading the Repository
![Codex reading the repository](https://github.com/bolanosmanny/vscode/blob/main/docs/project-outcomes-analysis/Picture1.png?raw=true)
## 1. Describe and evaluate how iteration with an agile approach works to create a resilient OO analysis and design process such as the Unified Process.
VsCode supports iterative, agile development through its Git history and modular source structure. Components under directories such as src/vs/workbench/ and src/vs/platform/ can be changed and tested independently, allowing for focused improvements without redesigning the entire application again.

## 2. Work in teams to design software.
Vs Code is structured for team dev because the contributors can work in separate areas, including src/vs/editor/, src/vs/workbench/, extensions/ and test/. However, demonstrating personal teamwork requires actual PRs, following up prompts, which could be considered interactions with the system rather than partners.

## 3. Analyze a software application problem with use cases.
The vscode chat feature provides a useful basis for creating use cases. For example, test/smoke/src/areas/chat/chatSessions.test.ts includes actions like opening a chat session, sending prompts, receiving responses, and using follow up prompts, these can be modeled as user interaction with the system. 

## 4. Produce a conceptual domain model with UML class diagram, associations, roles, multiplicities.
A UML domain model can be developed from the chat feature using ChatService, ChatWidget, and ChatSessionStatus. These components appear in files such as src/vs/workbench/contrib/chat/common/chatService/chatServiceImpl.ts and src/vs/workbench/contrib/chat/browser/widget/chatWidget.ts, and they can show relationships between chat services, sessions, and interface widgets.

## 5. Use System Sequence Diagrams to illustrate operations.
A system sequence diagram can model the process of sending a chat message in vscode. The SendAndWaitForReply function in test/smoke/src/areas/chat/chatSessions.test.ts shows a sequence in which the user can submit a prompt, the system then processes it, and a response is then displayed in the chat ui.

## 6. Produce operation contracts.
An operation contract can be created for submitting a chat request by ChatSubmitRequestHandlerService in src/vs/workbench/contrib/chat/browser/chatSubmitRequestHandlerService.ts. Preconditions could include an active chat session and valid user texts, while postconditions could include creating a request and beginning the response processing. 

## 7. Describe and evaluate the most common logical architectures for software systems and the nature of message passing among architectural components.
Vscode strongly supports architecture analysis because src/vs/base, src/vs/platform, src/vs/editor, and src/vs/workbench for distinct layers. Components are able to communicate through interfaces, dependency injected services, events such as Emitter<T> in src/vs/base/common/event.ts, and remote services 

## 8. Explain the nature and use of software patterns and give at least one illustrative example complete with code.
The observer pattern can be demonstrated through Emitter<T> in src/vs/base/common/event.ts. For example AgentNetworkFilterService in src/vs/platform/networkFilter/common/networkFilterService.ts exposes an onDidChange event so that the other components can respond to configuration changes without directly depending on its internal data. 

## 9. Demonstrate the basics of software object design and the assignment of responsibilities and collaborations with reference to GRASP.
GRASP principles can be analyzed through AgentNetworkFilterService in src/vs/platform/networkFilter/common/networkFilterService.ts. It’s isUriAllowed(uri) method follows the Information Expert principle because the service owns the allow-list, deny-list, and cached domain decisions needed to determine whether a network request should be allowed. 

## 10. Use UML activity diagrams to analyze and model processes.
An activity diagram can model the workflow of AgentNetworkFilterService.isUriAllowed(uri). The process includes checking whether filtering is enabled, identifying the URI type, extracting a domain, or checking cached results and deciding whether to block or allow the request. 


## 11. Use UML state diagrams to analyze and model states.
A state diagram can be created from AgentHostFilterConnectionStatus in src/vs/sessions/services/agentHostFilter/common/agentHostFilter.ts. The mapStatus function in src/vs/sessions/services/agentHostFilter/browser/agentHostFilterService.ts handles states such as connected, connecting, and reconnecting, and disconnected. 

## 12. Demonstrate basic design principles.
Vs Code demonstrates encapsulation, separation of concerns, and low coupling through AgentNetworkFilterService. The service keeps its allow-list, deny-list, and cache private, receives IConfigurationService through dependency injection, and delegates domain matching to src/vs/platform/networkFilter/common/domainMatcher.ts

## 13. Explain and implement test-driven development.
Vs Code has a strong automated testing support through test/, test/README.md, and files such as src/vs/platform/networkFilter/test/common/networkFilterService.test.ts. Existing tests prove that testing is part of the project, but they do not prove that the tests were written before the implementation; true TDD needs to be demonstrated through a personal red-green-refactor cycle during the contribution. 

## 14. Exhibit a basic working knowledge of GUI development using an IDE.
VS Code provides substantial GUI development examples through visible workbench components such as ChatWidget in src/vs/workbench/contrib/chat/browser/widget/chatWidget.ts and activitybarPart in src/vs/workbench/browser/parts/activitybar/activitybarParts.ts. Smoke tests under test/smoke/src/areas/chat/ can help verify that UI behavior works correctly. 

## 15. Produce a Software Architecture Document.
VS Code is a strong basis for a SAD because its structure includes source layers under src/vs/, build in extensions under extensions/, build tools under build/, and automated tests under test/. The repo does not contain one complete architecture document in the required class format, so I can create one and update it as needed in the projects /docs directory. 

## 16. Write and present orally analyses of topics in software analysis and design.
VS code provides real topics for written and oral analysis, including network access control in src/vs/platform/networkFilter/common/networkFilterService.ts and its related test in src/vs/platform/networkFilter/test/common/networkFilterService.test.ts. The project provides the technical evidence needed, while the writing and presentation I need to make. 

## 17. Incorporate misuse/abuse cases in the system design.
An abuse case can be modeled in which an AI Agent or integrated browser attempts to access an unauthorized website. AgentNetworkFilterService handles this risk through allow-lists, deny-lists, and the isUriAllowed(uri) function, which blocks prohibited request and reports an error through formatError(uri).

# AI Use Log: Project Outcome Analysis

**Student:** Emanuel Bolaños Mora  
**Project:** Visual Studio Code  
**AI tool used:** OpenAI Codex CLI  
**Date:** September 2026  

## How I used AI
I used OpenAI Codex CLI inside my local VS Code repository so it could read the real project files. I first asked it to list the top-level directories and describe their contents. I then asked it to identify real files, classes, and functions that could support each of the seventeen course outcomes.

## Prompts used
1. “List the top-level directories in this repository and describe what each one contains.”
2. “Analyze this project against the seventeen course outcomes and cite real file paths, classes, or functions.”

## What the AI produced
Codex produced an initial draft of the seventeen outcome paragraphs and suggested relevant VS Code files, including `src/vs/base/common/event.ts`, `src/vs/platform/networkFilter/common/networkFilterService.ts`, and chat-related files under `src/vs/workbench/contrib/chat/`.

## My work
I chose VS Code, set up and synced my fork, created the wiki and `/docs` directory, captured the screenshots, reviewed the AI’s output, corrected wording and file-path errors, and decided which course outcomes VS Code supports strongly or weakly. I am responsible for verifying the cited files and defending the final analysis.
