# Paperclip server endpoints

This is a source-derived inventory of the HTTP surface in `./paperclipv2026.1202.0`. The ordinary REST routes are grouped by their owning route module; protocol ingress and dynamically supplied routes are listed separately. Route parameters use OpenAPI `{name}` notation. Query strings and request/response schemas are not repeated here.

## How to read this inventory

- The standard REST API is mounted at `/api` and exposed as an OpenAPI document at `GET /api/openapi.json`.
- The route list below follows the route modules and the mount prefixes in `server/src/app.ts`. The repository checks the route method/path inventory against the OpenAPI registry in `server/src/__tests__/openapi-routes.test.ts`; protocol routes intentionally excluded from OpenAPI are listed in the next section.
- For Express routes, tables list methods explicitly registered by Paperclip; standalone listeners show the methods they handle or leave unchecked. Express also serves `HEAD` for `GET` routes unless that path has an explicit `HEAD` handler.
- Express routers can synthesize `OPTIONS` responses for matching method-specific routes; these framework-generated responses are not separate route declarations in the tables. Raw Node listeners have their own method behavior.
- Many routes require a board session, board API key, agent token, or feature-specific credential. A listed path does not imply anonymous access.
- Some mounts are conditional on deployment configuration or services: public MCP, Dot/Grok, Better Auth, PostHog proxy, database backups, and server metrics are examples. Experimental features may also reject requests until enabled.
- This inventory covers the ordinary Paperclip application, its separately launched ephemeral-migration maintenance service, the optional runner capability tailnet preview gateway and `paperclip-runnerd` `listen_ws` transport, the runner Scenario Chat and Live Console demo listeners, the first-party Google Sheets and KV/Tasks MCP HTTP servers, and the plugin SDK's optional local UI dev server. It excludes process-local loopback callbacks, test fixtures and smoke servers, generic Vite frontend dev/preview servers, frontend static assets except where a mounted catch-all is itself part of a listed service, and outbound calls made by Paperclip to provider APIs.

## REST routes by module

### Access (`server/src/routes/access.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/admin/users` |
| GET, PUT | `/api/admin/users/{userId}/company-access` |
| POST | `/api/admin/users/{userId}/demote-instance-admin` |
| POST | `/api/admin/users/{userId}/promote-instance-admin` |
| GET, POST | `/api/board-api-keys` |
| DELETE | `/api/board-api-keys/{keyId}` |
| GET | `/api/board-claim/{token}` |
| POST | `/api/board-claim/{token}/claim` |
| POST | `/api/bootstrap/claim` |
| POST | `/api/cli-auth/challenges` |
| GET | `/api/cli-auth/challenges/{id}` |
| POST | `/api/cli-auth/challenges/{id}/approve` |
| POST | `/api/cli-auth/challenges/{id}/cancel` |
| GET | `/api/cli-auth/me` |
| POST | `/api/cli-auth/revoke-current` |
| GET, POST | `/api/companies/{companyId}/invites` |
| GET | `/api/companies/{companyId}/join-requests` |
| POST | `/api/companies/{companyId}/join-requests/{requestId}/approve` |
| POST | `/api/companies/{companyId}/join-requests/{requestId}/reject` |
| GET | `/api/companies/{companyId}/members` |
| PATCH | `/api/companies/{companyId}/members/{memberId}` |
| POST | `/api/companies/{companyId}/members/{memberId}/archive` |
| PATCH | `/api/companies/{companyId}/members/{memberId}/permissions` |
| PATCH | `/api/companies/{companyId}/members/{memberId}/role-and-grants` |
| POST | `/api/companies/{companyId}/openclaw/invite-prompt` |
| GET | `/api/companies/{companyId}/user-directory` |
| POST | `/api/invites/{inviteId}/revoke` |
| GET | `/api/invites/{token}` |
| POST | `/api/invites/{token}/accept` |
| GET | `/api/invites/{token}/logo` |
| GET | `/api/invites/{token}/onboarding` |
| GET | `/api/invites/{token}/onboarding.txt` |
| GET | `/api/invites/{token}/skills/index` |
| GET | `/api/invites/{token}/skills/{skillName}` |
| GET | `/api/invites/{token}/test-resolution` |
| POST | `/api/join-requests/{requestId}/claim-api-key` |
| GET | `/api/skills/available` |
| GET | `/api/skills/index` |
| GET | `/api/skills/{skillName}` |

### Activity (`server/src/routes/activity.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/activity` |
| GET | `/api/companies/{companyId}/audit/agent-actions` |
| GET | `/api/companies/{companyId}/audit/agent-actions.csv` |
| GET | `/api/heartbeat-runs/{runId}/issues` |
| GET | `/api/issues/{id}/activity` |
| GET | `/api/issues/{id}/context-usage` |
| GET | `/api/issues/{id}/runs` |

### Adapters (`server/src/routes/adapters.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/adapters` |
| POST | `/api/adapters/install` |
| GET, PATCH, DELETE | `/api/adapters/{type}` |
| GET | `/api/adapters/{type}/config-schema` |
| PATCH | `/api/adapters/{type}/override` |
| POST | `/api/adapters/{type}/reinstall` |
| POST | `/api/adapters/{type}/reload` |
| GET | `/api/adapters/{type}/ui-parser.js` |

### Agent Avatars (`server/src/routes/agent-avatars.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/agent-avatars/{version}/{palette}/{file}` |

### Agent Chat Messages (`server/src/routes/agent-chat-messages.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/agents/me/chat/messages` |

### Agent Commentary (`server/src/routes/agent-commentary.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/agent-commentary` |
| GET | `/api/companies/{companyId}/agent-commentary/{id}` |

### Agent Interaction Permissions (`server/src/routes/agent-interaction-permissions.ts`)

| Method | Path |
| --- | --- |
| GET, PATCH | `/api/agents/{id}/interaction-permissions` |

### Agent Observability (`server/src/routes/agent-observability.ts`)

| Method | Path |
| --- | --- |
| GET, PUT, DELETE | `/api/companies/{companyId}/observability` |
| GET | `/api/companies/{companyId}/observability/status` |
| POST | `/api/companies/{companyId}/observability/test` |

### Agent Permission Grants (`server/src/routes/agent-permission-grants.ts`)

| Method | Path |
| --- | --- |
| PATCH | `/api/agents/{id}/permission-grants` |

### Agent Profile Avatar (`server/src/routes/agent-profile-avatar.ts`)

| Method | Path |
| --- | --- |
| PUT | `/api/companies/{companyId}/agents/{agentId}/avatar` |

### Agent Project Access (`server/src/routes/agent-project-access.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/agents/{id}/project-access` |

### Agent Setup Progress (`server/src/routes/agent-setup-progress.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/agent-setup-progress/{id}` |
| POST | `/api/companies/{companyId}/agent-setup-progress` |

### Agents (`server/src/routes/agents.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/agents/me` |
| GET | `/api/agents/me/inbox-lite` |
| GET | `/api/agents/me/inbox/mine` |
| GET, PATCH, DELETE | `/api/agents/{id}` |
| POST | `/api/agents/{id}/approve` |
| POST | `/api/agents/{id}/claude-login` |
| POST | `/api/agents/{id}/clear-error` |
| GET | `/api/agents/{id}/config-revisions` |
| GET | `/api/agents/{id}/config-revisions/{revisionId}` |
| POST | `/api/agents/{id}/config-revisions/{revisionId}/rollback` |
| GET | `/api/agents/{id}/configuration` |
| POST | `/api/agents/{id}/connection-intents/{interactionId}/adopt` |
| POST | `/api/agents/{id}/heartbeat/invoke` |
| GET | `/api/agents/{id}/identity` |
| GET, PATCH | `/api/agents/{id}/instructions-bundle` |
| GET | `/api/agents/{id}/instructions-bundle/candidates` |
| POST | `/api/agents/{id}/instructions-bundle/candidates/{runId}/resolve` |
| GET | `/api/agents/{id}/instructions-bundle/diff` |
| GET, PUT, DELETE | `/api/agents/{id}/instructions-bundle/file` |
| GET | `/api/agents/{id}/instructions-bundle/history` |
| POST | `/api/agents/{id}/instructions-bundle/restore` |
| GET | `/api/agents/{id}/instructions-bundle/revision/{revisionId}` |
| PATCH | `/api/agents/{id}/instructions-path` |
| GET, POST | `/api/agents/{id}/keys` |
| DELETE | `/api/agents/{id}/keys/{keyId}` |
| POST | `/api/agents/{id}/lifecycle/retry` |
| POST | `/api/agents/{id}/pause` |
| PATCH | `/api/agents/{id}/permissions` |
| POST | `/api/agents/{id}/qualify-runner` |
| POST | `/api/agents/{id}/resume` |
| GET | `/api/agents/{id}/runtime-state` |
| POST | `/api/agents/{id}/runtime-state/reset-session` |
| GET | `/api/agents/{id}/skills` |
| POST | `/api/agents/{id}/skills/sync` |
| GET | `/api/agents/{id}/task-sessions` |
| POST | `/api/agents/{id}/terminate` |
| POST | `/api/agents/{id}/wakeup` |
| GET | `/api/companies/{companyId}/adapters/{type}/auth-signal` |
| GET | `/api/companies/{companyId}/adapters/{type}/detect-model` |
| POST | `/api/companies/{companyId}/adapters/{type}/login-sessions` |
| GET | `/api/companies/{companyId}/adapters/{type}/login-sessions/active` |
| GET | `/api/companies/{companyId}/adapters/{type}/login-sessions/{sessionId}` |
| POST | `/api/companies/{companyId}/adapters/{type}/login-sessions/{sessionId}/cancel` |
| GET | `/api/companies/{companyId}/adapters/{type}/models` |
| POST | `/api/companies/{companyId}/adapters/{type}/test-environment` |
| GET | `/api/companies/{companyId}/agent-configurations` |
| POST | `/api/companies/{companyId}/agent-hires` |
| GET, POST | `/api/companies/{companyId}/agents` |
| GET | `/api/companies/{companyId}/assigned-work-invariant` |
| GET | `/api/companies/{companyId}/claude-oauth-token-status` |
| GET | `/api/companies/{companyId}/heartbeat-runs` |
| GET | `/api/companies/{companyId}/live-runs` |
| GET | `/api/companies/{companyId}/org` |
| GET | `/api/companies/{companyId}/org.png` |
| GET | `/api/companies/{companyId}/org.svg` |
| GET | `/api/companies/{companyId}/provider-traces` |
| POST | `/api/companies/{companyId}/setup-token-login-sessions` |
| GET | `/api/companies/{companyId}/setup-token-login-sessions/active` |
| GET | `/api/companies/{companyId}/setup-token-login-sessions/{sessionId}` |
| POST | `/api/companies/{companyId}/setup-token-login-sessions/{sessionId}/cancel` |
| POST | `/api/companies/{companyId}/setup-token-login-sessions/{sessionId}/code` |
| POST | `/api/companies/{companyId}/setup-token-login-sessions/{sessionId}/completion` |
| GET | `/api/companies/{companyId}/setup-token-login-sessions/{sessionId}/prompt` |
| GET | `/api/heartbeat-runs/{runId}` |
| POST | `/api/heartbeat-runs/{runId}/cancel` |
| GET | `/api/heartbeat-runs/{runId}/events` |
| GET | `/api/heartbeat-runs/{runId}/log` |
| GET, DELETE | `/api/heartbeat-runs/{runId}/provider-trace` |
| GET | `/api/heartbeat-runs/{runId}/provider-trace/download` |
| POST | `/api/heartbeat-runs/{runId}/provider-trace/frames/{frameId}/reveal` |
| POST | `/api/heartbeat-runs/{runId}/provider-trace/reproject-workspace-diffs` |
| POST | `/api/heartbeat-runs/{runId}/runtime-requests/{requestId}/resolve` |
| POST | `/api/heartbeat-runs/{runId}/watchdog-decisions` |
| GET | `/api/heartbeat-runs/{runId}/workspace-operations` |
| GET | `/api/instance/scheduler-heartbeats` |
| GET | `/api/issues/{issueId}/active-run` |
| GET | `/api/issues/{issueId}/execution` |
| GET | `/api/issues/{issueId}/live-runs` |
| GET | `/api/workspace-operations/{operationId}/log` |

### Ai Connections (`server/src/routes/ai-connections.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/ai-connection-pools` |
| DELETE | `/api/companies/{companyId}/ai-connection-pools/{poolId}` |
| GET | `/api/companies/{companyId}/ai-connection-pools/{poolId}/inspection` |
| GET, POST | `/api/companies/{companyId}/ai-connections` |
| PUT | `/api/companies/{companyId}/ai-connections/default` |
| POST | `/api/companies/{companyId}/ai-connections/local` |
| POST | `/api/companies/{companyId}/ai-connections/local/attempts` |
| DELETE | `/api/companies/{companyId}/ai-connections/local/attempts/{sessionId}` |
| POST | `/api/companies/{companyId}/ai-connections/local/attempts/{sessionId}/code` |
| POST | `/api/companies/{companyId}/ai-connections/local/check` |
| GET | `/api/companies/{companyId}/ai-connections/login/{sessionId}` |
| GET | `/api/companies/{companyId}/ai-connections/login/{sessionId}/setup` |
| GET | `/api/companies/{companyId}/ai-connections/{connectionId}/active-runs` |
| GET | `/api/companies/{companyId}/ai-connections/{connectionId}/identity` |
| GET | `/api/companies/{companyId}/ai-connections/{connectionId}/usage` |

### Announcements (`server/src/routes/announcements.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/announcements/current` |
| GET | `/api/announcements/{id}/animation` |
| POST | `/api/announcements/{id}/dismiss` |
| GET | `/api/announcements/{id}/image` |

### Approvals (`server/src/routes/approvals.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/approvals/{id}` |
| POST | `/api/approvals/{id}/approve` |
| POST | `/api/approvals/{id}/cancel` |
| GET, POST | `/api/approvals/{id}/comments` |
| GET | `/api/approvals/{id}/issues` |
| POST | `/api/approvals/{id}/reject` |
| POST | `/api/approvals/{id}/request-revision` |
| POST | `/api/approvals/{id}/resubmit` |
| GET, POST | `/api/companies/{companyId}/approvals` |

### Assets (`server/src/routes/assets.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/assets/{assetId}/content` |
| POST | `/api/companies/{companyId}/assets/images` |
| POST | `/api/companies/{companyId}/logo` |

### Attention (`server/src/routes/attention.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/attention` |
| GET | `/api/companies/{companyId}/attention/history` |
| GET | `/api/companies/{companyId}/attention/run-history` |
| GET | `/api/companies/{companyId}/attention/summary` |
| GET | `/api/companies/{companyId}/attention/tasks` |
| POST | `/api/companies/{companyId}/attention/{sourceKind}/{sourceId}/claim` |
| POST | `/api/companies/{companyId}/attention/{sourceKind}/{sourceId}/close` |
| POST | `/api/companies/{companyId}/attention/{sourceKind}/{sourceId}/transfer` |

### Auth (`server/src/routes/auth.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/auth/get-session` |
| GET, PATCH | `/api/auth/profile` |

### Board Chat (`server/src/routes/board-chat.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/board/chat/stream` |

### Browser Use (`server/src/routes/browser-use.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/browser-use-cloud/grants/{grantId}/profiles` |
| GET, PUT | `/api/companies/{companyId}/browser-use-cloud/grants/{grantId}/settings` |
| GET | `/api/issues/{issueId}/browsers` |
| POST | `/api/issues/{issueId}/browsers/{browserId}/control` |
| POST | `/api/issues/{issueId}/browsers/{browserId}/presence` |
| GET | `/api/issues/{issueId}/browsers/{browserId}/viewer` |
| POST | `/api/issues/{issueId}/browsers/{browserId}/viewport` |
| POST | `/api/issues/{issueId}/browsers/{browserId}/viewport/release` |

### Built In Agents (`server/src/routes/built-in-agents.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/built-in-agents` |
| POST | `/api/companies/{companyId}/built-in-agents/{key}/provision` |
| POST | `/api/companies/{companyId}/built-in-agents/{key}/reconcile` |
| POST | `/api/companies/{companyId}/built-in-agents/{key}/reset` |
| POST | `/api/companies/{companyId}/built-in-agents/{key}/routines/{routineKey}/disable` |
| POST | `/api/companies/{companyId}/built-in-agents/{key}/routines/{routineKey}/enable` |
| POST | `/api/companies/{companyId}/built-in-agents/{key}/routines/{routineKey}/run` |
| GET | `/api/companies/{companyId}/built-in-agents/{key}/status` |

### Case Handoffs (`server/src/routes/case-handoffs.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/cases/{caseId}/handoffs` |
| POST | `/api/cases/{caseId}/handoffs/{handoffId}/cancel` |
| POST | `/api/cases/{caseId}/handoffs/{handoffId}/retry` |
| POST | `/api/companies/{companyId}/case-handoffs` |

### Cases (`server/src/routes/cases.ts`)

| Method | Path |
| --- | --- |
| GET, PATCH | `/api/cases/{id}` |
| POST | `/api/cases/{id}/attachments` |
| GET, PUT, DELETE | `/api/cases/{id}/documents/{key}` |
| GET, POST | `/api/cases/{id}/documents/{key}/annotations` |
| GET, PATCH | `/api/cases/{id}/documents/{key}/annotations/{threadId}` |
| POST | `/api/cases/{id}/documents/{key}/annotations/{threadId}/comments` |
| PUT, DELETE | `/api/cases/{id}/documents/{key}/annotations/{threadId}/comments/{commentId}/reactions/{reaction}` |
| POST | `/api/cases/{id}/documents/{key}/lock` |
| GET | `/api/cases/{id}/documents/{key}/revisions` |
| POST | `/api/cases/{id}/documents/{key}/revisions/{revisionId}/restore` |
| POST | `/api/cases/{id}/documents/{key}/unlock` |
| GET | `/api/cases/{id}/events` |
| POST | `/api/cases/{id}/links` |
| GET, POST | `/api/companies/{companyId}/cases` |
| GET | `/api/companies/{companyId}/cases/types` |
| GET | `/api/issues/{issueId}/cases` |

### Chat Channels (`server/src/routes/chat-channels.ts`)

| Method | Path |
| --- | --- |
| GET, PATCH | `/api/chat-endpoints/{endpointId}` |
| POST | `/api/chat-endpoints/{endpointId}/actions/{actionId}/resolve` |
| GET | `/api/chat-endpoints/{endpointId}/activity` |
| GET | `/api/chat-endpoints/{endpointId}/conversations` |
| POST | `/api/chat-endpoints/{endpointId}/conversations/{conversationId}/publications` |
| GET | `/api/chat-endpoints/{endpointId}/conversations/{conversationId}/publications/{publicationId}/status` |
| POST | `/api/chat-endpoints/{endpointId}/deliveries/{deliveryId}/replay` |
| POST | `/api/chat-endpoints/{endpointId}/finish` |
| POST | `/api/chat-endpoints/{endpointId}/github/app` |
| GET, PUT | `/api/chat-endpoints/{endpointId}/github/configuration` |
| PUT | `/api/chat-endpoints/{endpointId}/github/draft` |
| POST | `/api/chat-endpoints/{endpointId}/github/identity` |
| POST | `/api/chat-endpoints/{endpointId}/github/identity/confirm` |
| POST | `/api/chat-endpoints/{endpointId}/github/identity/start` |
| POST | `/api/chat-endpoints/{endpointId}/github/people/lookup` |
| GET | `/api/chat-endpoints/{endpointId}/github/personal-connections` |
| PUT | `/api/chat-endpoints/{endpointId}/github/progress` |
| POST | `/api/chat-endpoints/{endpointId}/github/registration` |
| POST | `/api/chat-endpoints/{endpointId}/github/registration/restart` |
| GET | `/api/chat-endpoints/{endpointId}/github/repositories` |
| PUT | `/api/chat-endpoints/{endpointId}/github/repositories/access` |
| POST | `/api/chat-endpoints/{endpointId}/github/repositories/refresh` |
| GET | `/api/chat-endpoints/{endpointId}/github/reviews` |
| GET | `/api/chat-endpoints/{endpointId}/github/reviews/{reviewId}` |
| POST | `/api/chat-endpoints/{endpointId}/github/setup` |
| POST | `/api/chat-endpoints/{endpointId}/github/verify` |
| POST | `/api/chat-endpoints/{endpointId}/photon/inspect` |
| GET | `/api/chat-endpoints/{endpointId}/principals` |
| DELETE | `/api/chat-endpoints/{endpointId}/principals/{principalId}/link` |
| POST | `/api/chat-endpoints/{endpointId}/principals/{principalId}/link-intent` |
| POST | `/api/chat-endpoints/{endpointId}/provider-work/{actionId}/retry` |
| POST | `/api/chat-endpoints/{endpointId}/publications/{publicationId}/replay` |
| POST | `/api/chat-endpoints/{endpointId}/publications/{publicationId}/resolve` |
| GET, PUT | `/api/chat-endpoints/{endpointId}/resources` |
| POST | `/api/chat-endpoints/{endpointId}/setup` |
| POST | `/api/chat-endpoints/{endpointId}/setup-secret` |
| POST | `/api/chat-endpoints/{endpointId}/slack/install` |
| POST | `/api/chat-endpoints/{endpointId}/slack/managed/authorize` |
| POST | `/api/chat-endpoints/{endpointId}/slack/managed/provision` |
| POST | `/api/chat-endpoints/{endpointId}/slack/registration` |
| POST | `/api/chat-endpoints/{endpointId}/slack/resume` |
| POST | `/api/chat-endpoints/{endpointId}/slack/test-message` |
| POST | `/api/chat-endpoints/{endpointId}/test` |
| GET | `/api/chat-endpoints/{endpointId}/test-status` |
| POST | `/api/chat-identity-links/confirm` |
| GET | `/api/chat-identity-links/preview` |
| POST | `/api/chat-identity-links/request-access` |
| GET | `/api/chat-slack/managed/oauth/callback` |
| GET | `/api/chat-slack/oauth/callback` |
| GET, POST | `/api/companies/{companyId}/chat-endpoints` |
| DELETE | `/api/companies/{companyId}/chat-slack/manager-grants/{grantId}` |
| GET | `/api/companies/{companyId}/chat-slack/setup-options` |
| GET | `/api/issues/{issueId}/chat-binding` |

### Cloud (`server/src/routes/cloud.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/cloud/stacks` |

### Cloud Inference (`server/src/routes/cloud-inference.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/companies/{companyId}/cloud-inference/migrate` |
| GET | `/api/companies/{companyId}/cloud-inference/status` |
| POST | `/api/companies/{companyId}/cloud-inference/telemetry` |

### Companies (`server/src/routes/companies.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies` |
| POST | `/api/companies/import` |
| GET | `/api/companies/import/jobs/{jobId}` |
| POST | `/api/companies/import/preview` |
| POST | `/api/companies/import/transfers` |
| GET | `/api/companies/import/transfers/{transferId}` |
| POST | `/api/companies/import/transfers/{transferId}/apply` |
| PUT | `/api/companies/import/transfers/{transferId}/parts/{partIndex}` |
| POST | `/api/companies/import/transfers/{transferId}/preview` |
| GET | `/api/companies/issues` |
| GET | `/api/companies/stats` |
| GET, PATCH, DELETE | `/api/companies/{companyId}` |
| POST | `/api/companies/{companyId}/archive` |
| GET | `/api/companies/{companyId}/artifacts` |
| PATCH | `/api/companies/{companyId}/branding` |
| POST | `/api/companies/{companyId}/export` |
| GET | `/api/companies/{companyId}/export/fidelity` |
| POST | `/api/companies/{companyId}/exports` |
| POST | `/api/companies/{companyId}/exports/preview` |
| GET | `/api/companies/{companyId}/feedback-traces` |
| POST | `/api/companies/{companyId}/imports/apply` |
| POST | `/api/companies/{companyId}/imports/preview` |
| GET | `/api/companies/{companyId}/timeline` |

### Company Skill Policy (`server/src/routes/company-skill-policy.ts`)

| Method | Path |
| --- | --- |
| GET, PUT, DELETE | `/api/companies/{companyId}/skill-policy` |
| POST | `/api/companies/{companyId}/skill-policy/evaluate` |

### Company Skills (`server/src/routes/company-skills.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/skill-sources` |
| POST | `/api/companies/{companyId}/skill-sources/adopt-project` |
| POST | `/api/companies/{companyId}/skill-sources/discover` |
| POST | `/api/companies/{companyId}/skill-sources/preview` |
| GET | `/api/companies/{companyId}/skill-sources/project-repositories` |
| GET | `/api/companies/{companyId}/skill-sources/repositories` |
| GET, PATCH, DELETE | `/api/companies/{companyId}/skill-sources/{sourceId}` |
| GET | `/api/companies/{companyId}/skill-sources/{sourceId}/branches` |
| POST | `/api/companies/{companyId}/skill-sources/{sourceId}/refresh` |
| PATCH | `/api/companies/{companyId}/skill-sources/{sourceId}/settings` |
| GET, POST | `/api/companies/{companyId}/skill-test-run-templates` |
| PATCH, DELETE | `/api/companies/{companyId}/skill-test-run-templates/{templateId}` |
| GET, POST | `/api/companies/{companyId}/skills` |
| POST | `/api/companies/{companyId}/skills/browse-project` |
| GET | `/api/companies/{companyId}/skills/categories` |
| POST | `/api/companies/{companyId}/skills/import` |
| POST | `/api/companies/{companyId}/skills/install-catalog` |
| POST | `/api/companies/{companyId}/skills/scan-projects` |
| GET, PATCH, DELETE | `/api/companies/{companyId}/skills/{skillId}` |
| POST | `/api/companies/{companyId}/skills/{skillId}/audit` |
| GET, POST | `/api/companies/{companyId}/skills/{skillId}/comments` |
| PATCH, DELETE | `/api/companies/{companyId}/skills/{skillId}/comments/{commentId}` |
| GET, PATCH, DELETE | `/api/companies/{companyId}/skills/{skillId}/files` |
| POST | `/api/companies/{companyId}/skills/{skillId}/fork` |
| GET | `/api/companies/{companyId}/skills/{skillId}/fork-precheck` |
| POST | `/api/companies/{companyId}/skills/{skillId}/install-update` |
| POST | `/api/companies/{companyId}/skills/{skillId}/rename` |
| POST | `/api/companies/{companyId}/skills/{skillId}/reset` |
| POST, DELETE | `/api/companies/{companyId}/skills/{skillId}/star` |
| GET, POST | `/api/companies/{companyId}/skills/{skillId}/test-inputs` |
| PATCH, DELETE | `/api/companies/{companyId}/skills/{skillId}/test-inputs/{inputId}` |
| GET, POST | `/api/companies/{companyId}/skills/{skillId}/test-runs` |
| GET, DELETE | `/api/companies/{companyId}/skills/{skillId}/test-runs/{runId}` |
| POST | `/api/companies/{companyId}/skills/{skillId}/test-runs/{runId}/cancel` |
| GET | `/api/companies/{companyId}/skills/{skillId}/update-diff` |
| GET | `/api/companies/{companyId}/skills/{skillId}/update-status` |
| GET, POST | `/api/companies/{companyId}/skills/{skillId}/versions` |
| GET | `/api/companies/{companyId}/skills/{skillId}/versions/{versionId}` |
| GET | `/api/skills/catalog` |
| GET | `/api/skills/catalog/{catalogId}` |
| GET | `/api/skills/catalog/{catalogId}/files` |

### Connection Intents (`server/src/routes/connection-intents.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/connection-intents/{interactionId}/complete` |
| POST | `/api/connection-intents/{interactionId}/decline` |
| POST | `/api/connection-intents/{interactionId}/phase` |
| GET | `/api/connection-intents/{interactionId}/setup-options` |

### Costs (`server/src/routes/costs.ts`)

| Method | Path |
| --- | --- |
| PATCH | `/api/agents/{agentId}/budgets` |
| GET, POST | `/api/companies/{companyId}/accounting/events/{eventId}/adjustments` |
| GET | `/api/companies/{companyId}/accounting/health` |
| GET | `/api/companies/{companyId}/accounting/inspect` |
| GET, POST | `/api/companies/{companyId}/accounting/invoices` |
| GET | `/api/companies/{companyId}/accounting/invoices/{invoiceId}` |
| POST | `/api/companies/{companyId}/accounting/provider-costs/import` |
| POST | `/api/companies/{companyId}/accounting/repair` |
| POST | `/api/companies/{companyId}/accounting/retry` |
| POST | `/api/companies/{companyId}/budget-incidents/{incidentId}/resolve` |
| PATCH | `/api/companies/{companyId}/budgets` |
| GET | `/api/companies/{companyId}/budgets/overview` |
| POST | `/api/companies/{companyId}/budgets/policies` |
| POST | `/api/companies/{companyId}/cost-events` |
| GET | `/api/companies/{companyId}/costs/by-agent` |
| GET | `/api/companies/{companyId}/costs/by-agent-model` |
| GET | `/api/companies/{companyId}/costs/by-biller` |
| GET | `/api/companies/{companyId}/costs/by-project` |
| GET | `/api/companies/{companyId}/costs/by-provider` |
| GET | `/api/companies/{companyId}/costs/by-user` |
| GET | `/api/companies/{companyId}/costs/data-quality` |
| GET | `/api/companies/{companyId}/costs/finance-by-biller` |
| GET | `/api/companies/{companyId}/costs/finance-by-kind` |
| GET | `/api/companies/{companyId}/costs/finance-events` |
| GET | `/api/companies/{companyId}/costs/finance-summary` |
| GET | `/api/companies/{companyId}/costs/quota-windows` |
| POST | `/api/companies/{companyId}/costs/retry-accounting` |
| GET | `/api/companies/{companyId}/costs/subscriptions` |
| POST | `/api/companies/{companyId}/costs/subscriptions/refresh` |
| PATCH | `/api/companies/{companyId}/costs/subscriptions/{subscriptionId}` |
| POST | `/api/companies/{companyId}/costs/subscriptions/{subscriptionId}/link` |
| GET | `/api/companies/{companyId}/costs/summary` |
| GET | `/api/companies/{companyId}/costs/window-spend` |
| POST | `/api/companies/{companyId}/finance-events` |
| GET | `/api/issues/{id}/cost-summary` |

### Dashboard (`server/src/routes/dashboard.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/dashboard` |
| GET | `/api/companies/{companyId}/recovery-observability` |

### Decision Models (`server/src/routes/decision-models.ts`)

| Method | Path |
| --- | --- |
| GET, PUT | `/api/companies/{companyId}/decision-model` |
| GET | `/api/companies/{companyId}/decision-model/availability` |
| GET | `/api/companies/{companyId}/decision-model/history` |
| POST | `/api/companies/{companyId}/decision-model/test` |

### Decision Queues (`server/src/routes/decision-queues.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/decision-queue-seed-rules` |
| GET, POST | `/api/companies/{companyId}/decision-queues` |
| PATCH | `/api/companies/{companyId}/decision-queues/{key}` |
| GET, POST | `/api/companies/{companyId}/decision-queues/{key}/items` |
| DELETE | `/api/companies/{companyId}/decision-queues/{key}/items/{sourceKind}/{sourceId}` |
| PATCH | `/api/companies/{companyId}/decision-retention/{sourceKind}/{sourceId}` |
| POST | `/api/companies/{companyId}/decision-retention/{sourceKind}/{sourceId}/archive` |
| POST | `/api/companies/{companyId}/decision-retention/{sourceKind}/{sourceId}/revive` |
| GET, PUT | `/api/companies/{companyId}/decision-triage/{sourceKind}/{sourceId}` |

### Decision Training (`server/src/routes/decision-training.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/decision-training` |
| GET | `/api/companies/{companyId}/decision-training/export.jsonl` |
| POST | `/api/companies/{companyId}/decision-training/preview` |
| GET, PATCH, DELETE | `/api/decision-training/{id}` |

### Decisions (`server/src/routes/decisions.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/companies/{companyId}/decision-archive-proposals` |
| POST | `/api/companies/{companyId}/decision-bundles` |
| GET, POST | `/api/companies/{companyId}/decisions` |
| GET | `/api/companies/{companyId}/decisions/stats` |
| GET | `/api/decisions/{id}` |
| POST | `/api/decisions/{id}/cancel` |
| POST | `/api/decisions/{id}/decide` |
| POST | `/api/decisions/{id}/dismiss` |

### Dot Runner (`server/src/routes/dot-runner.ts`)

| Method | Path |
| --- | --- |
| GET, POST, DELETE | `/api/companies/{companyId}/agents/{agentId}/dot-binding` |
| POST | `/api/companies/{companyId}/agents/{agentId}/dot-binding/event-test` |
| GET, POST | `/api/companies/{companyId}/dot-invitations` |

### Email (`server/src/routes/email.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/email/connections` |
| POST | `/api/companies/{companyId}/email/connections/{connectionId}/check-address` |
| POST | `/api/companies/{companyId}/email/connections/{connectionId}/inspect` |
| GET | `/api/companies/{companyId}/email/deliveries/{publicationId}` |
| POST | `/api/companies/{companyId}/email/deliveries/{publicationId}/resolve` |
| GET, POST | `/api/companies/{companyId}/email/inboxes` |
| POST | `/api/companies/{companyId}/email/inspect` |
| POST | `/api/companies/{companyId}/email/send` |
| GET | `/api/companies/{companyId}/email/tasks/{issueId}` |
| POST | `/api/email/inboxes/{endpointId}/control` |
| POST | `/api/email/inboxes/{endpointId}/reconnect` |

### Environments (`server/src/routes/environments.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/environments` |
| GET | `/api/companies/{companyId}/environments/capabilities` |
| POST | `/api/companies/{companyId}/environments/probe-config` |
| GET | `/api/environment-custom-image-setup-sessions/{sessionId}` |
| POST | `/api/environment-custom-image-setup-sessions/{sessionId}/cancel` |
| POST | `/api/environment-custom-image-setup-sessions/{sessionId}/finish` |
| POST | `/api/environment-custom-image-setup-sessions/{sessionId}/terminal-session-token` |
| GET | `/api/environment-leases/{leaseId}` |
| POST | `/api/environments/{environmentId}/custom-image-setup-sessions` |
| GET, DELETE | `/api/environments/{environmentId}/custom-image-template` |
| POST | `/api/environments/{environmentId}/custom-image-template/relink` |
| POST | `/api/environments/{environmentId}/custom-image-template/rollback` |
| GET, PATCH, DELETE | `/api/environments/{id}` |
| GET | `/api/environments/{id}/delete-blast-radius` |
| GET | `/api/environments/{id}/leases` |
| POST | `/api/environments/{id}/probe` |
| GET | `/api/environments/{id}/secret-refs` |

### Execution Workspaces (`server/src/routes/execution-workspaces.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/execution-workspaces` |
| GET | `/api/companies/{companyId}/workspace-overview` |
| GET, PATCH | `/api/execution-workspaces/{id}` |
| GET | `/api/execution-workspaces/{id}/close-readiness` |
| POST | `/api/execution-workspaces/{id}/login-handoff` |
| POST | `/api/execution-workspaces/{id}/reconcile-branch` |
| POST | `/api/execution-workspaces/{id}/runtime-commands/{action}` |
| POST | `/api/execution-workspaces/{id}/runtime-services/{action}` |
| GET | `/api/execution-workspaces/{id}/workspace-operations` |

### Fast Responses (`server/src/routes/fast-responses.ts`)

| Method | Path |
| --- | --- |
| GET, PUT | `/api/companies/{companyId}/fast-response` |
| GET | `/api/companies/{companyId}/fast-response/availability` |
| GET | `/api/companies/{companyId}/fast-response/history` |
| GET | `/api/companies/{companyId}/fast-response/models` |
| POST | `/api/companies/{companyId}/fast-response/test` |

### File Resources (`server/src/routes/file-resources.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/issues/{issueId}/file-resources/availability` |
| GET | `/api/issues/{issueId}/file-resources/content` |
| GET | `/api/issues/{issueId}/file-resources/list` |
| GET | `/api/issues/{issueId}/file-resources/resolve` |

### Folders (`server/src/routes/folders.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/folders` |
| POST | `/api/companies/{companyId}/folders/ensure-my` |
| POST | `/api/companies/{companyId}/folders/items/move` |
| PATCH, DELETE | `/api/companies/{companyId}/folders/{folderId}` |
| POST | `/api/companies/{companyId}/folders/{folderId}/move` |

### Goals (`server/src/routes/goals.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/goals` |
| GET, PATCH, DELETE | `/api/goals/{id}` |

### Grok Bot (`server/src/routes/grok-bot.ts`)

| Method | Path |
| --- | --- |
| GET, POST, DELETE | `/api/companies/{companyId}/agents/{agentId}/grok-binding` |
| POST | `/api/companies/{companyId}/agents/{agentId}/grok-binding/recover` |
| POST | `/api/companies/{companyId}/agents/{agentId}/grok-binding/retry` |
| PUT | `/api/companies/{companyId}/agents/{agentId}/grok-binding/routine` |
| POST | `/api/companies/{companyId}/agents/{agentId}/grok-binding/stop` |
| POST | `/api/companies/{companyId}/agents/{agentId}/grok-binding/verify` |
| GET, POST | `/api/companies/{companyId}/grok-invitations` |

### Headless Channels Schemas (`server/src/routes/headless-channels-schemas.ts`)

Some issue operations below are also registered by `issues.ts`. The headless router is mounted first in `app.ts`, so it gets the first chance to handle those overlapping requests; when its headless conditions do not apply, the request passes through to `issues.ts`. Both registrations are shown to make route ownership and ordering visible.

| Method | Path |
| --- | --- |
| GET, POST, PATCH | `/api/companies/{companyId}/channels` |
| GET, POST, DELETE | `/api/companies/{companyId}/channels/members` |
| POST | `/api/companies/{companyId}/channels/posts` |
| GET | `/api/companies/{companyId}/channels/threads` |
| GET | `/api/companies/{companyId}/issues` |
| POST | `/api/companies/{companyId}/issues/batch` |
| GET, POST | `/api/companies/{companyId}/schemas` |
| GET | `/api/companies/{companyId}/schemas/{ref}` |
| GET, PATCH | `/api/issues/{id}` |
| POST | `/api/issues/{id}/comments` |
| PATCH | `/api/issues/{id}/kv-labels` |

### Headless Identity (`server/src/routes/headless-identity.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/resolve-default` |
| PATCH | `/api/companies/{companyId}/agent-identity-policy` |
| POST | `/api/companies/{companyId}/agents/connect` |
| GET | `/api/whoami` |

### Headless Queues Events (`server/src/routes/headless-queues-events.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/events/stream` |
| GET | `/api/companies/{companyId}/events/wait` |
| GET, POST | `/api/companies/{companyId}/schedules` |
| DELETE | `/api/companies/{companyId}/schedules/{id}` |
| POST | `/api/companies/{companyId}/tasks/claim` |
| POST | `/api/issues/{id}/approve` |
| POST | `/api/issues/{id}/ask` |
| POST | `/api/issues/{id}/assign` |
| POST | `/api/issues/{id}/cancel` |
| POST | `/api/issues/{id}/claim/complete` |
| POST | `/api/issues/{id}/claim/fail` |
| POST | `/api/issues/{id}/claim/release` |
| POST | `/api/issues/{id}/claim/renew` |
| POST | `/api/issues/{id}/confirm` |
| GET, POST | `/api/issues/{id}/dependencies` |
| POST | `/api/issues/{id}/handoff` |
| POST | `/api/issues/{id}/reject` |
| POST | `/api/issues/{id}/reopen` |

### Health (`server/src/routes/health.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/health` |
| POST | `/api/health/dev-server/restart` |

### Inbox Agent Policy (`server/src/routes/inbox-agent-policy.ts`)

| Method | Path |
| --- | --- |
| GET, PUT | `/api/companies/{companyId}/users/me/inbox-agent-policy` |
| GET, PUT | `/api/companies/{companyId}/users/{userId}/inbox-agent-policy` |

### Inbox Dismissals (`server/src/routes/inbox-dismissals.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/inbox-dismissals` |
| DELETE | `/api/companies/{companyId}/inbox-dismissals/{itemKey}` |

### Instance Database Backups (`server/src/routes/instance-database-backups.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/instance/database-backups` |

### Instance Server Metrics (`server/src/routes/instance-server-metrics.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/instance/server-metrics` |

### Instance Settings (`server/src/routes/instance-settings.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/instance/lifecycle` |
| POST | `/api/instance/lifecycle/unarchive-primary` |
| GET, PATCH | `/api/instance/settings` |
| GET, PATCH | `/api/instance/settings/experimental` |
| GET, PATCH | `/api/instance/settings/general` |
| GET, POST, DELETE | `/api/instance/task-drain` |
| POST | `/api/instance/task-drain/status` |

### Issue Document Batch (`server/src/routes/issue-document-batch.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/issue-documents` |

### Issue Tree Control (`server/src/routes/issue-tree-control.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/issues/{id}/tree-control/preview` |
| GET | `/api/issues/{id}/tree-control/state` |
| GET, POST | `/api/issues/{id}/tree-holds` |
| GET | `/api/issues/{id}/tree-holds/{holdId}` |
| POST | `/api/issues/{id}/tree-holds/{holdId}/release` |

### Issues (`server/src/routes/issues.ts`)

| Method | Path |
| --- | --- |
| DELETE | `/api/attachments/{attachmentId}` |
| GET | `/api/attachments/{attachmentId}/content` |
| GET | `/api/companies/{companyId}/chats` |
| GET | `/api/companies/{companyId}/inbox/mine` |
| GET, POST | `/api/companies/{companyId}/issues` |
| GET | `/api/companies/{companyId}/issues/chat-bootstrap` |
| GET | `/api/companies/{companyId}/issues/count` |
| POST | `/api/companies/{companyId}/issues/external-object-summaries` |
| GET | `/api/companies/{companyId}/issues/summaries` |
| POST | `/api/companies/{companyId}/issues/{issueId}/attachments` |
| GET, POST | `/api/companies/{companyId}/labels` |
| GET | `/api/companies/{companyId}/search` |
| GET | `/api/companies/{companyId}/search/extract` |
| GET | `/api/feedback-traces/{traceId}` |
| GET | `/api/feedback-traces/{traceId}/bundle` |
| GET | `/api/issues` |
| GET, PATCH, DELETE | `/api/issues/{id}` |
| GET, POST | `/api/issues/{id}/accepted-plan-decompositions` |
| GET, POST | `/api/issues/{id}/access-grants` |
| POST | `/api/issues/{id}/access-grants/{grantId}/revoke` |
| POST | `/api/issues/{id}/admin/force-release` |
| GET, POST | `/api/issues/{id}/approvals` |
| DELETE | `/api/issues/{id}/approvals/{approvalId}` |
| GET | `/api/issues/{id}/attachments` |
| GET | `/api/issues/{id}/chat-handoffs` |
| POST | `/api/issues/{id}/checkout` |
| POST | `/api/issues/{id}/children` |
| GET, POST | `/api/issues/{id}/comments` |
| GET, DELETE | `/api/issues/{id}/comments/{commentId}` |
| POST | `/api/issues/{id}/context/compact` |
| GET | `/api/issues/{id}/decision-receipts` |
| GET | `/api/issues/{id}/diagnostics/blockers` |
| GET | `/api/issues/{id}/diagnostics/subtree` |
| GET | `/api/issues/{id}/diagnostics/wakes` |
| GET | `/api/issues/{id}/documents` |
| GET, PUT, DELETE | `/api/issues/{id}/documents/{key}` |
| GET, POST | `/api/issues/{id}/documents/{key}/annotations` |
| GET, PATCH | `/api/issues/{id}/documents/{key}/annotations/{threadId}` |
| POST | `/api/issues/{id}/documents/{key}/annotations/{threadId}/comments` |
| PUT, DELETE | `/api/issues/{id}/documents/{key}/annotations/{threadId}/comments/{commentId}/reactions/{reaction}` |
| POST | `/api/issues/{id}/documents/{key}/lock` |
| GET | `/api/issues/{id}/documents/{key}/revisions` |
| GET | `/api/issues/{id}/documents/{key}/revisions/{revisionId}` |
| POST | `/api/issues/{id}/documents/{key}/revisions/{revisionId}/restore` |
| POST | `/api/issues/{id}/documents/{key}/unlock` |
| GET | `/api/issues/{id}/external-object-summary` |
| GET | `/api/issues/{id}/external-objects` |
| POST | `/api/issues/{id}/external-objects/refresh` |
| GET | `/api/issues/{id}/feedback-traces` |
| GET, POST | `/api/issues/{id}/feedback-votes` |
| GET | `/api/issues/{id}/heartbeat-context` |
| POST, DELETE | `/api/issues/{id}/inbox-archive` |
| GET, POST | `/api/issues/{id}/interactions` |
| POST | `/api/issues/{id}/interactions/{interactionId}/accept` |
| POST | `/api/issues/{id}/interactions/{interactionId}/cancel` |
| POST | `/api/issues/{id}/interactions/{interactionId}/dismiss` |
| POST | `/api/issues/{id}/interactions/{interactionId}/reject` |
| POST | `/api/issues/{id}/interactions/{interactionId}/resolve-from-comment` |
| POST | `/api/issues/{id}/interactions/{interactionId}/respond` |
| POST | `/api/issues/{id}/interactions/{interactionId}/skip` |
| POST | `/api/issues/{id}/interactions/{interactionId}/verdicts` |
| POST | `/api/issues/{id}/interactions/{interactionId}/withdraw` |
| POST | `/api/issues/{id}/low-trust/promotions` |
| POST | `/api/issues/{id}/monitor/check-now` |
| GET | `/api/issues/{id}/pending-questions` |
| GET | `/api/issues/{id}/privacy-constraints` |
| GET | `/api/issues/{id}/queued-comments` |
| POST | `/api/issues/{id}/queued-comments/interrupt` |
| PUT | `/api/issues/{id}/queued-comments/order` |
| PATCH, DELETE | `/api/issues/{id}/queued-comments/{commentId}` |
| POST | `/api/issues/{id}/queued-comments/{commentId}/steer` |
| POST, DELETE | `/api/issues/{id}/read` |
| GET | `/api/issues/{id}/recent-comments` |
| GET | `/api/issues/{id}/recovery-actions` |
| POST | `/api/issues/{id}/recovery-actions/confirm-controller-stopped` |
| POST | `/api/issues/{id}/recovery-actions/confirm-owner-gone` |
| POST | `/api/issues/{id}/recovery-actions/confirm-run-stopped` |
| POST | `/api/issues/{id}/recovery-actions/reconstruct-workspace` |
| POST | `/api/issues/{id}/recovery-actions/recover-workspace` |
| POST | `/api/issues/{id}/recovery-actions/resolve` |
| POST | `/api/issues/{id}/recovery-actions/resume-workspace-finalization` |
| POST | `/api/issues/{id}/recovery-actions/retry-workspace-export` |
| POST | `/api/issues/{id}/release` |
| POST | `/api/issues/{id}/retry` |
| GET | `/api/issues/{id}/runner-goal` |
| POST | `/api/issues/{id}/runner-goal/actions` |
| POST | `/api/issues/{id}/scheduled-retry/retry-now` |
| POST | `/api/issues/{id}/stalled-review-decision` |
| PUT | `/api/issues/{id}/title` |
| GET, PUT, DELETE | `/api/issues/{id}/watchdog` |
| GET, POST | `/api/issues/{id}/work-products` |
| POST | `/api/issues/{id}/work-products/{workProductId}/review-document` |
| GET | `/api/issues/{ref}/chat-bootstrap` |
| DELETE | `/api/labels/{labelId}` |
| PATCH, DELETE | `/api/work-products/{id}` |

### Link Previews (`server/src/routes/link-previews.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/link-preview` |
| GET | `/api/companies/{companyId}/link-previews/cached` |

### Liveness (`server/src/routes/liveness.ts`)

| Method | Path |
| --- | --- |
| GET, HEAD | `/api/liveness` |

### Llms (`server/src/routes/llms.ts`)

This router is mounted both at `/api` and at the server root. The root-mounted URLs are listed in the app-level ingress section below.

| Method | Path |
| --- | --- |
| GET | `/api/llms/agent-configuration.txt` |
| GET | `/api/llms/agent-configuration/{adapterType}.txt` |
| GET | `/api/llms/agent-icons.txt` |

### Managed Agent Profiles (`server/src/routes/managed-agent-profiles.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/managed-agent-profiles` |

### Mcp Apps (`server/src/routes/mcp-apps.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/issues/{issueId}/mcp-app-views` |
| GET | `/api/issues/{issueId}/mcp-app-views/{viewId}` |
| POST | `/api/issues/{issueId}/mcp-app-views/{viewId}/messages` |
| PUT | `/api/issues/{issueId}/mcp-app-views/{viewId}/model-context` |
| GET | `/api/issues/{issueId}/tool-call-progress` |

### Mcp Skills (`server/src/routes/mcp-skills.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/agents/me/mcp-skills/{skillId}/files` |
| GET | `/api/companies/{companyId}/mcp-skills` |
| POST | `/api/companies/{companyId}/mcp-skills/{skillId}/approve` |
| GET | `/api/companies/{companyId}/mcp-skills/{skillId}/content` |
| POST | `/api/companies/{companyId}/mcp-skills/{skillId}/decline` |

### Muse (`server/src/routes/muse.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/agents/{agentId}/muse-binding` |
| POST | `/api/companies/{companyId}/agents/{agentId}/muse-binding/attest-detector-cleanup` |
| POST | `/api/companies/{companyId}/agents/{agentId}/muse-binding/attest-stop` |
| POST | `/api/companies/{companyId}/agents/{agentId}/muse-binding/revoke` |
| POST | `/api/companies/{companyId}/agents/{agentId}/muse-binding/verify` |
| GET, POST | `/api/companies/{companyId}/muse-invitations` |

### Muse Qualification (`server/src/routes/muse-qualification.ts`)

| Method | Path |
| --- | --- |
| GET, POST, DELETE | `/api/companies/{companyId}/agents/{agentId}/muse-binding/qualification` |

### Onboarding Chat (`server/src/routes/onboarding-chat.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/companies/{companyId}/chats/{agentRef}/onboarding` |
| POST | `/api/companies/{companyId}/chats/{agentRef}/onboarding/greeting` |

### Onboarding Seed (`server/src/routes/onboarding-seed.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/companies/{companyId}/onboarding-seed` |

### Onboarding Telemetry (`server/src/routes/onboarding-telemetry.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/onboarding/telemetry` |

### Openapi (`server/src/routes/openapi.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/openapi.json` |

### Plugins (`server/src/routes/plugins.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/plugins` |
| GET | `/api/plugins/examples` |
| POST | `/api/plugins/install` |
| GET | `/api/plugins/tools` |
| POST | `/api/plugins/tools/execute` |
| GET | `/api/plugins/ui-contributions` |
| GET, DELETE | `/api/plugins/{pluginId}` |
| POST | `/api/plugins/{pluginId}/actions/{key}` |
| POST | `/api/plugins/{pluginId}/bridge/action` |
| POST | `/api/plugins/{pluginId}/bridge/data` |
| GET | `/api/plugins/{pluginId}/bridge/stream/{channel}` |
| GET | `/api/plugins/{pluginId}/companies/{companyId}/local-folders` |
| PUT | `/api/plugins/{pluginId}/companies/{companyId}/local-folders/{folderKey}` |
| GET | `/api/plugins/{pluginId}/companies/{companyId}/local-folders/{folderKey}/status` |
| POST | `/api/plugins/{pluginId}/companies/{companyId}/local-folders/{folderKey}/validate` |
| GET, POST | `/api/plugins/{pluginId}/config` |
| POST | `/api/plugins/{pluginId}/config/test` |
| GET | `/api/plugins/{pluginId}/dashboard` |
| POST | `/api/plugins/{pluginId}/data/{key}` |
| POST | `/api/plugins/{pluginId}/disable` |
| POST | `/api/plugins/{pluginId}/enable` |
| GET | `/api/plugins/{pluginId}/health` |
| GET | `/api/plugins/{pluginId}/jobs` |
| GET | `/api/plugins/{pluginId}/jobs/{jobId}/runs` |
| POST | `/api/plugins/{pluginId}/jobs/{jobId}/trigger` |
| GET | `/api/plugins/{pluginId}/logs` |
| POST | `/api/plugins/{pluginId}/upgrade` |
| POST | `/api/plugins/{pluginId}/webhooks/{endpointKey}` |

### Primary Agent (`server/src/routes/primary-agent.ts`)

| Method | Path |
| --- | --- |
| GET, PUT | `/api/companies/{companyId}/primary-agent/me` |

### Project Tools (`server/src/routes/project-tools.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/mcp/project-tools` |

### Projects (`server/src/routes/projects.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/project-environments` |
| GET | `/api/companies/{companyId}/project-repositories` |
| GET, POST | `/api/companies/{companyId}/projects` |
| GET, PATCH, DELETE | `/api/projects/{id}` |
| GET, POST | `/api/projects/{id}/access-members` |
| DELETE | `/api/projects/{id}/access-members/{memberId}` |
| GET | `/api/projects/{id}/external-object-summary` |
| GET, PUT | `/api/projects/{id}/git-authorization` |
| PUT | `/api/projects/{id}/repositories` |
| GET, POST | `/api/projects/{id}/workspaces` |
| PATCH, DELETE | `/api/projects/{id}/workspaces/{workspaceId}` |
| POST | `/api/projects/{id}/workspaces/{workspaceId}/runtime-commands/{action}` |
| POST | `/api/projects/{id}/workspaces/{workspaceId}/runtime-services/{action}` |

### Prompt Injection Prevention (`server/src/routes/prompt-injection-prevention.ts`)

| Method | Path |
| --- | --- |
| GET, PUT | `/api/companies/{companyId}/prompt-injection-prevention` |
| GET | `/api/companies/{companyId}/prompt-injection-prevention/models` |
| POST | `/api/companies/{companyId}/prompt-injection-prevention/test` |

### Public Mcp (`server/src/routes/public-mcp.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/dot-mcp/requests/{id}` |
| POST | `/api/dot-mcp/requests/{id}/dot-pairing` |
| POST | `/api/dot-mcp/requests/{id}/dot-pairing/preview` |
| GET | `/api/mcp/connections` |
| DELETE | `/api/mcp/connections/{id}` |
| GET | `/api/mcp/device` |
| POST | `/api/mcp/device/consent` |
| GET | `/api/mcp/requests/{id}` |
| POST | `/api/mcp/requests/{id}/consent` |
| POST | `/api/mcp/requests/{id}/dot-pairing` |
| POST | `/api/mcp/requests/{id}/dot-pairing/preview` |
| GET | `/api/mcp/setup` |

### Ready (`server/src/routes/ready.ts`)

| Method | Path |
| --- | --- |
| GET, HEAD | `/api/ready` |

### Recent Tasks (`server/src/routes/recent-tasks.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/recent-tasks/me` |
| POST | `/api/companies/{companyId}/recent-tasks/me/import` |
| DELETE | `/api/companies/{companyId}/recent-tasks/me/{issueId}` |

### Remote Agent Profiles (`server/src/routes/remote-agent-profiles.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/remote-agent-profiles` |

### Resource Memberships (`server/src/routes/resource-memberships.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/resource-memberships/me` |
| PUT | `/api/companies/{companyId}/resource-memberships/me/agents/{agentId}` |
| PUT | `/api/companies/{companyId}/resource-memberships/me/documents/{documentId}` |
| PUT | `/api/companies/{companyId}/resource-memberships/me/projects/{projectId}` |

### Responsibilities (`server/src/routes/responsibilities.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/responsibilities` |
| GET | `/api/companies/{companyId}/responsibility-links/lookup` |
| GET, PATCH, DELETE | `/api/responsibilities/{id}` |
| POST | `/api/responsibilities/{id}/delegate` |
| POST | `/api/responsibilities/{id}/file` |
| POST | `/api/responsibilities/{id}/links` |
| DELETE | `/api/responsibilities/{id}/links/{linkId}` |
| POST | `/api/responsibilities/{id}/unfile` |

### Responsibility Areas (`server/src/routes/responsibility-areas.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/responsibility-areas` |
| PATCH, DELETE | `/api/responsibility-areas/{id}` |

### Responsibility Automation (`server/src/routes/responsibility-automation.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/responsibilities/automation` |
| GET, POST | `/api/issues/{id}/automation-conversation` |
| POST | `/api/issues/{id}/automation-proposals` |
| POST | `/api/issues/{id}/automation-proposals/{interactionId}/accept` |
| POST | `/api/issues/{id}/automation-proposals/{interactionId}/decline` |
| POST | `/api/routines/{id}/standing-check-results` |

### Responsibility Bars (`server/src/routes/responsibility-bars.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/issues/{id}/bar-proposals` |
| POST | `/api/issues/{id}/bar-proposals/{interactionId}/accept` |
| POST | `/api/issues/{id}/bar-proposals/{interactionId}/decline` |
| GET, POST | `/api/responsibilities/{id}/bar-conversation` |

### Responsibility Dashboard (`server/src/routes/responsibility-dashboard.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/responsibility-dashboard` |
| POST | `/api/companies/{companyId}/responsibility-dashboard/conversation` |
| GET | `/api/companies/{companyId}/responsibility-dashboard/versions` |
| POST | `/api/issues/{id}/dashboard-changes` |
| POST | `/api/issues/{id}/dashboard-changes/{interactionId}/accept` |
| POST | `/api/issues/{id}/dashboard-changes/{interactionId}/decline` |
| POST | `/api/responsibility-dashboard-versions/{id}/restore` |

### Responsibility Metrics (`server/src/routes/responsibility-metrics.ts`)

| Method | Path |
| --- | --- |
| GET, PUT | `/api/responsibilities/{id}/metrics` |
| PATCH, DELETE | `/api/responsibilities/{id}/metrics/{metricId}` |
| POST | `/api/responsibilities/{id}/metrics/{metricId}/readings` |

### Responsibility Runs (`server/src/routes/responsibility-runs.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/responsibilities/{id}/runs` |

### Responsibility Status Reports (`server/src/routes/responsibility-status-reports.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/responsibilities/status-reports` |
| GET, POST | `/api/responsibilities/{id}/status-report` |
| POST | `/api/responsibilities/{id}/status-report/request` |

### Responsibility Summaries (`server/src/routes/responsibility-summaries.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/responsibilities/summary` |
| GET | `/api/responsibilities/{id}/summary` |

### Routine Suggestions (`server/src/routes/routine-suggestions.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/issues/{id}/repeat-as-routine` |
| POST | `/api/issues/{id}/routine-suggestions` |
| POST | `/api/issues/{id}/routine-suggestions/{interactionId}/accept` |
| POST | `/api/issues/{id}/routine-suggestions/{interactionId}/decline` |

### Routines (`server/src/routes/routines.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/routines` |
| POST | `/api/routine-triggers/public/{publicId}/fire` |
| PATCH, DELETE | `/api/routine-triggers/{id}` |
| POST | `/api/routine-triggers/{id}/rotate-secret` |
| GET, PATCH | `/api/routines/{id}` |
| GET, POST | `/api/routines/{id}/description/annotations` |
| GET, PATCH | `/api/routines/{id}/description/annotations/{threadId}` |
| POST | `/api/routines/{id}/description/annotations/{threadId}/comments` |
| PUT, DELETE | `/api/routines/{id}/description/annotations/{threadId}/comments/{commentId}/reactions/{reaction}` |
| GET | `/api/routines/{id}/revisions` |
| POST | `/api/routines/{id}/revisions/{revisionId}/restore` |
| POST | `/api/routines/{id}/run` |
| GET | `/api/routines/{id}/runs` |
| POST | `/api/routines/{id}/triggers` |

### Secrets (`server/src/routes/secrets.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/agents/me/secret-proposals` |
| DELETE | `/api/agents/me/secret-proposals/{id}` |
| GET | `/api/agents/me/secrets` |
| POST | `/api/agents/me/secrets/{key}/value` |
| GET, POST | `/api/companies/{companyId}/me/user-secrets` |
| PATCH, DELETE | `/api/companies/{companyId}/me/user-secrets/{secretId}` |
| POST | `/api/companies/{companyId}/me/user-secrets/{secretId}/rotate` |
| GET | `/api/companies/{companyId}/secret-proposals` |
| POST | `/api/companies/{companyId}/secret-proposals/{id}/approve` |
| POST | `/api/companies/{companyId}/secret-proposals/{id}/reject` |
| GET, POST | `/api/companies/{companyId}/secret-provider-configs` |
| POST | `/api/companies/{companyId}/secret-provider-configs/discovery/preview` |
| GET | `/api/companies/{companyId}/secret-providers` |
| GET | `/api/companies/{companyId}/secret-providers/health` |
| GET, POST | `/api/companies/{companyId}/secrets` |
| GET | `/api/companies/{companyId}/secrets/catalog` |
| POST | `/api/companies/{companyId}/secrets/remote-import` |
| POST | `/api/companies/{companyId}/secrets/remote-import/preview` |
| GET, POST | `/api/companies/{companyId}/user-secret-definitions` |
| PATCH, DELETE | `/api/companies/{companyId}/user-secret-definitions/{definitionId}` |
| GET | `/api/companies/{companyId}/user-secret-definitions/{definitionId}/coverage` |
| GET, PATCH, DELETE | `/api/secret-provider-configs/{id}` |
| POST | `/api/secret-provider-configs/{id}/default` |
| POST | `/api/secret-provider-configs/{id}/health` |
| PATCH, DELETE | `/api/secrets/{id}` |
| GET | `/api/secrets/{id}/access-events` |
| POST | `/api/secrets/{id}/rotate` |
| GET | `/api/secrets/{id}/usage` |

### Sidebar Badges (`server/src/routes/sidebar-badges.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/sidebar-badges` |

### Sidebar Preferences (`server/src/routes/sidebar-preferences.ts`)

| Method | Path |
| --- | --- |
| GET, PUT | `/api/companies/{companyId}/sidebar-preferences/me` |
| GET, PUT | `/api/sidebar-preferences/me` |

### Slack Tools (`server/src/routes/slack-tools.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/slack/endpoints/{endpointId}/capabilities` |
| GET, PUT, DELETE | `/api/companies/{companyId}/slack/endpoints/{endpointId}/search` |
| POST | `/api/companies/{companyId}/slack/endpoints/{endpointId}/search/connect` |
| POST | `/api/companies/{companyId}/slack/tasks/{issueId}/tools` |
| GET | `/api/slack/search/callback` |

### Smoke Lab (`server/src/routes/smoke-lab.ts`)

| Method | Path |
| --- | --- |
| POST | `/api/companies/{companyId}/smoke-lab/install-fixtures` |
| GET, POST | `/api/companies/{companyId}/smoke-lab/oauth/authorize` |
| POST | `/api/companies/{companyId}/smoke-lab/oauth/revoke` |
| POST | `/api/companies/{companyId}/smoke-lab/oauth/token` |
| GET | `/api/companies/{companyId}/smoke-lab/oauth/userinfo` |
| POST | `/api/companies/{companyId}/smoke-lab/reset` |
| GET, POST | `/api/companies/{companyId}/smoke-lab/runs` |
| GET, PATCH | `/api/companies/{companyId}/smoke-lab/runs/{runId}` |
| POST | `/api/companies/{companyId}/smoke-lab/runs/{runId}/steps` |
| GET | `/api/companies/{companyId}/smoke-lab/services` |
| POST | `/api/companies/{companyId}/smoke-lab/services/start` |
| POST | `/api/companies/{companyId}/smoke-lab/services/stop` |

### Status Cards (`server/src/routes/status-cards.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/status-cards` |
| GET, PATCH, DELETE | `/api/status-cards/{id}` |
| GET | `/api/status-cards/{id}/dry-run` |
| PUT | `/api/status-cards/{id}/query` |
| POST | `/api/status-cards/{id}/recompile` |
| POST | `/api/status-cards/{id}/refresh` |
| PUT | `/api/status-cards/{id}/summary` |
| GET | `/api/status-cards/{id}/summary-revisions` |
| GET | `/api/status-cards/{id}/updates` |

### Summary Slots (`server/src/routes/summary-slots.ts`)

| Method | Path |
| --- | --- |
| GET, PUT | `/api/companies/{companyId}/summary-slots/{scopeKind}/{slotKey}` |
| POST | `/api/companies/{companyId}/summary-slots/{scopeKind}/{slotKey}/generate` |
| GET | `/api/companies/{companyId}/summary-slots/{scopeKind}/{slotKey}/revisions` |

### Tailscale Connections (`server/src/routes/tailscale-connections.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/tailscale-connections` |
| DELETE | `/api/companies/{companyId}/tailscale-connections/{connectionId}` |
| POST | `/api/companies/{companyId}/tailscale-connections/{connectionId}/device-login` |
| GET | `/api/companies/{companyId}/tailscale-connections/{connectionId}/devices` |
| POST | `/api/companies/{companyId}/tailscale-connections/{connectionId}/pairing` |
| GET | `/api/tools/oauth/tailscale/callback` |

### Task Workspaces (`server/src/routes/task-workspaces.ts`)

| Method | Path |
| --- | --- |
| GET, PUT | `/api/issues/{id}/workspace` |
| POST | `/api/issues/{id}/workspace/repositories` |

### Teams Catalog (`server/src/routes/teams-catalog.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/teams/catalog/installed` |
| POST | `/api/companies/{companyId}/teams/catalog/{catalogId}/install` |
| POST | `/api/companies/{companyId}/teams/catalog/{catalogId}/preview` |
| GET | `/api/teams/catalog` |
| GET | `/api/teams/catalog/{catalogId}` |
| GET | `/api/teams/catalog/{catalogId}/files` |

### Tool Access (`server/src/routes/tool-access.ts`)

`GET /api/tools/oauth/client-metadata` is publicly readable so external authorization servers can fetch the OAuth Client ID Metadata Document; it contains deployment callback and OAuth capability metadata, not connection secrets.

| Method | Path |
| --- | --- |
| POST | `/api/agents/me/connections/{connectionId}/start-authorization` |
| POST | `/api/agents/me/connections/{connectionId}/token` |
| GET | `/api/companies/{companyId}/tool-icons` |
| GET | `/api/companies/{companyId}/tools/action-requests` |
| POST | `/api/companies/{companyId}/tools/action-requests/{actionRequestId}/trust-rule` |
| GET, POST | `/api/companies/{companyId}/tools/applications` |
| GET | `/api/companies/{companyId}/tools/apps/attention` |
| POST | `/api/companies/{companyId}/tools/apps/connect` |
| POST | `/api/companies/{companyId}/tools/apps/probe-mcp` |
| POST | `/api/companies/{companyId}/tools/apps/{connectionId}/finalize-oauth-access` |
| POST | `/api/companies/{companyId}/tools/apps/{connectionId}/finish` |
| GET | `/api/companies/{companyId}/tools/apps/{galleryKey}/preflight` |
| GET, POST | `/api/companies/{companyId}/tools/connections` |
| POST | `/api/companies/{companyId}/tools/connections/{connectionId}/start-authorization` |
| GET | `/api/companies/{companyId}/tools/examples` |
| POST | `/api/companies/{companyId}/tools/examples/{id}/install` |
| POST | `/api/companies/{companyId}/tools/examples/{id}/smoke` |
| GET | `/api/companies/{companyId}/tools/gallery` |
| POST | `/api/companies/{companyId}/tools/machine-sign-in` |
| POST | `/api/companies/{companyId}/tools/mcp/import-json` |
| GET, POST | `/api/companies/{companyId}/tools/policies` |
| POST | `/api/companies/{companyId}/tools/policies/reorder` |
| PATCH, DELETE | `/api/companies/{companyId}/tools/policies/{policyId}` |
| POST | `/api/companies/{companyId}/tools/policies/{policyId}/duplicate` |
| POST | `/api/companies/{companyId}/tools/policy/test` |
| GET, POST | `/api/companies/{companyId}/tools/profiles` |
| GET | `/api/companies/{companyId}/tools/profiles/effective/agents/{agentId}` |
| GET | `/api/companies/{companyId}/tools/profiles/summary` |
| POST | `/api/companies/{companyId}/tools/profiles/{profileId}/bind` |
| POST | `/api/companies/{companyId}/tools/profiles/{profileId}/unbind` |
| GET | `/api/companies/{companyId}/tools/runs/{runId}/decisions` |
| GET | `/api/companies/{companyId}/tools/runtime-health` |
| GET | `/api/companies/{companyId}/tools/runtime-slots` |
| POST | `/api/companies/{companyId}/tools/runtime-slots/{id}/restart` |
| POST | `/api/companies/{companyId}/tools/runtime-slots/{id}/stop` |
| GET, POST | `/api/companies/{companyId}/tools/stdio-templates` |
| POST | `/api/companies/{companyId}/tools/stdio-templates/{templateId}/disable` |
| GET | `/api/companies/{companyId}/tools/trust-rules` |
| POST | `/api/companies/{companyId}/tools/trust-rules/{policyId}/revoke` |
| POST | `/api/issues/{issueId}/mcp-app-views/{viewId}/tool-calls` |
| PATCH, DELETE | `/api/tool-applications/{applicationId}` |
| GET, PATCH, DELETE | `/api/tool-connections/{connectionId}` |
| GET | `/api/tool-connections/{connectionId}/activity` |
| GET | `/api/tool-connections/{connectionId}/aggregator/apps` |
| POST | `/api/tool-connections/{connectionId}/aggregator/apps/refresh` |
| POST | `/api/tool-connections/{connectionId}/aggregator/apps/sync` |
| PUT | `/api/tool-connections/{connectionId}/aggregator/discovery` |
| GET | `/api/tool-connections/{connectionId}/aws-setup` |
| GET | `/api/tool-connections/{connectionId}/catalog` |
| POST | `/api/tool-connections/{connectionId}/catalog/refresh` |
| GET | `/api/tool-connections/{connectionId}/composio/apps` |
| POST | `/api/tool-connections/{connectionId}/composio/apps/refresh` |
| POST | `/api/tool-connections/{connectionId}/composio/apps/sync` |
| POST | `/api/tool-connections/{connectionId}/composio/apps/{toolkit}/accounts` |
| POST | `/api/tool-connections/{connectionId}/composio/apps/{toolkit}/setup` |
| GET | `/api/tool-connections/{connectionId}/grants` |
| POST | `/api/tool-connections/{connectionId}/grants/installations` |
| DELETE | `/api/tool-connections/{connectionId}/grants/{grantId}` |
| POST | `/api/tool-connections/{connectionId}/grants/{grantId}/delegations` |
| DELETE | `/api/tool-connections/{connectionId}/grants/{grantId}/delegations/{delegationId}` |
| PUT | `/api/tool-connections/{connectionId}/grants/{grantId}/members` |
| PUT | `/api/tool-connections/{connectionId}/grants/{grantId}/shared-agents` |
| POST | `/api/tool-connections/{connectionId}/health-check` |
| GET, PUT | `/api/tool-connections/{connectionId}/installs` |
| GET | `/api/tool-connections/{connectionId}/machine-sign-in` |
| POST | `/api/tool-connections/{connectionId}/machine-sign-in/rotate` |
| POST | `/api/tool-connections/{connectionId}/machine-sign-in/rotate/complete` |
| POST | `/api/tool-connections/{connectionId}/machine-sign-in/test` |
| GET | `/api/tool-connections/{connectionId}/profile-configuration` |
| POST | `/api/tool-connections/{connectionId}/railway/ssh` |
| POST | `/api/tool-connections/{connectionId}/reconnect` |
| GET | `/api/tool-connections/{connectionId}/review-counts` |
| POST | `/api/tool-connections/{connectionId}/sign-in/cancel` |
| GET | `/api/tool-connections/{connectionId}/stored-content` |
| GET, POST | `/api/tool-connections/{connectionId}/stored-content/deletion` |
| GET | `/api/tool-connections/{connectionId}/test-agents` |
| GET | `/api/tool-connections/{connectionId}/test-agents/{agentId}/access` |
| POST | `/api/tool-connections/{connectionId}/test-calls` |
| GET | `/api/tool-connections/{connectionId}/test-calls/{actionRequestId}` |
| GET | `/api/tool-connections/{connectionId}/usage` |
| PATCH, DELETE | `/api/tool-profile-entries/{entryId}` |
| PATCH, DELETE | `/api/tool-profiles/{profileId}` |
| POST | `/api/tool-profiles/{profileId}/duplicate` |
| POST | `/api/tool-profiles/{profileId}/entries` |
| GET | `/api/tool-profiles/{profileId}/new-tools` |
| POST | `/api/tool-profiles/{profileId}/new-tools/review` |
| GET | `/api/tools/oauth/callback` |
| GET | `/api/tools/oauth/cloud-connector/callback` |
| GET, POST | `/api/tools/oauth/cloud-connector/enrollment` |
| GET | `/api/tools/oauth/cloud-connector/enrollment-callback` |
| GET | `/api/tools/oauth/paperclip-id/callback` |
| GET | `/api/tools/oauth/client-metadata` |
| POST | `/api/tools/oauth/{connectionId}/start` |
| GET | `/api/tools/vercel-connect/callback` |

### Tool Gateway (`server/src/routes/tool-gateway.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/tools/gateways` |
| POST | `/api/tool-gateway/action-requests/{id}/approve` |
| POST | `/api/tool-gateway/action-requests/{id}/decline` |
| GET | `/api/tool-gateway/audit` |
| POST | `/api/tool-gateway/gateway-tokens/{tokenId}/reveal` |
| POST | `/api/tool-gateway/gateway-tokens/{tokenId}/revoke` |
| PATCH | `/api/tool-gateway/gateways/{gatewayId}` |
| GET, POST | `/api/tool-gateway/gateways/{gatewayId}/mcp` |
| POST | `/api/tool-gateway/gateways/{gatewayId}/tokens` |
| GET | `/api/tool-gateway/runtime-slots` |
| POST | `/api/tool-gateway/runtime-slots/{slotId}/restart` |
| POST | `/api/tool-gateway/runtime-slots/{slotId}/stop` |
| POST | `/api/tool-gateway/sessions` |
| POST | `/api/tool-gateway/sessions/{sessionId}/revoke` |
| GET | `/api/tool-gateway/tools` |
| POST | `/api/tool-gateway/tools/call` |

### User Profiles (`server/src/routes/user-profiles.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/users/{userSlug}/profile` |

### Voice Sessions (`server/src/routes/voice-sessions.ts`)

| Method | Path |
| --- | --- |
| GET, PUT | `/api/companies/{companyId}/voice-callbacks/{endpointId}` |
| GET | `/api/companies/{companyId}/voice-history/{endpointId}` |
| GET, PUT | `/api/companies/{companyId}/voice-phone/{endpointId}` |
| GET | `/api/companies/{companyId}/voice-phone/{endpointId}/history` |
| GET | `/api/companies/{companyId}/voice-phone/{endpointId}/incoming` |
| POST | `/api/companies/{companyId}/voice-phone/{endpointId}/incoming/{callId}` |
| POST | `/api/companies/{companyId}/voice-sessions` |
| GET | `/api/companies/{companyId}/voice-sessions/{sessionId}` |
| POST | `/api/companies/{companyId}/voice-sessions/{sessionId}/end` |
| GET | `/api/companies/{companyId}/voice-sessions/{sessionId}/notification` |
| GET | `/api/companies/{companyId}/voice-sessions/{sessionId}/report` |

### Workflows (`server/src/routes/workflows.ts`)

| Method | Path |
| --- | --- |
| GET, POST | `/api/companies/{companyId}/workflows` |
| GET, PATCH | `/api/workflows/{id}` |

### Workload Identity (`server/src/routes/workload-identity.ts`)

| Method | Path |
| --- | --- |
| GET | `/api/companies/{companyId}/workload-identity` |
| POST | `/api/companies/{companyId}/workload-identity/rotation` |

### Workspace Preferences (`server/src/routes/workspace-preferences.ts`)

| Method | Path |
| --- | --- |
| PUT | `/api/companies/{companyId}/workspace-preferences/me` |
| GET | `/api/workspace-preferences/me` |

## Dedicated maintenance process

Cloud can launch `server/src/maintenance/ephemeral-migration.ts` as a separate process after stopping the ordinary server and legacy workers. It requires `PAPERCLIP_EPHEMERAL_MIGRATION=true`, a database URL, a stamped image, and valid migration attempt credentials. It listens on `PORT` (default `3100`) and binds to `0.0.0.0` by default. These routes are on that listener's root and do not use the `/api` prefix.

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/health` | Unauthenticated maintenance health response. |
| GET | `/status` | Requires `Authorization: Bearer <ephemeral-migration-token>`; returns the migration receipt. |
| POST | `/export` | Requires the same bearer token; returns `409` until migration is ready, then exports the receipt and decision-signing secret. |

This listener uses Node's HTTP server and does not provide Express's implicit `HEAD` behavior. Unauthenticated requests outside `GET /health` return `401`; after bearer authentication, unsupported method/path combinations return `404`.

## Optional runner capability preview gateway

`packages/paperclip-runner/src/live/tailnet-gateway.ts` can be launched separately to expose the capability clean-room preview through a configured network bind while keeping its upstream server on loopback. It requires explicit gateway and upstream ports, a bind IP, and a public origin; it is not part of the ordinary Paperclip app listener.

| Method | Path | Notes |
| --- | --- | --- |
| Any method | `/__capability/health` | Unauthenticated health probe of the configured loopback upstream. The handler matches this path before the gateway's host and capability checks. |
| Any method | `/{*path}` | Proxies other paths and methods to the configured upstream. A successful `GET /` sets the HttpOnly capability cookie. Paths under `/api/capability/ui/` require that cookie; mutations there also require the configured Origin, JSON content type, and valid Fetch Metadata when supplied. `POST /api/capability/ui/message` receives streaming-specific proxy handling. |

The upstream capability UI server (`packages/paperclip-runner/scripts/capability-issue-thread-server.mjs`) handles these API paths. The methods below are the methods used by its clients; for the session-scoped action paths marked with `*`, the handler dispatches by path without checking the HTTP method, and parses a JSON body only for `POST` requests. Other methods can still reach these handlers without a parsed body, so body-independent operations may run on them.

| Client method | Path | Purpose |
| --- | --- | --- |
| GET, POST | `/api/capability/ui/session` | Open or reconnect to an issue scenario session; POST creates a new scenario session. |
| GET, POST | `/api/capability/ui/cleanroom/session` | Open or reconnect to a clean-room session; POST starts a new chat. |
| GET | `/api/capability/ui/devtools` | Read session devtools state. |
| POST | `/api/capability/ui/devtools/fork` | Fork a session from a retained state revision. |
| POST* | `/api/capability/ui/tool` | Invoke a session tool. |
| POST* | `/api/capability/ui/message` | Send a message and stream the turn response. |
| POST* | `/api/capability/ui/interrupt` | Interrupt the active turn. |
| POST* | `/api/capability/ui/managed-budget` | Increase a managed session's spend ceiling. |
| POST* | `/api/capability/ui/managed-session-delete` | Explicitly delete a managed remote session. |
| POST* | `/api/capability/ui/reconnect` | Reconnect a session. |
| POST* | `/api/capability/ui/reset` | Reset a session. |
| POST* | `/api/capability/ui/interaction` | Resolve a pending session interaction. |

Session-scoped operations require a valid session capability cookie at the upstream; the session bootstrap routes can mint a session and set that cookie. The gateway additionally applies its host, gateway-cookie, origin, content-type, and Fetch Metadata checks described above. `sessionId` is passed in the query string on GET requests and in the JSON body on POST requests.

## Optional runner Scenario Chat demo

`packages/paperclip-runner/scripts/run-scenario-chat-demo.sh` launches a separate deterministic demo service behind an HTTP proxy. The proxy binds to loopback by default; `SCENARIO_CHAT_PROXY_HOST` selects the bind IP. A non-loopback bind requires `SCENARIO_CHAT_PUBLIC_ORIGIN` to use HTTP and `SCENARIO_CHAT_ALLOW_INSECURE_HTTP=1`; `SCENARIO_CHAT_BASE_PATH` can prefix the paths below. The table shows the default empty base path.

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/api/capability/health` | Health probe through the trusted proxy; does not require a session capability. |
| POST | `/api/capability/sessions` | Create a mock scenario session and set its HttpOnly capability cookie. |
| POST | `/api/capability/sessions/{sessionId}/turn` | Run a turn in an owned session. |
| POST | `/api/capability/sessions/{sessionId}/replay` | Replay the session. |
| POST | `/api/capability/sessions/{sessionId}/reset` | Reset the session. |
| DELETE | `/api/capability/sessions/{sessionId}` | Close an owned session. |
| GET, HEAD | `/{*path}` | Serve the demo entry page and static files. |

The API mutations require the trusted proxy headers, exact configured Origin, and same-origin Fetch Metadata. Session operations also require the session capability cookie and the same caller identity used to create the session. This listener is separate from the Paperclip app server.

## Optional runner Live Console demo

`packages/paperclip-runner` launches this separate mock-core API with `pnpm demo:live-console` (or `scripts/live-console-demo-server.mjs`). The CLI defaults to `127.0.0.1:4174`; `--host` and `--port` configure the bind, but the listener rejects non-loopback hosts. Browser requests require loopback socket addresses, the exact loopback Host and port, and same-origin Fetch Metadata. Mutations also require JSON and a matching Origin. Programmatic server-side automation can use the generated bearer capability returned by `directApiAuthorization()`.

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/api/liveConsole/health` | Health and boundary information. |
| GET | `/api/liveConsole/manifests` | Available demo tool manifests. |
| POST | `/api/liveConsole/sessions` | Create a mock session. |
| GET | `/api/liveConsole/sessions/{sessionId}` | Read session state. |
| GET | `/api/liveConsole/sessions/{sessionId}/events` | Read buffered session events; accepts an `after` query cursor. |
| GET | `/api/liveConsole/sessions/{sessionId}/stream` | Subscribe to session events over SSE; accepts an `after` query cursor. |
| POST | `/api/liveConsole/sessions/{sessionId}/close` | Close the mock session. |
| POST | `/api/liveConsole/sessions/{sessionId}/turns` | Start a turn. |
| POST | `/api/liveConsole/sessions/{sessionId}/steer` | Steer a turn. |
| POST | `/api/liveConsole/sessions/{sessionId}/interrupt` | Interrupt a turn. |
| POST | `/api/liveConsole/sessions/{sessionId}/requests/{requestId}/resolve` | Resolve a pending runtime request. |
| POST | `/api/liveConsole/sessions/{sessionId}/goal/{action}` | Apply a harness goal operation (`get`, `pause`, `resume`, `clear`, or `set`). |
| POST | `/api/liveConsole/sessions/{sessionId}/reconnect` | Reconnect the mock session. |

Session IDs are generated by the service; unknown sessions return 404, and unsupported methods on a valid session path return 405. A valid bearer capability bypasses the browser Origin and Fetch Metadata checks. This listener is a loopback-only demo API, separate from the Paperclip app server.

## Optional Google Sheets MCP HTTP server

The published `paperclip-google-sheets-mcp-http-server` binary is a standalone Streamable HTTP MCP service for Paperclip `remote_http` connections. It binds to loopback by default on port `8849`; `GOOGLE_SHEETS_MCP_HOST` and `GOOGLE_SHEETS_MCP_PORT` configure the bind address and port, while `PORT` overrides the port. A non-loopback bind requires `GOOGLE_SHEETS_MCP_TOKEN`; when set, the `/mcp` endpoint requires `Authorization: Bearer <token>`.

| Method | Path | Notes |
| --- | --- | --- |
| GET, POST, DELETE | `/mcp` | MCP Streamable HTTP transport. The wrapper matches this exact path and delegates these methods to the pinned MCP SDK; it parses a request body only for POST. Other methods receive 405 from the SDK. |

The server returns 404 for paths other than `/mcp`. This is a separate package listener, not the Paperclip app's OAuth-protected `/mcp/paperclip` ingress.

## Optional plugin SDK UI dev server

The `paperclip-plugin-dev-server` binary (or `startPluginDevServer` API) serves a plugin's built UI locally for development. It defaults to `127.0.0.1:4177`; the CLI's `--host` and `--port` flags can change the bind. It has no authentication. The server dispatches by request URL without checking the HTTP method, so the table records the lack of a method check.

| Method | Path | Notes |
| --- | --- | --- |
| No method check | `/__paperclip__/health` | Returns local server diagnostics as JSON. The handler matches the raw URL exactly, so adding a query string does not match this route. |
| No method check | `/__paperclip__/events` | Server-sent event stream for plugin UI hot reload. The handler matches the raw URL exactly, so adding a query string does not match this route. |
| No method check | `/{*path}` | Serves a file from the configured UI build directory; the root path maps to `/index.js`. Query strings are ignored for file lookup. Missing files and blocked path traversal return 404. |

This is a local development helper, separate from the plugin UI route mounted by the Paperclip app.

## Optional KV and MCP Tasks demo HTTP servers

The published `@paperclipai/kv-demo-mcp-server` package provides two separately launched HTTP demos. Both bind to loopback by default and accept an optional bearer token. The KV server defaults to port `8848`; the Tasks server defaults to `8849` (the same default port as the Google Sheets MCP server, so change one port if running both).

### KV demo server

`paperclip-kv-demo-mcp-server` reads `KV_DEMO_HOST`, `KV_DEMO_PORT` or `PORT`, and `KV_DEMO_TOKEN`. The token protects non-root routes such as `/api/state` and `/mcp`; the HTML page remains available and hides values while a token is configured. `KV_DEMO_HOST` can select a non-loopback bind; the server does not enforce a token for that bind.

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/`, `/index.html` | Values UI. |
| GET | `/api/state` | JSON snapshot of the key/value store; requires the optional bearer token when configured. |
| GET, POST, DELETE | `/mcp` | Stateless MCP Streamable HTTP transport. The wrapper matches this path and delegates these methods to the pinned MCP SDK; it parses a request body only for POST. Other methods receive 405 from the SDK. |

### MCP Tasks demo server

`paperclip-tasks-demo-mcp-server` reads `TASKS_DEMO_HOST`, `TASKS_DEMO_PORT` or `PORT`, and `TASKS_DEMO_TOKEN`. The optional token protects non-root routes such as `/api/state` and `/mcp`; the status page remains available and hides task state while a token is configured. `TASKS_DEMO_HOST` can select a non-loopback bind; the server does not enforce a token for that bind. Its MCP transport is plain JSON-RPC over POST and does not use a session or SSE transport.

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/`, `/index.html` | Tasks status page. |
| GET | `/api/state` | JSON task-state snapshot; requires the optional bearer token when configured. |
| POST | `/mcp` | Stateless MCP Tasks JSON-RPC requests; requires the optional bearer token when configured. Other methods receive 405 with `Allow: POST`. |

Unmatched paths return 404 after any configured bearer-token check. JSON-RPC methods such as `tools/call` and `tasks/get` are carried in `/mcp` request bodies, not separate HTTP paths. These are demo services, separate from Paperclip's app listener and public MCP ingress.

## Protocol, webhook, and app-level ingress

These handlers are mounted outside the aggregated `/api` router, use non-board credentials, or are deliberately omitted from the board/agent OpenAPI catalog. Availability depends on the configuration noted in each group.

### Cloud control and setup callbacks

| Method | Path | Notes |
| --- | --- | --- |
| POST | `/api/instance/connector-events/wake` | Cloud-control assertion required. |
| GET | `/api/instance/ephemeral-enrollment/eligibility` | Cloud-control assertion required. |
| POST | `/api/instance/ephemeral-enrollment/prepare` | Cloud-control assertion required. |
| POST | `/api/instance/ephemeral-enrollment/migrate` | Cloud-control assertion required. |
| GET | `/api/chat-github/manifest/callback` | GitHub app manifest setup return. |
| GET | `/api/chat-github/cloud/callback` | Cloud GitHub app setup return. |
| GET | `/api/chat-github/identity/callback` | GitHub identity OAuth return. |
| GET | `/oidc/companies/{companyId}/.well-known/openid-configuration` | Public workload identity discovery; returns 404 until an issuer key exists. |
| GET | `/oidc/companies/{companyId}/jwks.json` | Public workload identity JWKS; returns 404 until an issuer key exists. |
| GET | `/api/runtime/runner/attachment` | Short-lived, signed runner attachment download. |
| PUT | `/api/agent-setup-progress/{id}/checklist` | Setup bearer token, scoped to one checklist. |
| POST | `/api/agent-setup-progress/{id}/items/{key}` | Setup bearer token, scoped to one checklist. |
| POST | `/api/agent-setup-progress/{id}/finish` | Setup bearer token, scoped to one checklist. |
| ALL | `/api/auth/{*authPath}` | Optional Better Auth catchall when a handler is supplied. |
| ALL | `/api/internal/cloud-inference/v1/{*subpath}` | Internal run-token authenticated inference proxy. |

### Root-level LLM reflection documents

`llmRoutes` is also mounted at the app root, making these URLs available without the `/api` prefix. They use the same board or permitted-agent access check as their `/api/llms/...` counterparts.

| Method | Path |
| --- | --- |
| GET | `/llms/agent-configuration.txt` |
| GET | `/llms/agent-configuration/{adapterType}.txt` |
| GET | `/llms/agent-icons.txt` |

### Run-bound runtime connection tools

These routes use short-lived, heartbeat-bound credentials and are mounted at the app root for agent runtimes.

| Method | Path |
| --- | --- |
| POST | `/mcp/runtime-tools` |
| POST | `/runtime-tools/connections/search` |
| POST | `/runtime-tools/connections/request` |
| POST | `/runtime-tools/github/credentials` |

`GET /mcp/runtime-tools` is registered only to return `405 Method Not Allowed` with `Allow: POST`.

### Provider webhooks

| Method | Path | Notes |
| --- | --- | --- |
| POST | `/api/chat-webhooks/{publicId}/{provider}` | Chat provider signed webhook ingress. |
| POST | `/api/chat-webhooks/agentmail/{publicId}` | AgentMail signed webhook ingress. |
| POST | `/api/voice-webhooks/{publicId}/events` | Signed voice-provider event callback. |
| POST | `/api/voice-webhooks/{publicId}/tools` | Signed voice-provider tool callback. |

### Customer-success inspection protocol

Mounted at `/api/customer-success/v1`; these use the inspection protocol’s Cloud permit or managed-run authority rather than ordinary board/agent auth.

| Method | Path |
| --- | --- |
| GET | `/api/customer-success/v1/run-authority` |
| POST | `/api/customer-success/v1/read` |
| POST | `/api/customer-success/v1/read-v2` |
| POST | `/api/customer-success/v1/read-v3` |
| POST | `/api/customer-success/v1/run-liveness` |

### Muse receiver protocol

The receiver is mounted under `/api/muse/v1` and accepts only exact method/path pairs from `packages/shared/src/muse-protocol.ts`. It uses dedicated Muse credentials and is versioned independently from the board API.

| Method | Path |
| --- | --- |
| GET | `/api/muse/v1/assets/{assetVersion}/{assetFile}` where `assetVersion` is `1` through `9` and `assetFile` is `manifest.json`, `client.py`, `detector.sh`, or `instructions.md` (36 concrete routes) |
| POST | `/api/muse/v1/pair` |
| POST | `/api/muse/v1/refresh` |
| POST | `/api/muse/v1/oauth/register` |
| GET | `/api/muse/v1/oauth/authorize` |
| POST | `/api/muse/v1/oauth/token` |
| POST | `/api/muse/v1/oauth/revoke` |
| GET | `/api/muse/v1/oauth/metadata` |
| GET | `/api/muse/v1/signal` |
| POST | `/api/muse/v1/commands` |
| POST | `/api/muse/v1/queries` |
| POST | `/api/muse/v1/cleanup` |
| POST | `/api/muse/v1/detector-cleanup` |

### Public MCP ingress

Mounted only when the instance has a valid public MCP URL. These paths serve MCP/OAuth protocols; MCP methods such as `tools/list` and `tools/call` are request methods carried over the transport URL, not separate HTTP paths.

| Method | Path | Notes |
| --- | --- | --- |
| POST | `/mcp/paperclip` | Personal MCP transport; after OAuth authentication, other methods return 405 with `Allow: POST`. |
| POST | `/mcp/runner` | Dot/agent MCP transport; after OAuth authentication, other methods return 405 with `Allow: POST`. |
| GET | `/.well-known/oauth-protected-resource` | Personal MCP resource metadata. |
| GET | `/.well-known/oauth-protected-resource/mcp/paperclip` | Personal MCP resource metadata. |
| GET | `/.well-known/oauth-authorization-server` | Personal MCP authorization-server metadata. |
| GET | `/.well-known/oauth-protected-resource/mcp/runner` | Dot MCP resource metadata. |
| GET | `/.well-known/oauth-authorization-server/mcp/runner/oauth` | Dot MCP authorization-server metadata. |
| POST | `/mcp/oauth/register`, `/mcp/oauth/device_authorization`, `/mcp/oauth/token`, `/mcp/oauth/revoke` | Personal MCP OAuth. |
| GET | `/mcp/oauth/authorize` | Personal MCP OAuth. |
| POST | `/mcp/runner/oauth/register`, `/mcp/runner/oauth/device_authorization`, `/mcp/runner/oauth/token`, `/mcp/runner/oauth/revoke` | Dot MCP OAuth. |
| GET | `/mcp/runner/oauth/authorize` | Dot MCP OAuth. |
| GET | `/mcp/setup`, `/mcp/setup.md` | Personal MCP setup page; content negotiation on `/mcp/setup` can return HTML or Markdown. |
| PUT | `/mcp/files/upload`, `/mcp/runner/files/upload` | Authenticated MCP file upload. |
| GET | `/mcp/files/download`, `/mcp/runner/files/download` | Authenticated MCP file download. |
| POST | `/mcp/runner/oauth/cloud-principal` | Dot Cloud principal exchange; other methods return 405 with `Allow: POST`. |
| POST | `/mcp/native-runs/{runId}` | Internal run-bound MCP relay; other methods return 405 with `Allow: POST`. |
| POST | `/mcp/gateways/{gatewayPublicId}` | Public MCP gateway transport. |
| GET | `/mcp/gateways/{gatewayPublicId}` | Registered to return `405 Method Not Allowed` with `Allow: POST`. |

The API router also exposes MCP connection-management paths under `/api/mcp/...` and `/api/dot-mcp/...`; those ordinary board-authenticated routes are included in the REST tables above.

### Conditional PostHog proxy

When browser analytics proxying is enabled, `/_ph` forwards only these allowlisted paths and methods; other requests return 404.

| Method | Path |
| --- | --- |
| POST | `/_ph/e`, `/_ph/i/v0/e`, `/_ph/batch`, `/_ph/s`, `/_ph/flags`, `/_ph/decide` |
| GET | `/_ph/array/{token}/config` and `/_ph/array/{token}/config.js` |
| GET | `/_ph/static/{optional-version}/{filename}.js` |

## Mount discrepancy

`server/src/routes/openapi.ts` currently documents the plugin UI bundle as `GET /api/_plugins/{pluginId}/ui/{filePath}`, while `server/src/app.ts` mounts `pluginUiStaticRoutes` at the app root and the handler declares `/_plugins/:pluginId/ui/*filePath`. The runtime URL is therefore `GET /_plugins/{pluginId}/ui/{*filePath}`; the dynamic-routes table lists that mounted path.

## WebSocket upgrade endpoints

The Core app registers these upgrade paths directly; they are not ordinary Express REST handlers. Use `wss://` when connecting through TLS termination and send the authentication or session material required by the owning service. The optional runnerd listener described below uses its own TCP socket.

| Transport | Path | Purpose |
| --- | --- | --- |
| WebSocket | `/api/companies/{companyId}/events/ws` | Company live-event stream. |
| WebSocket | `/api/runner/v1/connect/{runId}` | Run-bound runner PRP control channel on the Core app; the optional runnerd `listen_ws` mode also serves this path on a separate runner listener. |
| WebSocket | `/api/environment-custom-image-setup-sessions/{sessionId}/terminal/ws` | Custom-image setup terminal; also requires a terminal session identifier. |
| WebSocket | `/api/plugins/{pluginId}/api/{pluginRoute}` | Dynamic plugin route when the plugin declares WebSocket transport. |
| WebSocket | `/api/plugins/{pluginId}/api/` | Root plugin WebSocket route when a plugin declares local path `/`; this root upgrade requires the trailing slash. |

### Optional runnerd `listen_ws` transport

The `paperclip-runnerd` binary can bind its own listener for the same run-specific PRP WebSocket path above. Listener mode requires `--listen-address 0.0.0.0` and `--listen-path /api/runner/v1/connect/{runId}`; `--listen-port` defaults to `43127`. It is selected instead of `--connect-url`, requires `PAPERCLIP_RUNNER_BOOTSTRAP_TICKET`, and accepts one connection at a time. This is a separate TCP listener from the Core app's WebSocket route.

The TCP listener binds all IPv4 interfaces and does not terminate TLS itself. It does not use HTTP bearer auth: after the WebSocket upgrade, the PRP protocol performs a run/session-bound credential challenge and proof; subsequent protocol frames are encrypted. The listener accepts only the configured run path; query strings and WebSocket extensions are rejected with HTTP 400.

## Dynamic extension routes

Plugin API manifests can declare `GET`, `POST`, `PATCH`, or `DELETE` HTTP methods; WebSocket declarations are restricted to `GET` with board authentication.

| Method | Path | Notes |
| --- | --- | --- |
| Plugin-declared methods | `/api/plugins/{pluginId}/api/{pluginRoute}` | A ready plugin may register HTTP or WebSocket routes in its manifest; available subpaths depend on installed plugins. |
| Plugin-declared methods | `/api/plugins/{pluginId}/api` (and `/api/plugins/{pluginId}/api/`) | A ready plugin may declare its local HTTP route as `/`, registering a root route at the API namespace. |
| GET | `/_plugins/{pluginId}/ui/{*filePath}` | Static plugin UI bundle route, mounted at the app root. |

## Source of truth

- Route aggregation and app-level mounts: [`server/src/app.ts`](../paperclipv2026.1202.0/server/src/app.ts).
- OpenAPI contract and its live endpoint: [`server/src/routes/openapi.ts`](../paperclipv2026.1202.0/server/src/routes/openapi.ts), `GET /api/openapi.json`.
- Route-to-OpenAPI coverage contract: [`server/src/__tests__/openapi-routes.test.ts`](../paperclipv2026.1202.0/server/src/__tests__/openapi-routes.test.ts).
- Muse’s exact public route manifest: [`packages/shared/src/muse-protocol.ts`](../paperclipv2026.1202.0/packages/shared/src/muse-protocol.ts).
- Separate ephemeral-migration listener: [`server/src/maintenance/ephemeral-migration.ts`](../paperclipv2026.1202.0/server/src/maintenance/ephemeral-migration.ts) and [`server/src/maintenance/ephemeral-migration-service.ts`](../paperclipv2026.1202.0/server/src/maintenance/ephemeral-migration-service.ts).
- Optional runner capability preview gateway: [`packages/paperclip-runner/src/live/tailnet-gateway.ts`](../paperclipv2026.1202.0/packages/paperclip-runner/src/live/tailnet-gateway.ts).
- Capability preview upstream API: [`packages/paperclip-runner/scripts/capability-issue-thread-server.mjs`](../paperclipv2026.1202.0/packages/paperclip-runner/scripts/capability-issue-thread-server.mjs).
- Optional runner Scenario Chat demo: [`packages/paperclip-runner/src/live/scenario-chat-demo-server.ts`](../paperclipv2026.1202.0/packages/paperclip-runner/src/live/scenario-chat-demo-server.ts), [`packages/paperclip-runner/src/live/scenario-chat-loopback-proxy.ts`](../paperclipv2026.1202.0/packages/paperclip-runner/src/live/scenario-chat-loopback-proxy.ts), and [`packages/paperclip-runner/scripts/run-scenario-chat-demo.sh`](../paperclipv2026.1202.0/packages/paperclip-runner/scripts/run-scenario-chat-demo.sh).
- Optional runner Live Console demo: [`packages/paperclip-runner/src/mock-core/live-console-demo-server.ts`](../paperclipv2026.1202.0/packages/paperclip-runner/src/mock-core/live-console-demo-server.ts), [`packages/paperclip-runner/scripts/live-console-demo-server.mjs`](../paperclipv2026.1202.0/packages/paperclip-runner/scripts/live-console-demo-server.mjs), and [`packages/paperclip-runner/package.json`](../paperclipv2026.1202.0/packages/paperclip-runner/package.json).
- Google Sheets MCP HTTP listener: [`packages/google-sheets-mcp-server/src/http.ts`](../paperclipv2026.1202.0/packages/google-sheets-mcp-server/src/http.ts), [`packages/google-sheets-mcp-server/src/config.ts`](../paperclipv2026.1202.0/packages/google-sheets-mcp-server/src/config.ts), [`packages/google-sheets-mcp-server/src/http-server.ts`](../paperclipv2026.1202.0/packages/google-sheets-mcp-server/src/http-server.ts), and the pinned MCP SDK version in [`pnpm-lock.yaml`](../paperclipv2026.1202.0/pnpm-lock.yaml).
- Plugin SDK local UI dev server: [`packages/plugins/sdk/src/dev-server.ts`](../paperclipv2026.1202.0/packages/plugins/sdk/src/dev-server.ts), [`packages/plugins/sdk/src/dev-cli.ts`](../paperclipv2026.1202.0/packages/plugins/sdk/src/dev-cli.ts), and [`packages/plugins/sdk/package.json`](../paperclipv2026.1202.0/packages/plugins/sdk/package.json).
- KV and Tasks demo HTTP listeners: [`packages/kv-demo-mcp-server/src/http.ts`](../paperclipv2026.1202.0/packages/kv-demo-mcp-server/src/http.ts), [`packages/kv-demo-mcp-server/src/config.ts`](../paperclipv2026.1202.0/packages/kv-demo-mcp-server/src/config.ts), [`packages/kv-demo-mcp-server/src/main.ts`](../paperclipv2026.1202.0/packages/kv-demo-mcp-server/src/main.ts), [`packages/kv-demo-mcp-server/src/tasks/http.ts`](../paperclipv2026.1202.0/packages/kv-demo-mcp-server/src/tasks/http.ts), [`packages/kv-demo-mcp-server/src/tasks/main.ts`](../paperclipv2026.1202.0/packages/kv-demo-mcp-server/src/tasks/main.ts), [`packages/kv-demo-mcp-server/README.md`](../paperclipv2026.1202.0/packages/kv-demo-mcp-server/README.md), and [`packages/kv-demo-mcp-server/package.json`](../paperclipv2026.1202.0/packages/kv-demo-mcp-server/package.json).
- Dynamic plugin API routes: [`server/src/routes/plugins.ts`](../paperclipv2026.1202.0/server/src/routes/plugins.ts), [`server/src/realtime/plugin-api-ws.ts`](../paperclipv2026.1202.0/server/src/realtime/plugin-api-ws.ts), and [`packages/shared/src/validators/plugin.ts`](../paperclipv2026.1202.0/packages/shared/src/validators/plugin.ts).
- WebSocket handlers: [`server/src/realtime/live-events-ws.ts`](../paperclipv2026.1202.0/server/src/realtime/live-events-ws.ts), [`server/src/realtime/runner-prp-ws.ts`](../paperclipv2026.1202.0/server/src/realtime/runner-prp-ws.ts), and [`server/src/realtime/environment-custom-image-terminal-ws.ts`](../paperclipv2026.1202.0/server/src/realtime/environment-custom-image-terminal-ws.ts).
- Optional `paperclip-runnerd` listener transport: [`packages/paperclip-runner/runner/crates/runner-core/src/bin/paperclip-runnerd.rs`](../paperclipv2026.1202.0/packages/paperclip-runner/runner/crates/runner-core/src/bin/paperclip-runnerd.rs), [`packages/paperclip-runner/runner/crates/runner-core/src/durable/transport.rs`](../paperclipv2026.1202.0/packages/paperclip-runner/runner/crates/runner-core/src/durable/transport.rs), and [`packages/paperclip-runner/runner/DURABLE_TRANSPORT.md`](../paperclipv2026.1202.0/packages/paperclip-runner/runner/DURABLE_TRANSPORT.md).
- MCP discovery and transfer routes: [`server/src/services/public-mcp/discovery.ts`](../paperclipv2026.1202.0/server/src/services/public-mcp/discovery.ts) and [`server/src/services/public-mcp/file-transfers.ts`](../paperclipv2026.1202.0/server/src/services/public-mcp/file-transfers.ts).
