\# AI Agent Rules



\## Security Rules



The AI agent MAY create, edit, rename, and delete project files.

The AI agent MUST NOT install dependencies on the Windows host.

The AI agent MUST NOT run npm, node, pnpm, yarn, or npx on the Windows host.

All dependency installation must happen inside Docker containers.

All application execution must happen inside Docker containers.

Use Chainguard container images whenever possible.

Do not mount sensitive host directories into containers.

Never store secrets in source code.

Always document changes in the README when major project structure changes.

