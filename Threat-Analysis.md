## Threat Model

[View the full threat model report](https://github.com/bolanosmanny/vscode/blob/main/docs/threat_security.pdf)

The highest-rated risks are connection-token spoofing (6), connection-token disclosure (6), and tampering with remote workbench navigation URLs through a client-supplied `x-forwarded-prefix` header (4). The report also covers unauthorized webview access to remote workspace files (3).