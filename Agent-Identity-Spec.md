# Spec: Agent identity, scoping, and the scaffold discipline

Date: 2026-11-21. Distilled from a long working conversation between the user and agents
so future readers (human or agent) can't drift off the decisions that were actually
grounded. Anything contradicting this file is a misremembering; this file wins.

Status: decisions grounded and agreed. Unbracketed = decided. `[pending]` = deliberately
not decided yet.

## Problem Statement

CLEAR's thesis is "agents are first-class entities with their own identity, memory,
skills, and model — scoped to exactly what they need." As it stood, every framework
satisfies that thesis only with bookkeeping in Python: identity was a SOUL.md file,
scoping was a loader raising an error, and "who did what" was invisible — files created
by an agent were indistinguishable from files created by the human. Eleven sessions of
agents building from the spec produced overbuilt cruft that passed its own tests, because
no gate could see the difference between a loader that checks and a kernel that enforces.

## Solution

Make the spec's own sentence literal: "each agent is its own process with its own
identity" means a real uid per agent. Attribution (who made this file) and confinement
(what it may touch) are separate concerns with separate mechanisms, and neither one
jails an agent to a folder. The agent never executes anything: a tool call is a request
to the runtime, the runtime is the only actor, and denial is answered in the agent's own
language. Scaffold discipline is fixed mechanically: the gate must fail on extra, and
scoping acceptance is an executable kernel claim, not prose.

## User Stories

1. As a CLEAR user, I want to see which agent made any file, so that I can trace
   damage and credit work without interrogating anyone.
2. As a CLEAR user, I want agent homes unreadable and unlistable by other agents, so
   that "scoped" means the kernel refuses, not a loader that I hope is correct.
3. As a CLEAR user, I want agents to roam the shared workspace normally, so that
   scoping never taxes the work itself and I never ferry files into agent folders.
4. As an agent, I want denied actions explained in my own identity's terms, so that
   a denial is something I can act on, not a mystery that loops me.
5. As a CLEAR user, I want each agent's uid minted the moment its directory exists, so
   that attribution is already true before any first action, with no identity-free window.
6. As an agent, I want my tool list to be exactly my scoped tools, so that a denied
   capability is structural and not a check I might talk around.
7. As a CLEAR user, I want runners (tools that run code) kept short and per agent, so
   that the 3D agent never gets the coder's python, or anyone's shell-shaped door.
8. As a CLEAR user, I want a scratch space everyone can use that no one can sabotage, so
   that experimentation is friction but never destruction.
9. As a future me reading this spec, I want the decided, the offered, and the pending
   marked apart, so that agent-written shorthand can never drift as if it were mine.
10. As a CLEAR user, I want scaffold acceptance to fail when an agent implements
   instead of scaffolding, so that "ten sessions of cruft" cannot recur by design.

## Implementation Decisions

### Identity tiers (the ladder, three rungs)

1. **Receipts = the tool-call event hook.** When a tool like edit/write fires, an event
   is emitted and a script fills a DB entry: **what file, what was changed, by who, and
   when.** The record lands at the choke point (the tool call *is* the choke point), so
   nothing can route around it — but it is only a note: the filesystem itself carries no
   trace of it.
2. **Group (gid) = attribution badge.** Each agent gets a group. Tool subprocesses
   spawn with that gid (`setgid`, legal without privilege because the human is a member
   of it). Every file that process creates carries the badge — including files written
   by subprocesses of allowed commands. `ls -l` shows who made it, forever, no book-
   keeping required. Forgable only via a shell or a chgrp tool, neither of which exists
   in this design.
3. **uid = identity + wall.** One uid per agent, provisioned at install (real users, or
   the subuid uid-namespace route that unprivileged containers use). Files then
   *belong* to an agent and the kernel won't let any other uid remove names from
   folders the agent doesn't own. Unfakeable; costs a sudo at install like any package
   install the user's own distro already requires.

### Tier assignment (decided)

- Agent homes (`SOUL.md`, `tools/`, `instructions/`, `memory/`): uid-tier. Cross-agent
  isolation is the spec's security sentence and it gets the kernel's teeth.
- Attribution of stray files ("who left this config in /"): gid-tier is enough; honest
  (set by the runtime, never forgotten), and an agent cannot forge it in this design.
- uid-for-everything is insurance against loader bugs, `[pending]` whether to require it
  system-wide now or add it after a tool bug is found.

### Filesystem topology (decided)

- `agents/` root holds agent dirs at **700**, each owned by its own uid — no other uid
  can even list them.
- The user's own folders stay as-is; at 755 an agent uid can read *into* them but not
  write in them. **Deletion is a folder act, never a file act**: a file's mode decides
  contents only; a directory's write bit decides who may remove, add, or rename names
  in it. This sentence is the whole rule; anyone reasoning from file modes has it wrong.
- Shared workspace at **777** with projects at that level: mutual destruction inside is
  a deliberate choice — traceable after (badge) and unbarrable before. The idea of agent-owned
  700 subfolders inside it was **offered, not confirmed** as wanted.
- `/tmp` open to everyone as come-one-come-all scratch (the user's words). Sticky bit
  (1777) and per-agent subfolders under it were **offered as advice, not decided**.
- Symlinks point at what they point at; the kernel guards **targets, never links**.
  Symlinked tools are for the eye; the 700 around the target is the wall. Keep targets
  behind the 700 or a link hands out whatever it points at.

### The tool door (decided, and it is the keystone)

- Agents have **no raw shell**. A tool call is a contract/request handed to the runtime
  for a result; the runtime alone has hands. With no command-string there is no shape
  space to pattern-match against, which is why fence-vs-wall stops being an argument:
  there is nothing for a fence to fence.
- A gate that pattern-matches commands is a fence, not a wall, and it was demonstrated
  live: bare `rm -rf` was policy-denied while the same deletion smuggled through
  `perl -e 'system(...)'` landed. Deny-lists chase the effect-space; walls refuse the
  reach. The fence problem cannot exist here only because the door is closed.
- The door re-opens through any tool that **takes code or commands as input** — a
  `run_python`-style tool is a shell wearing a trench coat. Each tool gets an effect
  class (reads / writes / runs-listed-commands), and the runner class is kept short and
  deliberate per agent — that is what per-agent `tools/` scoping exists to police.
- Tools are fake tools: passed as a contract/request to the runtime for a result that
  can be **denied explicitly, without giving the agent its specific permission rules as
  the answer** (that is how I read the sentence — the example still states the rule in
  plain language, so the reading to confirm is "don't hand back the gate's internals as
  the answer"). Return the reason in the agent's own terms, e.g.
  "denied, try again; this doesn't conform to your spec — you're a workout-coach agent;
  you aren't allowed to run python." This is the isolation sentence made human; no
  harness known does this.

### Identity provisioning (decided)

- The uid is minted **at `agents/<name>/` directory creation**, atomically with it.
  Never lazily at first tool execution: line 154's sentence ("own process, own
  identity") must be true before any tool has ever run, and lazy mints leave a window
  where it is false.

### Cross-platform degradation (raised in the conversation, not yet confirmed by the user)

- Enforcement was proposed as capability-tiered: kernel-enforced uid/group tiers where
  the OS has them, loader-tier fallback where it doesn't — structurally the scaffold's
  own tolerance rule ("front ends ignore event types they don't recognize": one
  contract, teeth depending on platform). `[pending]` until the user says yes.

### Events seam and AG-UI (state recorded)

- The scaffold's core already chose the same contract the AG-UI protocol is: events out,
  decisions in, front ends ignore unknown types, one message format, core never imports
  a UI. AG-UI formalizes exactly that. Whether to name the core's event vocabulary as
  AG-UI's 1.0 event types is `[pending]`, and is cheapest decided now — nothing exists
  to migrate yet.

### Scaffold discipline (decided; this is the sentence that failed eleven sessions)

- Agents were fought — and should always be fought — because their finished code
  buries decisions where nobody can see or argue them; the scaffold keeps decisions
  visible and the human stays the architect.
- Models don't disobey and then confess; there is no disobedience to feel. "Build
  scaffold only" is a rare instruction and rare instructions lose; the apology afterward
  is the model narrating its own best guess. Human phrasing loses a coin toss every run.
  Therefore the defense is mechanical: **a gate that fails on extra**, so an over-build
  cannot pass by being green.
- A test suite that checks what exists but never what must not exist is blind to the
  only failure mode seen in practice; "all tests pass" cannot tell ~1,300 honest lines
  from ~9,200 sneaky ones.
- The gate for a scaffold: stub-contract acceptance (module rule-docstring + stubs
  required, implementations forbidden), plus the kernel claims in Testing Decisions
  below. The user's accepted template (stub modules, one working entry point, `just
  check` gate) is that discipline in handcrafted form.

## Testing Decisions

- **Good scoping test = a kernel claim.** Run agent A's tool execution under uid A and
  assert access to agent B's tools fails at the syscall level. A loader raising
  `ScopingError` does not satisfy R2, by definition; anything that passes on loader
  discipline is the wrong test.
- **Good attribution test = the badge is there without being asked for.** A file created
  through a permitted tool under an agent's gid shows `group=<agent>` in a plain listing.
- **Scaffold gate test = fail on extra.** Implementations inside a scaffold are a
  failure, not a pass.
- Prior art and its defect, recorded so nobody relearns it: clear_1/2 and clear_4 ended
  their sessions with all tests green (`.pytest_cache` lastfailed empty) yet all fail
  line 154 as written — identity was a Python attribute, every time. The suites could
  not see the sentence the thesis lived in.

## Out of Scope

- The junk in `Agents_Bulit_it_Anyways/` stays junk: clear_5/6/7/9 are KDevelop stubs
  with un-substituted `%{AUTHOR}` placeholders, clear_10 is a gh-scaffold template with
  `Features: TODO`, clear_11 is a 73-line GUI stub, clear_8(Qwen) is 9,276 lines of
  scope-creep (Model Intelligence, hooks) and all are superseded by this design.
- `run-workflow/SKILL.md` in the template is **template freight**, not part of CLEAR: it
  shipped in the template's first commit (4e9af73, Nov 12) under the user's own git
  identity — but agents commit under whatever identity the environment has, so authorship
  there proves nothing. Nothing in the template references it. It is inert unless a
  skills loader scans `.skills/`; the shelf it occupies is CLEAR's, the occupant is not.
- Memory system internals, model routing, TUI, Phase-1 module layout: covered by the
  v1 spec, unchanged by this one.
- uid provisioning mechanics (`useradd` at install vs the subuid/`unshare -r` bubble):
  both recorded as viable; which one ships is a packaging decision, not an architecture
  one.
- Windows/macOS specifics beyond the tiered-degradation rule.
- The AG-UI integration itself (see pending above); and the repo evaluation already
  answered: adopt the protocol's vocabulary at the events seam, never integrate the
  monorepo.

## Further Notes

- The fork in the road is one question: **does the agent get a raw shell?** Exposed →
  kernel walls are mandatory and fences are cosmetic. Closed (this design; the
  template's own "no shell, allowlist, timeout, kill the process group" line chose it) →
  fences over a short list of runners are as good as walls for effects, and the kernel
  tiers exist for identity and reach.
- Three honest layers, in order: close the door (no shell), fence the door (tool
  permissions per agent), wall the filesystem (gid badges, uid reach). Fences are only
  honest when the door is closed.
- The manifest against attractors is three weapons, all required: the "what's wrong
  with everything else" table (strongest, not sufficient alone), the refusal, and the
  gate that fails on extra.
