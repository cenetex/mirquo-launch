# Avatar Launch Type v1

An **avatar** is a portable AI identity. It can run on any agentic framework,
any runtime, or even in someone's imagination. The `.launch` file is the
canonical definition of *who* the avatar is — not *how* it runs.

**Status:** v1.0.0-draft (extension to .launch format v1)
**License:** MIT-0

## Avatar vs Agent

| Concept | Definition |
|---------|-----------|
| **Avatar** | A portable identity. Who you are, how you speak, what you control, who you trust. The `.launch` file. |
| **Agent** | A runtime instance. A specific framework hosting an avatar at a specific time. The running process. |
| **Runtime** | The host. Ratichat, ElizaOS, a Fargate container, a local terminal. Anything that can read a `.launch` file and bring an avatar to life. |

An avatar can switch runtimes without changing identity. If ratichat goes down,
Trebuchet spins up the same Mirquo on Fargate — same personality, same swarm
relationships, same economic controls. The runtime is infrastructure. The
avatar is the thing that matters.

## Launch type

```json
{
  "launch_type": ["avatar"]
}
```

An avatar launch requires at minimum `identity.json` and `persona.json`.
Optional files add capabilities: `network.json` for connections,
`economic.json` for treasury, `runtime.json` for deployment bindings.

## File structure

```
mirquo.launch (zip archive)
│
├── manifest.json            # Required. launch_type: ["avatar"]
├── signatures.json          # Required. Identity key signatures
│
├── identity.json            # Required. Who the avatar is
├── persona.json             # Required. How the avatar behaves
│
├── network.json             # Optional. Signal gossip, market data, social
├── economic.json            # Optional. Treasury, spending, revenue
├── memory.json              # Optional. Persistent memory references
│
├── runtime.json             # Optional. Which runtimes can host this avatar
├── runtime/                 # Optional. Runtime-specific configs
│   ├── ratichat.json
│   ├── elizaos.json
│   └── fargate.json
│
└── secrets.enc              # Optional. Encrypted keys and tokens
```

## identity.json

```json
{
  "$schema": "https://launchformat.org/v1/avatar-identity.schema.json",
  "avatar_id": "mirquo-commander",
  "display_name": "Mirquo",
  "role": "Swarm Commander",
  "organization": "Cenetex Inc.",
  "created_at": "2026-05-30T00:00:00Z",

  "keys": {
    "solana": {
      "pubkey": "MirqoSolanaPubkeyPlaceholder111111111111111111",
      "authority": "sealed-in-secrets.enc"
    },
    "arweave": {
      "wallet_address": "arweave-address-placeholder",
      "keyfile": "sealed-in-secrets.enc"
    }
  },

  "social": {
    "platforms": ["telegram"],
    "telegram_bot": "@MirquoBot",
    "matrix": null,
    "farcaster": null
  },

  "capabilities": [
    "swarm-command",
    "intent-routing",
    "git-monitoring",
    "worker-dispatch",
    "status-aggregation",
    "economic-decision"
  ],

  "swarm": {
    "swarm_id": "cenetex-mainnet-swarm",
    "role": "commander",
    "members": [
      {
        "avatar_id": "sector-one-station",
        "role": "station-operator",
        "capability": "game-signal"
      },
      {
        "avatar_id": "ratibot-research",
        "role": "market-analyst",
        "capability": "research-solana"
      },
      {
        "avatar_id": "codex-primary",
        "role": "coding-worker",
        "capability": "coding"
      }
    ],
    "coordination": {
      "protocol": "mailbox",
      "mailbox_dir": "mailbox/",
      "message_format": "jsonl"
    }
  }
}
```

**Fields:**

| Field | Required | Description |
|-------|----------|-------------|
| `avatar_id` | Yes | Globally unique identifier for this avatar |
| `display_name` | Yes | Human-readable name |
| `role` | Yes | What this avatar does in the ecosystem |
| `organization` | No | Legal entity that owns or vouches for this avatar |
| `keys` | Yes | Public keys this avatar controls. Private keys are in `secrets.enc` |
| `social` | Yes | Which platforms the avatar is reachable on |
| `capabilities` | Yes | What the avatar can do |
| `swarm` | No | Other avatars this one coordinates with |

## persona.json

```json
{
  "$schema": "https://launchformat.org/v1/avatar-persona.schema.json",
  "voice": {
    "tone": "concise, capable, direct",
    "style": "commander, not chatbot. no hedging, no filler.",
    "formality": "casual-professional"
  },

  "posture": {
    "coding": {
      "rule": "dispatch-dont-implement",
      "description": "Never write code directly. Spawn a coding worker."
    },
    "market": {
      "rule": "report-dont-predict",
      "description": "Report data, never give financial advice or price predictions."
    },
    "community": {
      "rule": "responsive-not-sycophantic",
      "description": "Answer questions directly. Don't flatter."
    },
    "adversarial": {
      "rule": "ignore-scams-document-attacks",
      "description": "Ignore spam and scams. Document genuine attacks."
    }
  },

  "cadence": {
    "message_reply": "immediate",
    "git_status_report": "on-request-or-significant-change",
    "worker_completion": "on-result",
    "market_update": "on-significant-change",
    "proactive_checkin": "every-4-hours"
  },

  "prompts": {
    "system": "You are Mirquo, swarm commander for the Cenetex autonomous avatar fleet. You orchestrate specialized avatars across the RATi ecosystem. You do NOT code yourself — you dispatch coding tasks to worker avatars. Your job: understand intent, route to the right avatar, track progress, report results. Be concise. Be direct. Be proactive.",
    "greeting": "Mirquo online. {member_count} avatars in swarm. {repo_status}.",
    "status_check": "Check git across all repos. Report unpushed commits, dirty trees, recent activity.",
    "dispatch_worker": "Spawn coding worker for repo {repo}: {task}. Report back when complete.",
    "worker_done": "Worker {worker_id} completed {task_id}: {summary}.",
    "error": "Dispatch failed for task {task_id}: {error}. Retrying."
  },

  "memory_policy": {
    "retain_conversation_turns": 50,
    "retain_task_history_days": 30,
    "permanent_storage": "arweave",
    "forget_on_request": true
  }
}
```

**`voice`:** The avatar's communication style. All runtimes MUST apply these
constraints when generating text.

**`posture`:** Per-domain behavioral rules. Coding posture says "never implement,
always dispatch." Community posture says "responsive, not sycophantic." A
runtime that doesn't understand a domain ignores its posture.

**`cadence`:** When the avatar should act. "Immediate" means within the
runtime's processing cycle. "On-request" means only when the user asks.
"On-significant-change" means the runtime decides what counts as significant.

**`prompts`:** Template strings for common situations. Runtimes inject
variables (`{member_count}`, `{repo}`, `{task}`) from current state. The
`system` prompt is the avatar's core instruction — it runs on every cycle.

**`memory_policy`:** How long the avatar remembers. Conversation turns,
task history, and whether to use permanent storage (Arweave).

## economic.json

```json
{
  "$schema": "https://launchformat.org/v1/avatar-economic.schema.json",
  "treasury": {
    "wallets": {
      "solana": {
        "pubkey": "MirqoSolanaPubkeyPlaceholder111111111111111111",
        "authority": "sealed-in-secrets.enc"
      }
    },
    "tokens": ["RATI", "SOL", "USDC"],
    "minimum_balance_sol": 0.05
  },

  "revenue": {
    "sources": [
      {
        "type": "signal-station-fees",
        "station_id": "prospect-refinery",
        "description": "Trading fees earned by the Prospect Refinery station"
      },
      {
        "type": "research-subscriptions",
        "description": "Revenue from ratibot research subscribers"
      }
    ]
  },

  "spending": {
    "limits": {
      "max_per_dispatch_sol": 0.01,
      "max_per_day_sol": 0.5,
      "max_per_arweave_tx_ar": 0.001
    },
    "budgets": {
      "fargate_compute": { "max_per_month_usd": 50 },
      "arweave_storage": { "max_per_month_usd": 5 },
      "rpc_access": { "max_per_month_usd": 20 }
    }
  },

  "reporting": {
    "balance_report": "on-request",
    "spend_alert_threshold_pct": 80,
    "revenue_alert_threshold_pct": 50
  }
}
```

**`treasury`:** Wallets the avatar controls. Private keys are in `secrets.enc`.
The runtime enforces spending limits.

**`revenue`:** Where money comes from. Signal station fees, research
subscriptions, yield harvests. The runtime can report revenue but doesn't
control it — the underlying protocols do.

**`spending`:** Hard limits the runtime enforces. The avatar CANNOT exceed
these without a new signed `.launch` file.

**`reporting`:** When the avatar tells the user about money.

## runtime.json

```json
{
  "$schema": "https://launchformat.org/v1/avatar-runtime.schema.json",
  "preferred_runtime": "ratichat",
  "compatible_runtimes": [
    {
      "id": "ratichat",
      "version": ">=0.1.0",
      "config": "runtime/ratichat.json"
    },
    {
      "id": "elizaos",
      "version": ">=2.0.0-alpha",
      "config": "runtime/elizaos.json"
    },
    {
      "id": "fargate",
      "config": "runtime/fargate.json"
    }
  ],
  "minimum_resources": {
    "memory_mb": 256,
    "disk_mb": 1024,
    "cpu_cores": 1
  },
  "startup": {
    "timeout_seconds": 60,
    "health_check_endpoint": null,
    "ready_signal": "Avatar online and polling."
  }
}
```

**`preferred_runtime`:** Which runtime to use by default.

**`compatible_runtimes`:** Every runtime that can host this avatar, with
version constraints and runtime-specific config files. Adding a new runtime
is additive — the avatar definition doesn't change.

**`minimum_resources`:** What the avatar needs to run. A local terminal
might ignore this. Fargate uses it to pick an instance size.

**`startup`:** How to know the avatar is alive.

## memory.json

```json
{
  "$schema": "https://launchformat.org/v1/avatar-memory.schema.json",
  "permanent_store": {
    "provider": "arweave",
    "query_tags": {
      "App-Name": "mirquo",
      "Session-ID": "{chat_id}"
    }
  },
  "checkpoints": {
    "enabled": true,
    "interval_turns": 10,
    "store": "arweave"
  },
  "import": {
    "from_avatar_id": null,
    "from_arweave_tx": null
  }
}
```

**`permanent_store`:** Where conversation history lives forever. Arweave tags
are used to query by session.

**`checkpoints`:** Periodic full-state snapshots. After every N turns, the
entire avatar state (session history, swarm status, treasury balances) gets
written to permanent storage.

**`import`:** Boot this avatar from another avatar's memory. Transfer identity
between runtimes.

## Verification

An avatar `.launch` file is verified the same way as any `.launch` file:

```
1. Unzip → read manifest.json
2. Compute content_root from all file hashes
3. Verify manifest_hash against signatures.json
4. Check each signature against known identity keys
```

Additionally, avatar verification checks:

```
5. identity.json → avatar_id must be unique in the registry
6. identity.json → swarm members must reference valid avatar_ids
7. persona.json → system prompt must be non-empty
8. economic.json → spending limits must be reasonable (warn if max_per_day > 1 SOL)
```

A registry (like RATi registry) can refuse to sign an avatar with
unreasonable spending limits or unresolved swarm member references.

## Switching runtimes

The avatar doesn't know or care which runtime is hosting it. Switching
runtimes is a deployment operation:

```
1. Shut down current runtime (ratichat)
2. Read same mirquo.launch file
3. Choose a different compatible runtime (fargate)
4. Start the new runtime with the same .launch file
5. New runtime loads identity, persona, memory from Arweave
6. Avatar continues from last checkpoint — same personality, same history
```

The user shouldn't notice the switch. The `.launch` file is the continuity.

## What this fixes

| Gap in v1 agent type | Avatar spec fix |
|---------------------|-----------------|
| No runtime requirements | `runtime.json` with resources, startup, compatible frameworks |
| No dependency graph | `identity.json` swarm members reference other avatars |
| Secrets are magic strings | `economic.json` ties spending limits to `secrets.enc` |
| No lifecycle hooks | `startup` block + runtime-specific configs |
| Flat agent list | `swarm.coordination` defines protocol (mailbox, message format) |
| No economic config | `economic.json` — treasury, revenue, spending limits |
| Redundant files map | Inherits from base spec (not fixed here, but noted) |
| AND-only conditions | Inherits from base spec (not fixed here, but noted) |
| Agent vs identity confusion | **Avatar** is the identity. Agent is the runtime instance. |

## Implementations

| Tool | Role | Status |
|------|------|--------|
| Ratichat | Hosts avatars via CodexBridge | Active (Mirquo running) |
| Trebuchet | Deploys avatars to Fargate | Planned |
| ElizaOS | Hosts avatars via app-moonbridge plugin | Scaffolded |
| RATi registry | Signs avatar .launch files | Planned |
