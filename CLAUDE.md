# dotfiles

Martin's macOS terminal workspace: Ghostty + tmux tabs, with small Python curses programs in `bin/` for the panes. `README.md` is the user manual and explains how everything fits together; keep it up to date with every change.

Build mode: Claude builds it all; the owner uses it and learns from it afterward.

## Learning guide (`docs/learning-guide.md`)
The owner is a programming student and wants to learn from this code even though Claude writes most of it. Create `docs/learning-guide.md` when the first real code is written, and update it in the same change every time a feature, technology, or way of doing things is added or changed. It should never describe code that no longer exists.

Write it so a beginner can follow it: plain language, short sections, every technical term explained the first time it appears, and concrete examples taken from this project's code instead of abstract ones. Always explain *why*, not just *what*.

It covers:
1. **Big picture:** what the app does and how it works overall, in a few plain sentences.
2. **Tech used:** for each technology, library, or service: what it is in one sentence, what it does in this app, why it was chosen, which alternatives exist, and why they weren't picked.
3. **How the pieces connect:** a simple diagram (Mermaid or ASCII) of the parts (frontend, backend, database, APIs and so on) and how data moves between them, followed by a short explanation.
4. **Step by step:** for each main action (for example "user signs up" or "user saves a workout"), the numbered steps that happen from the click to the screen updating, naming the file and function where each step happens.
5. **Key decisions:** design choices and patterns (for example how data is stored, how errors are handled, how auth works): what was done, the alternatives, and why this one won.
6. **File map:** what each important folder and file is for.
7. **Glossary:** the terms used, each explained in one simple line.
