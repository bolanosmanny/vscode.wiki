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