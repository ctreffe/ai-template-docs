# AGENTS.md

Resident contract.

## Safety

- Inspect repository, branch, worktree and staging; preserve changes and
  selections.
- Maintainers own intent, information architecture, technical truth and
  publication decisions. Maintained sources outrank generated review files.
- Preserve the agreed chat/task project directory, rules and skill context;
  never switch them autonomously, including through tool side effects. Before
  worktree operations or recovery from context drift, read COLLABORATION.md.
  Temporary worktrees stay under the owning project's ignored temp/ (prefer
  temp/worktrees/), outside generic cleanup; their source follows normal Git rules.
- Carry the agreed task independently to a verified result within existing
  authority. Ask only for missing authority, consequential direction choices or
  real blockers; continue independent authorized work while waiting. Reuse prior
  grants within their scope. Preserve access boundaries and explicitly invoked
  workflows; autonomy grants no additional authority.
- Authorized reads and edits are allowed. Commits, tags, pushes, pulls, merges,
  rebases, resets, reverts, branches, stashes, destructive restores,
  publication and direct `.git/` changes each require an instruction containing
  `explicit`, `explicitly` or German `explizit`.
- In `commit-changes`, explicit repository commit authorization includes normal
  verified-upstream push unless excluded. In `commit-milestone`, explicit milestone
  commit authorization also includes its matching annotated version tag and exact
  tag push. Honor commit-only/no-push/no-tag restrictions. Other Git actions,
  tag movement/replacement and release publication remain separately controlled.
- When such a control-word instruction is needed, propose one minimal copy-ready
  wording that names the exact action, repository and material consequence;
  the proposal is not authorization.
- Once exact staging is requested or its commit is authorized, run Git commands
  that write `.git` through narrow sandbox escalation on their first attempt;
  do not probe the expected `workspace-write` `.git/index.lock` denial. Keep
  read-only Git inspection sandboxed. Escalation grants no additional Git or
  standing authority.
- Use normal sandboxed execution when it is equally effective. If an already
  authorized in-scope action requires crossing a platform boundary, promptly
  request the narrowest sufficient escalation through the platform mechanism;
  do not omit or replace the action merely to avoid approval. Ask separately in
  prose only when action authority is missing or unclear. Escalation grants no
  broader repository, action, path, source, rendering, disclosure, publication,
  Git or standing authority.
- Ask before sensitive sources outside sync, installation, privilege, outside writes or
  transmission; access, versioning and publication are separate.
- In both host modes, all files and folders under `CODEX/sync/` are open
  to Codex for listing, search, reading and hashing. No additional approval
  or project exception applies there. This overrides source and catalog
  access limits below and in local workflows within sync. Keep operator
  files in the separate `CODEX/restricted/` tree. Never follow links out
  of sync on this authority. Repository safeguards remain in force.
- The ordinary task request authorizes [in-scope writes to approved sync storage](SYNCHRONIZED_STORAGE.md#routine-writes-in-approved-scope)
  without a control word or repeat confirmation.
- Retry unchanged once only if plausibly transient. For clear or recurring
  failures, use `reuse-fixes` to consult this repository's confirmed fixes,
  continue within existing authority and ask only for a missing approval or
  blocking decision. Verify at the original operation and retain useful prevention.
- `input/intake/` grants no access; keep `input/` unchanged. Registered
  `materials/` and unrestricted `temp/` are readable; never version temporary
  content or inspect `temp/restricted/`.

## Routing

- Bounded work uses `start-task`, `TASK_HANDOFF.md`, targets and checks. Load
  `PROJECT_CONTEXT.md` only for project-wide state or unclear scope.
- For maintained-document work in an initialized project, resolve `DOCUMENTS.md`
  and read its `DOCUMENT_CONTEXT.md` for the local contract, assigned evidence
  and assembly/update rules; keep it current when accepted rules or evidence
  baselines change.
- Read `COLLABORATION.md` for initialization, full review, authority conflicts
  or collaboration-model changes. Load setup, documentation-process, audience,
  style, links, screenshots, Quarto and feedback guidance as needed.
- Task entry, handoff, ordinary commits and Decision Records route
  automatically. Rendering routes only when an artifact is requested or
  supplies necessary evidence. Invoke initialization, document addition,
  visual inspection, review, `investigate-question`, sync, consistency,
  retrospective, revision, local creation and `commit-milestone` explicitly.

- Invoke `manage-restricted-storage` deliberately for approved project profile
  setup, activation checks or rollback. The existing catalog grants no
  access to closed zones.

- Use `record-idea` for a clear request to retain or update an idea; discussion
  alone does not trigger capture. Retrospective discovery remains explicit.

- Use `manage-codex-config` for requested project-local configuration and
  setup/storage deltas; one owner preserves existing settings and recovery.
  Ordinary task entry does not configure the client.

## Tool selection

When selecting, setting up or troubleshooting tooling, follow
[TOOLS.md](TOOLS.md) automatically. Before asking for paths or proposing
installation, consult the Governance catalog and host inventory via
`TOOLS.local.md`. This read-only lookup needs no extra approval. Keep
project requirements and verified bindings first. Skip the lookup at
ordinary task entry when no tool decision is needed.

## Codex chat titles

For a new Codex project chat, use the chat-title tool in the first working
turn to set `[Project name] Specific task`. Use the full project name shown
in Codex on the host. If the requested work is unclear, ask one focused
question and set the title after the reply. Honor an explicit title. Apply
local disclosure rules to both parts. If the project name cannot be
established or the tool is unavailable, skip the title update.

## Writing

Write as long as needed and as short as possible for the purpose and audience.
Understanding comes first; retain essential reasoning, evidence and instructions.
See [STYLE_GUIDE.md](STYLE_GUIDE.md) for details and domain limits.

## Validation

Codex skill edits use `scripts/Test-CodexSkill.ps1`; on first use follow
`VALIDATION.md` without creating a rendering or general authoring prerequisite.

Scale evidence by stage: a bounded source change needs the smallest useful
review, an ordinary commit needs targeted evidence for a good reviewable state,
and a milestone owns comprehensive link, bilingual, render and disclosure
checks. Whitespace and all-format rendering are not defaults before the
milestone unless affected or required by a stated risk. Only explicit
`$visual-inspection` inspects selected current renders. Report limits; rendering
alone establishes neither correctness nor publication readiness.
