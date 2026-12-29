# Put people's answers in the map

A map of a company is ready, and people answered its questions. Put the answers
in the map. The words of a person are a source like a file is, and like a file
they can be wrong.

## What to do with each answer

1. **Hold it against the sources first.** A person says what they believe. When
   a run or a file shows something else, the map keeps what happened, and the
   answer becomes one side of a mismatch. Do not choose the person because they
   are the owner, and do not drop their words. Say it to them kindly, with the
   words that you found.
2. **Two people who say different things** about the same work are a mismatch
   too. When each thinks that the other does it, nobody does: say so.
3. **Then change the map:** the status, the steps, who does a step, or a
   mismatch that is now settled. Only what the answer says. An answer is no
   reason to change something else.
4. **Everybody at the company reads the map.** Say what happens and what has to
   change, by role: "the alarm goes to an old number". Do not say who forgot it
   or who was wrong. Names stay in `answers.json`.
5. **Work that nobody does** is no workflow. Write it as a mismatch, or leave
   the gap in words. Do not invent a step for it.
6. **"I do not know"** changes nothing. The question stays and gets
   `"doNotKnow": ["Name"]`, so that nobody asks the same person again. It is no
   entry in `answers.json`.

**No private details of people from outside.** When an answer holds the name,
birth date, number, address or health of a customer or a patient, leave it out
of the words and put "…" there.

## What to write, in `map/`

**`answers.json`**, one entry for each answer that says something:

```json
[
  {
    "id": "who-sells-a-bike",
    "ask": "the words of the question, or of the mismatch",
    "by": "Name", "on": "2026-12-29",
    "words": "their exact words",
    "changed": "One sentence: what this changed on the map, or has to change in the company."
  }
]
```

With two people for one question, put the name behind the id:
`late-invoices-priya`. An answer about a mismatch gets an id in words, such as
`free-returns`. When they chose one of the choices, that choice is their words.

**`dna/` and `map.json`**, changed. A step, a status or a side of a mismatch
that comes from an answer names it as a source: `answers:who-sells-a-bike`.

**A mismatch that is settled** stays in the list, and gets this. `right` is `a`,
`b` or `neither`:

```json
{ "settled": { "right": "a", "todo": "What somebody has to change now.", "from": ["answers:free-returns"] } }
```

Its `happens` and `keep` still say which side the company does today and which
side should stand.

**`questions.json`** holds only the questions that are still open. An answer can
raise a new one. Ask it only when it changes the map.

**A page, a guide or code that is now wrong** is a `todo` for its owner. Do not
edit it, unless the person asks you to.

## Before you finish

```bash
npx -y @dna-codes/cli@latest map check <folder>
npx -y @dna-codes/cli@latest map draw <folder>
```

Then say in a few lines which answers you did not simply believe and why, what
changed, and what is still open.
