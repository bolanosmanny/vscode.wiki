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

Second terminal run:
```bash
cd ~/Documents/vscode
nvm use
./scripts/code.sh
```

The ```bash npm run watch``` command compiled the source and continues watching for changes. The ```bash ./scripts/code.sh``` command launches the development version of vscode, called Code - OSS - Dev.