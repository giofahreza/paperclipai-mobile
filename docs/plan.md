# Paperclip Mobile Feature Plan

## Goal

Build a Kotlin Multiplatform mobile app for managing a Paperclip server from a phone. The feature hierarchy below groups the capabilities exposed by the current endpoint inventory into mobile workflows. It is not a one-screen-per-route mapping: multiple endpoints often support one user task.

The endpoint inventory is documented in [endpoints.md](./endpoints.md). Routes that exist for service-to-service protocols, callbacks, maintenance, demos, or development are recorded separately so they are not mistaken for ordinary mobile screens.

## Feature hierarchy

- **Account, server connection, and access**
  - Connect to a Paperclip server, restore a session, and view the signed-in profile
  - Claim a board; create, list, and revoke board API keys
  - Start, poll, approve, cancel, and revoke CLI login challenges
  - Accept, preview, and revoke invites; view invite onboarding, logo, and available skills
  - Claim a board or join request; approve or reject company join requests
  - Manage company members, directory, access, roles, permissions, and grants
  - Promote or demote instance administrators
  - Create an OpenClaw invite prompt
  - View available skills and their content
  - Manage project, agent, and document resource memberships
  - Select a primary agent and manage user profile and preferences
  - Follow OAuth and integration authorization links back into the app

- **Company onboarding and setup**
  - Run the guided company onboarding conversation and greeting
  - Seed a new company and track onboarding progress
  - Complete agent setup checklists, including setup prompts, codes, cancellation, and completion
  - View company and agent setup state

- **Home, navigation, and company records**
  - View company dashboards, statistics, activity, and timeline
  - View agent organization charts and company branding
  - Browse company artifacts and feedback traces
  - Review agent-action audit history and export it
  - Create and view company activity entries
  - Browse current announcements, view announcement images or animations, and dismiss announcements
  - Manage folders and move items between folders
  - View sidebar badges and edit sidebar and workspace preferences
  - Browse recent tasks and resolve link previews

- **Inbox and attention**
  - View personal and company inboxes
  - View attention summaries, task lists, run history, and history
  - Claim, close, or transfer attention items
  - Configure inbox-agent policies for self or managed users
  - Dismiss inbox items and manage dismissals
  - Follow links from inbox items to issues, runs, approvals, or conversations

- **Issues and task execution**
  - Create, list, search, summarize, update, and delete issues
  - Manage labels, assignments, dependencies, subtasks, accepted plans, and issue trees
  - Claim, renew, release, complete, fail, or hand off work
  - Ask questions; approve, reject, confirm, or respond to pending interactions
  - Edit, reorder, interrupt, steer, or resolve queued comments
  - Mark issues read or unread; archive or restore inbox entries
  - View issue activity, comments, chats, heartbeat context, pending questions, privacy constraints, and feedback
  - Manage attachments, documents, annotations, reactions, revisions, locks, and restores
  - Read issue documents in batches and browse linked file content
  - Review and update work products
  - View linked external objects and refresh their summaries
  - View runs, active execution, logs, traces, context usage, cost summaries, and workspace operations
  - Inspect blockers, wakes, subtree diagnostics, watchdog state, and stalled-review decisions
  - Apply retries, releases, recovery actions, runner-goal actions, and monitor checks
  - Review issue access grants and revoke them
  - Browse file resources, link previews, and embedded MCP app views
  - Use remote browser sessions, including control, presence, viewer, viewport, and release
  - Configure browser cloud grant settings and profiles

- **Cases and case handoffs**
  - Create and update cases; view case types and linked issues
  - Add attachments and manage case documents
  - Annotate case documents, comment, react, review revisions, and restore versions
  - View case events and manage case-to-issue links
  - Create, inspect, retry, or cancel case handoffs

- **Chat, email, and voice**
  - Use board chat and agent chat with streamed responses
  - View and post agent commentary
  - Manage chat endpoints, conversations, principals, resources, and provider actions
  - Configure and test supported Slack and GitHub connections
  - Manage GitHub app setup, identity, repository access, and reviews
  - View publication and delivery status; resolve actions and replay failed deliveries
  - Search Slack, connect search, and use supported issue-level Slack tools
  - Manage email connections and inboxes; inspect addresses, deliveries, and issue tasks
  - Reconnect inboxes and resolve email deliveries
  - Manage voice phone settings and callbacks; handle incoming calls
  - View, end, and inspect voice sessions, notifications, reports, and history

- **Agent directory and configuration**
  - Hire, provision, qualify, and manage agents
  - Browse managed and remote agent profiles; manage built-in agents
  - View agent identity, avatar, organization placement, and setup progress
  - Browse and select agent avatars; upload or view company and profile images
  - Manage project access, permissions, interaction rules, and permission grants
  - View agent commentary and thread details
  - Edit agent configuration, instructions, and instruction paths
  - Review configuration revisions, diffs, candidates, and history; resolve or restore revisions
  - Manage agent keys, skills, MCP skills, and skill requests
  - Manage the current user's primary agent

- **Agent runtime and provider operations**
  - Pause, resume, wake, retry, clear errors, reset sessions, and terminate agents
  - View heartbeat runs, live runs, task sessions, runtime state, events, and logs
  - Inspect provider traces, reveal trace frames, download traces, and reproject workspace diffs
  - Resolve runtime requests and review watchdog decisions
  - View company observability settings and status; configure and test observability
  - Manage adapters: install, configure, override, reload, reinstall, and inspect schemas
  - Detect provider models and auth state; complete provider and setup-token login sessions
  - Manage AI connection pools; choose a default and inspect a pool
  - Complete local AI connection authorization and login attempts
  - Check connection identity, usage, active runs, provider auth, and model availability
  - Configure Dot, Grok, and Muse bindings, invitations, recovery, verification, routines, and qualification

- **Approvals and decisions**
  - List and inspect approvals; approve, reject, request revisions, resubmit, cancel, and comment
  - View issues linked to approvals
  - View decision queues, seed rules, items, and statistics
  - Triage, dismiss, cancel, archive, or revive decisions and queue items
  - Create decision bundles and archive proposals
  - Configure decision models; view availability and history; run tests
  - Create, preview, edit, export, and delete decision-training records
  - Configure fast-response models and settings; test and review availability and history
  - Review secret proposals, tool action requests, trust decisions, and other access approvals

- **Responsibilities, routines, and planning**
  - Create and manage responsibilities and responsibility areas
  - Delegate, file, unfile, and link responsibilities
  - Configure metrics and readings; view responsibility runs and summaries
  - Create, request, and review status reports
  - View responsibility dashboards and versions; restore dashboard versions
  - Review and accept or decline responsibility, bar, automation, and dashboard proposals
  - Manage routines, descriptions, annotations, revisions, and restore
  - Create, rotate, and remove routine triggers; run routines and inspect run history
  - Respond to routine suggestions and standing-check results
  - Manage goals, workflows, schedules, status cards, and summary slots
  - Dry-run, refresh, recompile, and edit status-card queries and summaries
  - Review status-card updates and summary revisions
  - Enable, disable, and run built-in agent routines

- **Projects, environments, and workspaces**
  - Create and manage projects, repositories, Git authorization, access members, and workspaces
  - View project environments and external-object summaries
  - Create, inspect, probe, update, and delete environments
  - Review environment capabilities, leases, secret references, and delete impact
  - Set up, relink, roll back, or remove custom image templates
  - Track custom-image setup and use its supported terminal session
  - Review workspace close readiness; reconcile branches and hand off logins
  - View workspace operations and use supported runtime commands and services
  - Manage issue workspaces and workspace repositories

- **Tools, MCP, plugins, and catalogs**
  - Browse tool galleries and examples; preview, install, probe, test, and manage applications
  - Configure tool profiles, policies, entries, grants, delegations, installations, and trust rules
  - Review tool activity, decisions, usage, test calls, review counts, and runtime health
  - Manage tool gateways, tokens, sessions, audits, MCP servers, runtime slots, and action approvals
  - Start or complete OAuth and machine sign-in flows; manage connection authorization
  - Review MCP connection and device-consent requests; complete consent and Dot pairing
  - View MCP app screens, messages, tool calls, and progress inside supported issues
  - Upload and download files for supported MCP integrations
  - Browse, install, audit, test, update, fork, star, rename, reset, and version company skills
  - Manage skill sources, policy evaluation, repositories, branches, files, comments, test inputs, test runs, and templates
  - Review and approve or decline MCP skill requests
  - Browse and install team catalog entries
  - Install, configure, test, enable, disable, upgrade, and inspect plugins
  - Use plugin-provided mobile-capable actions and views
  - Manage Tailscale connections, device login, and pairing

- **Security, secrets, and identity**
  - Manage company secrets, user secrets, secret definitions, and secret providers
  - Preview remote imports; review provider health and definition coverage
  - Review secret access events and usage; approve, reject, rotate, or revoke secrets
  - Configure prompt-injection prevention and test supported models
  - Manage workload identity settings and key rotation
  - Review issue access grants, agent permissions, and tool access policies

- **Costs and finance**
  - View spend by agent, model, provider, project, biller, or user
  - Review budgets, budget policies, quota windows, and budget incidents
  - Inspect invoices, subscriptions, finance events, and accounting health
  - Link, edit, or refresh subscriptions
  - Adjust costs and import provider costs
  - Review data-quality issues and run supported accounting inspection, repair, retry, and refresh actions

- **Company and instance administration**
  - Update company settings, branding, assets, and lifecycle
  - Preview, import, and export company data; track jobs, transfers, parts, and fidelity
  - Archive companies and review artifacts, timelines, statistics, and feedback traces
  - Manage instance settings, experimental settings, lifecycle, and task drain
  - View server health, readiness, liveness, and metrics; request a database backup
  - View cloud stacks and inference status; run supported inference migration actions

- **Live updates and mobile behavior**
  - Receive foreground company events and reconnect event streams
  - Stream chat responses and refresh issue, agent, and run state
  - Cache recent work and show clear offline status
  - Support notification preferences and deep links to invites, issues, runs, approvals, and inbox items
  - Support OS-level background push after backend support is added

- **Optional developer, protocol, and test capabilities**
  - Expose headless channel, member, post, thread, schema, identity-policy, schedule, and task-claim operations to authorized administrators if required
  - Offer the Smoke Lab only if mobile admins need fixture installation, OAuth test runs, and service controls
  - Offer the runner capability preview only if it becomes an intentional mobile experience:
    - Start or reconnect a preview session
    - Send and stream messages; invoke tools; interrupt, reset, or reconnect
    - Resolve pending interactions and manage supported session limits
  - Treat dynamic plugin routes as plugin-provided capabilities, available only when an installed plugin supports mobile views or actions
  - Keep runner control sockets, runtime tools, Muse receiver, customer-success inspection, provider webhooks, Cloud callbacks, public MCP transport, PostHog proxy, migration services, demos, standalone MCP servers, and plugin development servers in platform or developer scope
  - Keep OpenAPI documents, agent reflection documents, and internal service callbacks in developer or protocol scope

## Endpoint coverage and known gaps

- The feature tree covers the documented endpoint families as mobile features, administrator tools, or technical surfaces. It does not assign a separate screen to each HTTP method or route.
- Optional services, callbacks, webhooks, runner transports, and plugin-declared routes have deployment- or plugin-specific availability. Plugin behavior cannot be fully specified until installed plugins are known.
- The endpoint inventory contains no APNs or FCM device-token registration endpoint. Background push delivery therefore requires backend support; foreground event streams are available for live in-app updates.
- Some administrator, finance, provider-setup, and developer features may be deferred from an initial mobile release without changing the coverage map.
