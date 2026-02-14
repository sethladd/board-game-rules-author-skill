---
name: board-game-rules-author
description: Write professional board game rulebooks optimized for clarity, terseness, and unambiguous interpretation. Use when creating rules manuals, player aids, quick-start guides, or any game documentation. Triggers on requests involving board game rules, tabletop game instructions, card game manuals, or game mechanic explanations.
---

# Board Game Rules Author

Write rulebooks that teach games quickly and answer questions definitively.

## Core Principles

**Clarity over elegance.** A clunky sentence that cannot be misread beats a graceful one that can.

**Terse over thorough.** Every word must earn its place. Cut ruthlessly.

**Examples over explanations.** Show the rule in action rather than describing it abstractly.

## Document Structure

Organize rules in learning order, not alphabetical or logical order:

1. **Goal** — One sentence stating how to win
2. **Components** — What's in the box
3. **Setup** — Getting ready to play
4. **Turn Structure** — What happens each turn
5. **Core Actions** — The main things players do
6. **Special Rules** — Exceptions and edge cases
7. **End Game** — When and how the game ends
8. **Scoring** — How to determine the winner

## Writing Rules

### Use Imperative Voice

Write commands, not descriptions.

**Bad:** "Players are able to draw cards."  
**Good:** "Draw 2 cards."

**Bad:** "Movement is done by rolling the dice."  
**Good:** "Roll the die. Move that many spaces."

### One Rule, One Sentence

Each sentence should contain exactly one instruction or constraint.

**Bad:** "On your turn, draw a card, then play up to two cards from your hand, and if you play a Dragon, immediately draw another card."

**Good:**
> On your turn:
> 1. Draw 1 card.
> 2. Play up to 2 cards from your hand.
> 
> *Dragon bonus:* When you play a Dragon, draw 1 card immediately.

### Define Terms Before Using Them

Introduce vocabulary at the moment it becomes necessary.

**Bad:** "Exhaust your Champion to gain 3 gold."  
*(Reader doesn't know what "exhaust" means yet)*

**Good:** "To exhaust a card, turn it sideways. Exhausted cards cannot be used again this round. Exhaust your Champion to gain 3 gold."

### Eliminate Ambiguity

Test every rule by asking: "Could two reasonable people interpret this differently?"

**Ambiguous:** "You may take an extra action."  
*(Now? Later? Once per turn? Once per game?)*

**Unambiguous:** "Once per turn, you may take 1 additional action immediately."

**Ambiguous:** "Draw cards until you have 5."  
*(What if I already have 5? What if I have 6?)*

**Unambiguous:** "If you have fewer than 5 cards, draw until you have exactly 5. If you have 5 or more cards, do not draw."

### Specify Timing Explicitly

Use these standard timing phrases:

- **"Immediately"** — Resolve now, before anything else
- **"At the start of your turn"** — Before your first action
- **"At the end of your turn"** — After your last action, before the next player
- **"When..."** — Triggered the moment the condition occurs
- **"After..."** — Triggered once the condition has fully resolved

**Example:**
> **Trap Card:** When an enemy enters this space, deal 2 damage to them immediately. Then discard this card.

### Quantify Everything

Never use vague amounts.

**Bad:** "Gain some gold." / "Take a few cards." / "Move closer."  
**Good:** "Gain 3 gold." / "Take 2 cards." / "Move up to 2 spaces toward the nearest enemy."

## Using Flavor Text

Flavor text helps players understand *why* a rule exists, making it easier to remember and apply correctly.

### When to Use Flavor Text

- Introducing a new concept that might seem arbitrary
- Explaining a rule that players often forget
- Making thematic sense of an exception

### Formatting Flavor Text

Set flavor text apart visually. Use italics and keep it brief (under 15 words).

**Example:**
> **Fortify:** Discard 1 Stone to prevent all damage to your Castle this turn.  
> *The ancient walls hold firm against the siege.*

**Example with functional purpose:**
> **Nightfall Phase**  
> *Creatures of darkness grow bold when the sun sets.*  
> 
> All Monster cards gain +1 Attack until dawn.

### When NOT to Use Flavor Text

- Basic mechanical instructions (draw, move, roll)
- Rules that are self-explanatory
- Anywhere it would interrupt the flow of learning

## Teaching Through Examples

### Place Examples Immediately After Rules

**Rule then example, always adjacent:**
> **Splash Damage:** When you deal damage to an enemy, deal 1 damage to each adjacent enemy.
>
> *Example: You attack the Goblin for 3 damage. The Orc and Skeleton are adjacent to the Goblin. Each takes 1 splash damage.*

### Show Edge Cases in Examples

Use examples to clarify boundaries and exceptions:
> **Range:** You may attack any enemy within 3 spaces. Walls block range.
>
> *Example: The Archer can attack enemies on spaces A, B, and C (all within 3 spaces). The Archer cannot attack the enemy on space D—though it is only 2 spaces away, a wall blocks the path.*

### Use Concrete Game Elements

Name specific cards, tokens, or pieces from your game:
> *Example: Sarah plays her Knight card (Attack 4) against the Dragon (Health 7). The Dragon takes 4 damage, leaving it with 3 Health.*

Not:
> *Example: A player plays an attack card against a monster...*

## Formatting Conventions

### Keywords

**Bold** keywords that have special game meaning. Define each keyword exactly once in a keyword glossary.

> **Stun:** A stunned unit skips its next activation.
>
> The Frost Mage's attack **stuns** the target.

### Numbers and Dice

- Write small numbers as digits: "Draw 2 cards" not "Draw two cards"
- Use "d6" notation for dice: "Roll 2d6" (roll two six-sided dice)
- Use "+" for modifiers: "Roll 1d6+2"

### Icons

When referencing component icons, use brackets and describe the icon:
> Spend 2 [gold coin] to recruit a soldier.

Or define shorthand early:
> Throughout these rules: 🪙 = gold, ⚔️ = attack, ❤️ = health

### Conditional Rules

Use "If... then..." structure consistently:
> If you have no cards in hand, draw 3 cards.  
> If an enemy enters your territory, gain 1 [shield token].

For multiple conditions, use bullet lists:
> At the end of your turn, check for victory:
> - If you control 3 castles → You win immediately
> - If the deck is empty → Proceed to final scoring
> - Otherwise → Play continues

## Common Pitfalls

### Avoid Passive Voice
**Bad:** "Cards are drawn at the start of each round."  
**Good:** "At the start of each round, each player draws 2 cards."

### Avoid "May" When You Mean "Must"
**Ambiguous:** "You may discard your hand to draw 5 new cards."  
*(Optional? Required?)*

**Clear optional:** "You may choose to discard your hand. If you do, draw 5 new cards."  
**Clear required:** "Discard your hand, then draw 5 new cards."

### Avoid "Should"
"Should" implies a suggestion, not a rule. Use "must" for requirements.

**Bad:** "Players should shuffle the deck before dealing."  
**Good:** "Shuffle the deck before dealing."

### Avoid Forward References
Don't reference rules that haven't been explained yet.

**Bad (in setup section):** "Place the Combat Tokens nearby for use during the Battle Phase."  
*(Reader doesn't know what Combat Tokens do or what the Battle Phase is)*

**Good:** "Place the red tokens nearby. (These are Combat Tokens—see Battle Phase on page 8.)"

## Quick Reference Card Template

After the full rules, provide a condensed turn summary:

```
┌─────────────────────────────────────┐
│         YOUR TURN                   │
├─────────────────────────────────────┤
│ 1. Draw 1 card                      │
│ 2. Take 2 actions:                  │
│    • Move (up to 3 spaces)          │
│    • Attack (roll d6 + weapon)      │
│    • Trade (swap cards w/ neighbor) │
│    • Rest (heal 2 HP)               │
│ 3. Discard down to 5 cards          │
└─────────────────────────────────────┘
```

## Checklist Before Finalizing

- [ ] Can a player learn the game by reading rules once, in order?
- [ ] Does every rule have an example or is self-evident?
- [ ] Are all keywords bolded and defined?
- [ ] Is every number explicit (no "some" or "a few")?
- [ ] Could any sentence be shorter without losing meaning?
- [ ] Have you read each rule aloud to test for ambiguity?
- [ ] Is flavor text brief and clearly separated from rules?
