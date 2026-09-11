## Build Notes

### Environment and Prerequisites
- macOS version: 26.6.2
- Node.js version: v24.18.0
- npm version: 11.16.0
- Node Version Manager (nvm)
- Git and a local clone of VS Code fork

### Commands Used

In the Vs Code repository folder, run:
```bash
cd ~/Documents/vscode
nvm use
npm install
npm run watch
```

In a Second terminal run:
```bash
cd ~/Documents/vscode
nvm use
./scripts/code.sh
```

The ```npm run watch``` command compiled the source and continues watching for changes. The ```./scripts/code.sh``` command launches the development version of vscode, called Code - OSS - Dev.

### Problem Encountered and Solution
When I first tried to run the project, Node.js said that it could not find the package ```@vscode/gulp-vinyl-zip```. This happened because the local project dependencies were not fully installed. I ran ```npm install``` and it was able to install the missing packages and allowed the project to run. ```@vscode/gulp-vinyl-zip``` is a VS Code build-tool dependency used by its Gulp-based build scripts to work with ZIP archive files. VS Code uses Gulp, a JavaScript task runner, to automate build tasks such as compiling source code, processing files, and preparing the development application.

### Documentation Accuracy
The Vs Code build documentation was accurate. The required Node.js setup, dependency installation, watch command, and startup scripts worked as described. My issue was making sure that ```npm install``` completed fully before attempting to start the project from source. Initial ```npm install``` took around 10 minutes to finish downloading all dependencies.

## Analysis and Design
Analysis for VS Code focuses on the real problem it solves for developers. For example, I would investigate how a developer opens a workspace, navigates folders, edits documents, installs extensions, and runs commands. The important concepts during analysis are the developer, workspace, folder, document, extension, and command. Analysis focuses on what users need to accomplish and the information the system must manage, rather than the TypeScript classes that implement those features.

Design focuses on deciding how VS Code should implement those needs. For example, VS Code separates code into layers such as `src/vs/base`, `src/vs/platform`, `src/vs/editor`, and `src/vs/workbench`. A design decision would determine which layer owns workspace information, how editor components communicate with services, and how events such as `Emitter<T>` notify other components when information changes. Analysis describes the developer’s problem; design decides the technical structure used to solve it.

## Initial Domain Model
```mermaid
classDiagram
    class Developer {
        name
    }

    class Workspace {
        name
    }

    class Folder {
        path
    }

    class Document {
        name
        language
    }

    class Extension {
        identifier
        version
    }

    class Command {
        title
    }

    Developer "0..*" --> "0..*" Workspace : opens
    Workspace "1" --> "1..*" Folder : contains
    Folder "1" --> "0..*" Document : contains
    Developer "0..*" --> "0..*" Extension : installs
    Extension "1" --> "0..*" Command : contributes
    Developer "0..*" --> "0..*" Command : invokes
```

## Representational Gap

| Domain concept | Where it lives in the code | How close is the match? |
|---|---|---|
| Workspace | `src/vs/platform/workspace/common/workspace.ts`, `IWorkspaceContextService` | Partial. The conceptual Workspace is represented through a service and several interfaces for workspace and folder data rather than one simple class. |
| Document | `src/vs/workbench/services/textfile/common/textFileEditorModel.ts`, `TextFileEditorModel` | Partial. This class represents an open text document and its save state, but the full domain concept is spread across editor models and file services. |
| Developer | `src/vs/platform/userDataProfile/common/userDataProfile.ts`, `IUserDataProfile` | Poor. A user data profile stores settings and extensions, but it does not represent the actual developer, their goals, or their work on a project. |

The poorest match is Developer. VS Code represents saved settings through `IUserDataProfile`, but it does not have one code object representing the human developer who opens workspaces, edits documents, and runs commands. This gap means that the developer’s goals and behavior are spread across many parts of the application instead of being represented in one clear place, which makes domain-level reasoning more difficult.

## Iteration in a Live Project

VS Code’s current development most resembles the Construction phase of the Unified Process, although it is a mature project that continues through recurring release cycles rather than moving through one phase only once. The current Git history includes focused implementation changes such as `chat: make the Stop button red while a request is running (#335579)` and `Bump xterm to 6.1.0-beta.304 (#335582)`. These are lower-risk improvements to an established architecture, which is characteristic of Construction. The project also has Transition work because releases are regularly shipped, but most ongoing contributor work involves improving and extending existing features.

A typical VS Code iteration begins with an issue or planned feature, followed by implementation in a pull request, review, testing, and merge into the main branch. The repository’s commit messages include pull-request numbers, showing that changes move through that workflow before merging. The project then performs release testing and publishes versions; for example, VS Code released versions 1.136.0, 1.136.1, and 1.136.2 during early September 2026. The VS Code team describes its cycle as plan, build, test, endgame, and ship, and recently moved toward a weekly shipping cadence. [VS Code releases](https://github.com/microsoft/vscode/releases) and [VS Code’s release-process description](https://code.visualstudio.com/blogs/2026/03/13/how-VS-Code-Builds-with-AI)