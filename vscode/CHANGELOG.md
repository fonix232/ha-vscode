# Changelog

## 1.151.1.0

### VS Code 1.151.1

The update addresses these [security issues](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aclosed+milestone%3A1.151.1).

[Full release notes](https://code.visualstudio.com/updates/v1_151)

## 1.151.0.0

### VS Code 1.151.0

This week, keep agent work moving when you switch devices or disconnect, and spend less time writing Markdown syntax.

- [GitHub environments are generally available](https://code.visualstudio.com/updates/v1_151#github-environments-are-generally-available): Share your development machine so you can pick up an agent session from another device or Copilot experience.
- [Automations (Preview)](https://code.visualstudio.com/updates/v1_151#automations-on-github-environments-preview): Manage recurring tasks remotely or keep scheduled tasks running after all clients disconnect.
- [Apple container (Experimental)](https://code.visualstudio.com/updates/v1_151#run-dev-containers-with-apple-container-experimental): Run Dev Containers in the Agents window without Docker on Apple silicon Macs.
- [Custom agent handoffs (Experimental)](https://code.visualstudio.com/updates/v1_151#custom-agent-handoffs-in-the-agent-host-experimental): Move from planning to implementation without starting a new chat by handing off to another custom agent in an Agent Host session.
- [Markdown editor](https://code.visualstudio.com/updates/v1_151#insert-content-from-the-markdown-editor-gutter): Insert tables, code blocks, and Mermaid diagrams from the gutter, or [edit Mermaid flowcharts directly](https://code.visualstudio.com/updates/v1_151#edit-mermaid-flowcharts-in-the-markdown-editor-experimental) (Experimental).

[Full release notes](https://code.visualstudio.com/updates/v1_151)

## 1.150.0.0

### VS Code 1.150.0

This week, working across folders and repositories no longer requires separate sessions. Keep working from your phone or browser, and give agents the runtime context they need to help diagnose bugs.

<br/>

Join us live on December 15 for [**GitHub Copilot Day**](http://aka.ms/githubcopilotday?referrer=vs-code-release-notes) and see how to use Copilot wherever you work. Watch developers take real coding tasks from idea to merge, see how Copilot Fusion picks the right models for each task, and learn how automations can handle repeat work.

Happy coding!

- [Multi-root workspaces](https://code.visualstudio.com/updates/v1_150#multi-root-workspace-support-experimental): Work across multiple local folders and Git repositories in one Agents window session (Experimental).
- [Remote sessions (Experimental)](https://code.visualstudio.com/updates/v1_150#model-routers-on-remote-agent-hosts-experimental): Use your own model routers and model API keys across remote agent hosts.
- [Continue on web or mobile](https://code.visualstudio.com/updates/v1_150#continue-sessions-on-the-web-or-on-your-phone-experimental): Check progress or answer an agent's questions in your browser, or scan a QR code to pick up the session in GitHub Mobile (Experimental).
- [Debug session context](https://code.visualstudio.com/updates/v1_150#add-debug-session-context-to-chat): Attach a debug session or paused debugger items to chat so an agent can help diagnose a bug without you copying runtime details.
- [Sandbox profiles](https://code.visualstudio.com/updates/v1_150#sandbox-profiles-for-remote-environments): Reuse sandbox settings across remote agent hosts while applying different rules where needed.
- [SHA-256 Git repositories](https://code.visualstudio.com/updates/v1_150#support-for-sha-256-repositories): Work with repositories that use SHA-256 commit hashes in Source Control and agent workflows.

[Full release notes](https://code.visualstudio.com/updates/v1_150)

## 1.149.1.0

### VS Code 1.149.1

The update addresses these [security issues](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aclosed+milestone%3A1.149.1).

[Full release notes](https://code.visualstudio.com/updates/v1_149)

## 1.149.0.0

### VS Code 1.149.0

A faster, more capable editor at the core of all your workflows. This week, opt in to smoother scrolling and faster, lighter syntax highlighting, and preview PDFs right in VS Code. When it's time to review, catch hidden secrets with agentic security reviews.

- [Editor performance](https://code.visualstudio.com/updates/v1_149#editor-performance): Try GPU-accelerated rendering for smoother scrolling, and faster syntax highlighting with WebAssembly.
- [PDF preview](https://code.visualstudio.com/updates/v1_149#preview-pdf-files): Open PDF documents right in VS Code with text search, outline navigation, zoom, and side-by-side diffs in Source Control.
- [Model routers](https://code.visualstudio.com/updates/v1_149#model-router-configuration-editor-experimental): Create and manage model routers without writing YAML.
- [Dev Containers](https://code.visualstudio.com/updates/v1_149#agents-in-dev-containers): Reuse your Git credentials, continue editor chats without starting over, and try WSL containers without Docker.
- [Review changes](https://code.visualstudio.com/updates/v1_149#change-the-base-branch-for-branch-changes): Pick a different base branch for comparing agent work.
- [Secrets detection](https://code.visualstudio.com/updates/v1_149#detect-secrets-with-security-review-preview): Catch unstructured credentials like passwords with `/security-review`.

[Full release notes](https://code.visualstudio.com/updates/v1_149)

## 1.148.0.0

### VS Code 1.148.0

Keep agent work moving, even when you step away. This week, chat responses start faster and active agents can keep their hosts awake. Give a task its own Dev Container, and reclaim disk space from old worktrees without switching windows.

- [Keep agents going (Preview)](https://code.visualstudio.com/updates/v1_148#prevent-idle-sleep-while-an-agent-works-preview): Prevent idle sleep of the systemon supported hosts while agents work.
- [Worktree cleanup](https://code.visualstudio.com/updates/v1_148#worktree-cleanup-on-remote-hosts): Reclaim disk space from inactive agent worktrees on remote hosts.
- [Sandbox profiles (Experimental)](https://code.visualstudio.com/updates/v1_148#sandbox-profiles-for-remote-environments-experimental): Tailor sandbox rules to each remote agent host with reusable profiles.
- [Create Dev Containers (Experimental)](https://code.visualstudio.com/updates/v1_148#create-dev-containers-for-agent-sessions-experimental): Give an agent an isolated Linux workspace without writing a container configuration.
- [Agent chat performance](https://code.visualstudio.com/updates/v1_148#improved-chat-performance): Spend less time waiting for Agent Host chat responses to begin.

[Full release notes](https://code.visualstudio.com/updates/v1_148)

## 1.147.0.0

### VS Code 1.147.0

Have a task in mind but not ready to send it? This week, save requests as drafts or schedule them for later. When you're ready, let a model router match the task to your preferred model. And when a result is easier to show than explain, ask for a chart or mockup.

- [Send later (Experimental)](https://code.visualstudio.com/updates/v1_147#send-later-for-chat-requests-experimental): Schedule local agent requests and follow-ups for later in the Agents window.
- [Browser integration (Preview)](https://code.visualstudio.com/updates/v1_147#browser-integration): Let agents control your default browser, and preview remote HTML files without copying them to your machine.
- [Draft requests (Experimental)](https://code.visualstudio.com/updates/v1_147#save-and-resume-drafts-experimental): Keep multiple unsent requests with their context and configuration in the Agents window, ready to send when you are.
- [Customize assisted permissions](https://code.visualstudio.com/updates/v1_147#more-context-for-assisted-permissions): Tell the permission reviewer which actions you consider safe and which should need your approval.
- [Visual chat responses](https://code.visualstudio.com/updates/v1_147#html-previews-and-native-visuals-in-agent-responses): Review reports, mockups, and charts inline in the Agents window with HTML previews and experimental native visuals.
- [Model routers (Experimental)](https://code.visualstudio.com/updates/v1_147#decision-model-based-model-routers-experimental): Let a model router choose from your preferred models for different tasks.

[Full release notes](https://code.visualstudio.com/updates/v1_147)

## 1.146.0.0

### VS Code 1.146.0

Save your brainpower for the work that needs it. Inbox mode keeps the right sessions on your radar while agents take on model comparisons. Shape your agent workspace around the task with chat windows and extensions.

Happy coding!

- [Inbox mode (Experimental)](https://code.visualstudio.com/updates/v1_146#inbox-mode-for-sessions-experimental): Focus on sessions that need your attention across all your projects, and snooze others for later.
- [Model comparison (Preview)](https://code.visualstudio.com/updates/v1_146#model-comparison-improvements-preview): Compare results with Copilot Fusion in the mix, or let an agent run comparisons for you.
- [Chat windows (Preview)](https://code.visualstudio.com/updates/v1_146#chat-windows-preview): Give chats their own windows and rearrange chats, editors, and terminals to fit the task.
- [Extensions in the Agents window (Experimental)](https://code.visualstudio.com/updates/v1_146#install-and-manage-extensions-in-the-agents-window-experimental): Find and install extensions for a richer agent experience.
- [Local harness deprecation](https://code.visualstudio.com/updates/v1_146#copilot-harness-and-deprecation-of-the-local-harness): Move to the Copilot harness before the Local harness is removed in February 2027.

[Full release notes](https://code.visualstudio.com/updates/v1_146)

## 1.145.3.0

### VS Code 1.145.3

The update addresses these [security issues](https://github.com/microsoft/vscode/issues?q=milestone%3A1.145.3+state%3Aclosed+label%3Acandidate).

[Full release notes](https://code.visualstudio.com/updates/v1_145)

## 1.145.2.0

### VS Code 1.145.2

The update addresses these [issues](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aclosed+milestone%3A1.145.2).

[Full release notes](https://code.visualstudio.com/updates/v1_145)

## 1.145.1.0

### VS Code 1.145.1

The update addresses these [issues](https://github.com/microsoft/vscode/issues?q=is%3Aissue+is%3Aclosed+milestone%3A1.145.1).

[Full release notes](https://code.visualstudio.com/updates/v1_145)

## 1.144.0.0

### VS Code 1.144.0

This release helps you keep agent work moving across environments, find the right models for each task, and stay in control of changes and tool calls.

- [Session continuity](https://code.visualstudio.com/updates/v1_144#session-continuity): Manage remotes in one place and keep sessions and automations running even when your computer is off.
- [Copilot Fusion and model comparisons](https://code.visualstudio.com/updates/v1_144#models): Let Copilot choose and orchestrate models, or compare models side by side.
- [Image generation (Preview)](https://code.visualstudio.com/updates/v1_144#image-generation-in-copilot-preview): Create and edit images directly in chat.
- [Computer use (Experimental)](https://code.visualstudio.com/updates/v1_144#let-agents-use-desktop-apps-with-computer-use): Let agents use desktop apps on your computer.
- [Working set (Experimental)](https://code.visualstudio.com/updates/v1_144#review-copilot-file-edits-with-the-working-set-experimental): Keep or undo agent file edits in the editor.
- [Assisted permissions](https://code.visualstudio.com/updates/v1_144#assisted-permissions-are-generally-available): Reduce interruptions with automatic approval for tool calls that pass a risk check.
- [Customization marketplace](https://code.visualstudio.com/updates/v1_144#discover-marketplace-customizations-preview) and [Copilot connectors](https://code.visualstudio.com/updates/v1_144#connect-services-with-copilot-connectors-preview) (Preview): Discover skills and plugins for your workflow, and bring context from Slack, Notion, and other services into your agent sessions.

[Full release notes](https://code.visualstudio.com/updates/v1_144)

## 1.143.1.0

### VS Code 1.143.1

The update addresses these [issues](https://github.com/microsoft/vscode/pulls?q=is%3Apr+milestone%3A1.143.1+is%3Aclosed+label%3Acandidate).

[Full release notes](https://code.visualstudio.com/updates/v1_143)

## 1.143.0.0

### VS Code 1.143.0

This release makes the Copilot harness the default for new sessions and adds tools to compare models, reclaim storage, run models locally, and navigate file changes.

- [Copilot harness by default](https://code.visualstudio.com/updates/v1_143#copilot-harness-as-the-default): The default for new sessions, built on the Copilot SDK, lets you switch between editor and Agents window.
- [Compare models (Preview)](https://code.visualstudio.com/updates/v1_143#compare-model-results-preview): Run the same task with multiple models in the Agents window, then compare and combine their solutions.
- [Reclaim worktree storage (Experimental)](https://code.visualstudio.com/updates/v1_143#reclaim-storage-from-inactive-worktrees-experimental): Free disk space by reviewing and removing inactive agent session worktrees.
- [On-device models (Experimental)](https://code.visualstudio.com/updates/v1_143#run-copilot-models-on-your-device-experimental): Run MAI Code 1.1 Flash locally on your device for your agent tasks.
- [Multi-diff file list (Experimental)](https://code.visualstudio.com/updates/v1_143#multi-file-diff-editor-file-list-experimental): Keep an overview of and jump between changed files in the multi-file diff editor.

[Full release notes](https://code.visualstudio.com/updates/v1_143)

## 1.142.0.0

### VS Code 1.142.0

This release adds shared canvases for agent workflows, lets you move chats without losing context, expands the Markdown editor, and gives administrators more control over agent permissions.

- [Canvases (Preview)](https://code.visualstudio.com/updates/v1_142#canvases-preview): Collaborate with agents beyond chat using visual and interactive canvases.
- [Move chats](https://code.visualstudio.com/updates/v1_142#move-chats-between-folders-and-worktrees): Continue a chat in another folder or a new Git worktree without losing conversation history.
- [Markdown editor](https://code.visualstudio.com/updates/v1_142#markdown-editor): Work on Markdown files more efficiently with features like pasting images, renaming file links, or breadcrumb navigation.
- [Enterprise management](https://code.visualstudio.com/updates/v1_142#enterprise): Enforce agent sandboxing and permission policies while controlling which permission modes developers can use.
- [Redesigned model picker](https://code.visualstudio.com/updates/v1_142#redesigned-model-picker): Quickly switch between Copilot and BYOK contributed models, and manage effort levels and context windows more intuitively.

[Full release notes](https://code.visualstudio.com/updates/v1_142)

## 1.141.2.0

### VS Code 1.141.2

The update addresses these [issues](https://github.com/microsoft/vscode/pulls?q=is%3Apr+milestone%3A1.141.2+is%3Aclosed+label%3Acandidate).

[Full release notes](https://code.visualstudio.com/updates/v1_141)

## 1.141.1.0

### VS Code 1.141.1

The update addresses these [security issues](https://github.com/microsoft/vscode/pulls?q=is%3Apr+milestone%3A1.141.1+is%3Aclosed+label%3Acandidate).

[Full release notes](https://code.visualstudio.com/updates/v1_141)

## 1.141.0.0

### VS Code 1.141.0

This release makes it easier to manage agent sessions, protect agent workflows, edit columnar text, and work across GitHub Enterprise instances.

- [Clean up worktree storage](https://code.visualstudio.com/updates/v1_141#reclaim-storage-from-inactive-worktrees): Reclaim disk space from inactive agent session worktrees, on demand or automatically.
- [Cross-platform sandboxing](https://code.visualstudio.com/updates/v1_141#sandboxing-in-the-copilot-agent-host): Limit agent access to files and network resources on Windows, macOS, and Linux with terminal sandboxing.
- [Arrange sessions](https://code.visualstudio.com/updates/v1_141#arrange-sessions-in-a-grid): Compare and monitor multiple agent sessions side by side in a grid layout.
- [Continue external sessions](https://code.visualstudio.com/updates/v1_141#continue-local-external-copilot-sessions-without-reloading): Pick up local external Copilot and Codex conversations in VS Code without losing context.
- [Block pasting](https://code.visualstudio.com/updates/v1_141#spreading-block-pasting): Paste block rows across successive lines from a single cursor.
- [Multiple GitHub Enterprise instances](https://code.visualstudio.com/updates/v1_141#sign-in-to-multiple-github-enterprise-instances): Sign in to GHE.com and GitHub Enterprise Server accounts from the same VS Code window.

[Full release notes](https://code.visualstudio.com/updates/v1_141)

## 1.140.0.1

- Signed-in accounts (GitHub, Copilot and other extension credentials) now
  follow your Home Assistant user to every browser, device and HA URL. nginx
  pins VS Code's secret key half to the HA user and stores the encrypted
  secrets on the add-on (`/data/vscode/sync/`).
- You need to sign in to your accounts once more after this update.

## 1.140.0.0

### VS Code 1.140.0

This release expands agent workflows, improves worktree reuse, and adds enterprise AI controls.

- [Copilot harness](https://code.visualstudio.com/updates/v1_140#copilot-harness): Use the Copilot harness and get consistent agent behavior across Copilot products.
- [Multi-folder sessions (Experimental)](https://code.visualstudio.com/updates/v1_140#multi-folder-sessions-experimental): Work on tasks across multiple folders within a single agent session.
- [Remote delegation (Experimental)](https://code.visualstudio.com/updates/v1_140#delegate-tasks-to-remote-agent-hosts-experimental): Delegate tasks to connected remote agent hosts.
- [HydraFusion (Research Preview)](https://code.visualstudio.com/updates/v1_140#hydrafusion-model-orchestration-research-preview): Let multiple models draft, critique, and revise coding tasks without coordinating them yourself.
- [Shared worktree folders (Experimental)](https://code.visualstudio.com/updates/v1_140#reuse-ignored-folders-across-worktrees-experimental): Avoid repeated dependency installs and duplicated artifacts by reusing ignored folders across worktrees.
- [Enterprise controls](https://code.visualstudio.com/updates/v1_140#enterprise): Ensure everyone in your org follows AI version requirements and defaults.

[Full release notes](https://code.visualstudio.com/updates/v1_140)

## 1.139.1.0

### VS Code 1.139.1

The update addresses these [issues](https://github.com/microsoft/vscode/pulls?q=is%3Apr+milestone%3A1.139.1+is%3Aclosed+label%3Acandidate).

[Full release notes](https://code.visualstudio.com/updates/v1_139)

## 1.139.0.0

### VS Code 1.139.0

This release makes large agent session lists faster, extends Dev Container support to remote projects, and improves everyday editing.

- [Remote Dev Container sessions](https://code.visualstudio.com/updates/v1_139#run-agent-sessions-in-dev-containers-on-remote-hosts): Run agents inside your project's Dev Container on SSH, Tunnel, and WSL hosts.
- [Session list improvements](https://code.visualstudio.com/updates/v1_139#faster-session-list-loading): Load large session lists faster, fit more sessions on screen, and in-place session renaming.
- [Editor experience](https://code.visualstudio.com/updates/v1_139#editor-experience): Identify wrapped lines at a glance and avoid duplicate closing brackets as you type.

[Full release notes](https://code.visualstudio.com/updates/v1_139)

## 1.138.0.0

### VS Code 1.138.0

Welcome to the 1.138 release of Visual Studio Code. This release helps agents work in your project's development environment, gives Codex sessions more flexibility, and keeps completed sessions organized.

- [Agent sessions in Dev Containers](https://code.visualstudio.com/updates/v1_138#run-agent-sessions-in-local-dev-containers): Run agents with your project's tools and dependencies in a local Dev Container.
- [Expanded Codex harness](https://code.visualstudio.com/updates/v1_138#expanded-codex-support-in-the-agent-host): Continue Codex sessions across apps, choose between Copilot and ChatGPT subscriptions, and use VS Code tools.
- [Session cleanup (Preview)](https://code.visualstudio.com/updates/v1_138#keep-completed-sessions-organized-preview): Automatically mark merged sessions as done and optionally delete them after a grace period.

[Full release notes](https://code.visualstudio.com/updates/v1_138)

## 1.119.0.0

### VS Code 1.119.0

Welcome to the 1.119 release of Visual Studio Code. This release focuses on smoother agent interactions, enhanced observability, and more efficient trust and security controls.

- [Agent-browser interaction](https://code.visualstudio.com/updates/v1_119#sharing-browser-tabs-with-agents): Let agents discover and ask for integrated browser access.
- [Optimized token usage](https://code.visualstudio.com/updates/v1_119#optimized-token-usage-for-managing-todo-lists-experimental): Use a lightweight model to manage agent todo lists.
- [OpenTelemetry tracing](https://code.visualstudio.com/updates/v1_119#opentelemetry-tracing-for-agent-sessions): Monitor agent sessions with OpenTelemetry.
- [Trust and developer efficiency](https://code.visualstudio.com/updates/v1_119#trust-and-security): Get less interrupted by requests for network access or temp folder writes.
- [Markdown preview](https://code.visualstudio.com/updates/v1_119#swap-current-editor-to-markdown-preview): Quickly switch between Markdown source and preview.

[Full release notes](https://code.visualstudio.com/updates/v1_119)

## 1.118.1.2

- Fix: revert the `headers-more` nginx module from 1.118.1.1, which broke the VS Code installation in the image.

## 1.118.1.1

- Fix: auth (GitHub Copilot, Settings Sync) now survives addon restarts. nginx uses the `headers-more` module to rewrite the `vscode-secret-key-path` cookie to always reflect the current HA ingress token, so the mint-key endpoint is never stale.

## 1.118.1.0

- VS Code 1.118.1
- Fix page-refresh auth loss: nginx template with ingress path substitution routes `/_vscode-cli/mint-key` correctly through HA Supervisor ingress
- 4-part versioning (`{VSCODE_VERSION}.{ADDON_REVISION}`)

## 1.0.0

- Initial release
- Microsoft VS Code via `code serve-web`
- Home Assistant ingress integration
- Support for amd64 and aarch64
- Persistent extensions and settings storage
- Oh My Zsh with plugins
- Home Assistant CLI included
- Configurable workspace path, packages, and init commands
