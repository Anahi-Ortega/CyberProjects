# Overheard at Breakfast

## Briefing
The breakfast terrace is loud this morning, clinking cutlery, espresso machines, the usual chatter. One guest couldn't help but linger at a nearby table, seeing more of a conversation than they were meant to.

When the table's occupant stepped away for a refill, they seized the moment and grabbed a screenshot before it could disappear. Somewhere in that conversation is enough to track down an account nobody was supposed to find.
### Goals
- Analyze the provided conversation for identifying details
- Extract the relevant clues
- Locate the hidden account
- Submit the flag

### Clues Provided

**@0xMia** · posted 40 min after room unlock
> "the breakfast crowd really said the quiet part out loud this morning 😭 y'all need to actually READ what they said, not just skim it #HackerHolidays"

[Conversation Image](./images/6f01793c-overheardatbreakfast/conversation.png)

## Walkthrough
> [!NOTE] The YouTube Video was utilized for this walkthrough



```
echo -n "lambobytelotushotel@gmail.com" | md5sum
```

``VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9``

```
echo "VEhNe1MzY3JlVF9QcjBmaWwzX0g0c19iMzNuX0lkZW50MWZpM2R9" | base64 -d
```

**Flag:**THM{S3creT_Pr0fil3_H4s_b33n_Ident1fi3d}

## Lessons Learned
Learning more about THM as well as identifying specific hash tells. 