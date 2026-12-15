> Source: https://honcho.dev/docs/v3/documentation/features/advanced/peer-card.md

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://honcho.dev/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://honcho.dev/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Peer Card

> A quick-reference profile of stable biographical facts about a peer

A **peer card** is a list of stable, biographical facts about a peer--name, occupation, preferences, standing instructions--that acts as a quick-reference profile. While the full [representation](https://honcho.dev/docs/v3/documentation/core-concepts/representation.md) contains all of Honcho's reasoning (conclusions, summaries, semantic search results), the peer card captures the grounding facts that should never be forgotten.

Think of it as the front of a contact card: the information an agent needs at a glance to know who it's talking to.

## What Goes in a Peer Card

Peer cards are designed for **durable, biographical information**--things that remain true across sessions and contexts, for months rather than for one task. Ongoing roles, projects, things the peer owns or maintains, and the tools it works with count. Each fact is stored as a single string in a list.

| Category | Examples |
| - | - |
| Identity | `"Name: Alice"`, `"Age: 28"`, `"Location: Portland, OR"` |
| Occupation | `"Works as a senior engineer at Acme Corp"` |
| Work | `"ATTRIBUTE: Maintains: the billing service"`, `"ATTRIBUTE: Tool: Zed"` |
| Relationships | `"Has a dog named Max"`, `"Married to Bob"` |
| Instructions | `"INSTRUCTION: Always address as Dr. Chen"` |
| Preferences | `"PREFERENCE: Prefers concise responses"` |
| Traits | `"TRAIT: Detail-oriented, prefers data over anecdotes"` |

Peer cards are **not** for transient information like current mood, recent conversation topics, or reasoning traces. Those belong in conclusions and summaries.

## How Peer Cards Are Created

Peer cards are populated through two paths:

**1. Automatic (via Dreaming)**

When [dreaming](https://honcho.dev/docs/v3/documentation/features/advanced/dreaming.md) runs, the deduction specialist checks the conclusions it reviews against the peer card, adds durable facts the card lacks, and removes entries that turn out wrong or have ended. This happens without any manual intervention--Honcho identifies facts like names, occupations, and preferences from conversation history and records them automatically.

**2. Manual (via SDK or API)**

You can set a peer card directly. This is useful for bootstrapping a peer with known information before any conversation has occurred, or for correcting facts that Honcho hasn't yet discovered.

```python Python theme={null}
from honcho import Honcho

honcho = Honcho()
peer = honcho.peer("user-123")

# Set the peer card
peer.set_card([
    "Name: Alice. Also known as 'Ali'.",
    "College student at MIT, studying computer science.",
    "PREFERENCE: Prefers casual tone.",
    "INSTRUCTION: Never mention her ex-boyfriend.",
])

# Retrieve the peer card
card = peer.get_card()
print(card)
# ["Name: Alice. Also known as 'Ali'.", "College student at MIT...", ...]
```

```typescript TypeScript theme={null}
import { Honcho } from "@honcho-ai/sdk";

const honcho = new Honcho({});
const peer = await honcho.peer("user-123");

// Set the peer card
await peer.setCard([
    "Name: Alice. Also known as 'Ali'.",
    "College student at MIT, studying computer science.",
    "PREFERENCE: Prefers casual tone.",
    "INSTRUCTION: Never mention her ex-boyfriend.",
]);

// Retrieve the peer card
const card = await peer.getCard();
console.log(card);
// ["Name: Alice. Also known as 'Ali'.", "College student at MIT...", ...]
```

## Directional Peer Cards

Peer cards follow the same observer-observed model as [representations](https://honcho.dev/docs/v3/documentation/features/advanced/directional-representations.md). When `observe_others` is enabled, a peer can have a **different** card for each peer it observes.

For example, if Alice and Bob are in a session together and Alice has `observe_others: true`, Alice will build her own peer card for Bob--separate from Honcho's peer card for Bob. You can read and write these directional cards using the `target` parameter.

```python Python theme={null}
alice = honcho.peer("alice")

# Get Alice's own peer card (Honcho's view of Alice)
alice_card = alice.get_card()

# Get Alice's card for Bob (Alice's view of Bob)
alice_bob_card = alice.get_card(target="bob")

# Set Alice's card for Bob
alice.set_card(
    ["Bob mentioned he's allergic to peanuts."],
    target="bob"
)
```

```typescript TypeScript theme={null}
const alice = await honcho.peer("alice");

// Get Alice's own peer card (Honcho's view of Alice)
const aliceCard = await alice.getCard();

// Get Alice's card for Bob (Alice's view of Bob)
const aliceBobCard = await alice.getCard({ target: "bob" });

// Set Alice's card for Bob
await alice.setCard(
    ["Bob mentioned he's allergic to peanuts."],
    { target: "bob" }
);
```

## Where Peer Cards Are Used

### In the Dialectic (Chat Endpoint)

When you call [`peer.chat()`](https://honcho.dev/docs/v3/documentation/features/chat), Honcho automatically injects the relevant peer cards into the system prompt. The dialectic agent sees both the observer's own card and the observed peer's card, giving it immediate grounding without needing to search memory.

### In Context Retrieval

The [`session.context()`](https://honcho.dev/docs/v3/documentation/features/get-context) method includes the peer card when you specify a `peer_target`:

```python Python theme={null}
context = session.context(
    tokens=2000,
    peer_target="user-123"
)

# Access the peer card alongside the representation
print(context.peer_card)            # List of peer card facts
print(context.peer_representation)  # Full representation text
```

```typescript TypeScript theme={null}
const context = await session.context({
    tokens: 2000,
    peerTarget: "user-123"
});

console.log(context.peerCard);            // Array of peer card facts
console.log(context.peerRepresentation);  // Full representation text
```

### During Dreaming

The [dreaming](https://honcho.dev/docs/v3/documentation/features/advanced/dreaming.md) process reads the current peer card before consolidation. During the deduction phase it edits the card one entry at a time: it adds new durable facts, and removes or replaces entries the conclusions show are wrong or have ended. A full card still takes changes: the dreamer removes the entries that matter least to make room.

## Limits

| Constraint | Value |
| - | - |
| Maximum facts per card | **40** |
| Data type | `list[str]` (each fact is a string) |

When dreaming edits a full card, an edit that would go past 40 facts is refused and the dreamer removes entries to make room. A dreamer rewrite of the whole card is truncated to the first 40 entries. Keep facts concise and deduplicated to stay within the limit.

> [!WARNING]
>
> If you manually set a peer card, it **replaces** the entire card--it does not merge with existing facts. Make sure to include all facts you want to keep when calling `set_card()`.

## Configuration

Peer card behavior is controlled through the [configuration hierarchy](https://honcho.dev/docs/v3/documentation/features/advanced/reasoning-configuration.md). You can independently toggle whether agents **use** existing peer cards and whether they **create/update** them.

```python Python theme={null}
# Disable peer card updates but still use existing cards during reasoning
session = honcho.session("my-session", config={
    "peer_card": {"create": False, "use": True}
})

# Disable peer cards entirely
session = honcho.session("no-cards", config={
    "peer_card": {"create": False, "use": False}
})
```

```typescript TypeScript theme={null}
// Disable peer card updates but still use existing cards during reasoning
const session = await honcho.session("my-session", {
    config: {
        peer_card: { create: false, use: true }
    }
});

// Disable peer cards entirely
const noCards = await honcho.session("no-cards", {
    config: {
        peer_card: { create: false, use: false }
    }
});
```

| Field | Type | Default | Description |
| - | - | - | - |
| `use` | `bool` | `true` | Whether agents read the peer card during reasoning and chat |
| `create` | `bool` | `true` | Whether agents can create or update peer cards |

Configuration can be set at the workspace, session, or message level. See [Reasoning Configuration](https://honcho.dev/docs/v3/documentation/features/advanced/reasoning-configuration.md) for the full hierarchy.

## Best Practices

1. **Bootstrap with known facts.** If you already know the user's name or preferences at signup, set the peer card immediately. This gives the agent grounding from the very first interaction instead of waiting for dreaming to discover it.

2. **Use structured prefixes.** Prefixing facts with `INSTRUCTION:`, `PREFERENCE:`, or `TRAIT:` makes it easier for the agent to distinguish categories and act on them appropriately.

3. **Keep facts atomic.** Each string should contain one fact. Avoid combining multiple pieces of information into a single entry--`"Name: Alice"` and `"Location: Portland"` are better than `"Alice lives in Portland and works at Acme"`.

4. **Let dreaming handle updates.** For most applications, you don't need to manually manage the peer card after bootstrapping. The dreaming process will discover and record new facts as conversations progress.

5. **Use `set_card` for corrections.** If the automatic system has recorded something incorrect, manually set the card with the corrected facts. Remember this replaces the entire card.

> [card] [Representations](https://honcho.dev/docs/v3/documentation/core-concepts/representation.md)
>
> Understand the full representation system that peer cards complement

> [card] [Dreaming](https://honcho.dev/docs/v3/documentation/features/advanced/dreaming.md)
>
> Learn how dreaming automatically populates peer cards

> [card] [Configuration](https://honcho.dev/docs/v3/documentation/features/advanced/reasoning-configuration.md)
>
> Configure peer card behavior at workspace, session, or message level

> [card] [Get Peer Card API](https://honcho.dev/docs/v3/api-reference/endpoint/peers/get-peer-card.md)
>
> API reference for retrieving peer cards


This documentation is built and hosted on [Mintlify](https://mintlify.com), a developer documentation platform.
