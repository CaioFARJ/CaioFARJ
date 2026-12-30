# What can two questions tell us about a vote?

I studied computer engineering and international relations. I’m interested in computational social choice, particularly in how we elicit preferences when a survey has room for only a few questions.

## [PreferenceLab](https://github.com/CaioFARJ/PreferenceLab) · Python

Suppose everyone ranks a proposal second out of three. In another electorate, half rank it first and half rank it last. The average rank is identical. **Can we detect the disagreement by asking each voter about just two pairs?**

PreferenceLab compares uniform and adaptive sampling on synthetic ballots. With a 5% minority and 32,000 voter draws, both strategies found the three most popular proposals in all 50 runs. For the three most divisive proposals, the counts fell to 19 and 10. The uncertainty intervals left that second ranking unresolved in every run.

My next question is how much of the difference comes from small voter groups and how much comes from close scores at the cutoff.

[Explore the notebook](https://github.com/CaioFARJ/PreferenceLab/blob/main/analysis.ipynb) · [Read the methods and limitations](https://github.com/CaioFARJ/PreferenceLab/blob/main/docs/study.md)

## [EscapeKind](https://github.com/CaioFARJ/escapekind) · Java and JavaScript

For my computer engineering capstone, I built an escape room about bystanders and bullying. Playtesters wanted more ways to help. I introduced a witness whose willingness to speak up depends on the player’s earlier choices.

The puzzle tests now exercise 8,192 evidence selections through the game engine. The English edition includes a fully offline version.

[Try two paths through the story](https://github.com/CaioFARJ/escapekind/blob/master/docs/demo.md) · [Inspect the tests](https://github.com/CaioFARJ/escapekind/blob/master/src/test/js/puzzle.test.js)

## [VaultGuard](https://github.com/CaioFARJ/VaultGuard) · Python and Linux

I built a tool to back up Obsidian notes and tested what happens when reading back a new upload fails. Can I still recover the previous copy?

In five simulated interruptions, the previous copy remained recoverable. Each failed attempt also left an extra upload to clean up. The experiment records both outcomes.

[Run the recovery demo](https://github.com/CaioFARJ/VaultGuard#try-the-demo) · [Review the measurements](https://github.com/CaioFARJ/VaultGuard/blob/v1.0.0/docs/experiments.md)

---

I use AI coding tools for implementation, testing and documentation. Each project links to the code and checks behind the results.
