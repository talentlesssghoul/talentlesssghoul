[![talentlesssghoul at Talentless Studio. One order, two tickets. Try the offline demo.](ticket-counter.svg)](https://github.com/talentlesssghoul/talentless-council#try-it-offline)

I build games and developer tools at [Talentless Studio](https://github.com/Talentless-Studio) in Kazakhstan. I like bugs you can reproduce in a minute.

[Қазақша](https://github.com/talentlesssghoul/talentlesssghoul/blob/main/README.kk.md) · [Русский](https://github.com/talentlesssghoul/talentlesssghoul/blob/main/README.ru.md) · [Work with the studio](https://talentless.studio/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=en)

### How much Kazakh fits in 128 tokens?

I checked 488 passages. **52 fit** with Qwen3.5-4B and **353 fit** with ISSAI’s optimized tokenizer. On the English versions the two tied at 407.

[**Try the offline comparison**](https://github.com/talentlesssghoul/kazakh-llm-lab/releases/latest/download/compare.html) · [Kazakh LLM Lab](https://github.com/talentlesssghoul/kazakh-llm-lab) · [Test your own model on 300 questions](https://github.com/talentlesssghoul/kazakh-llm-lab/blob/main/METHODS.md#score-your-own-answers)

[One Letter Changes the Route. One Colon Changes the Ranking.](https://talentless.studio/en/research/kazakh-direction/) · [Try the demo](https://huggingface.co/spaces/talentlesssghoul/kazakh-direction) · [Code and data](https://github.com/talentlesssghoul/kazakh-direction)

### One order, two soups

The kitchen printed ticket 042. The reply never reached the app. Three reviewers considered a retry, and the final decision cited every proposal. So why did ticket 043 print?

[**Try the offline Council demo**](https://github.com/talentlesssghoul/talentless-council#try-it-offline) · [Read the experiment](https://github.com/talentlesssghoul/talentless-council/blob/main/lost-reply.md)

### More things to try

- **[locqa](https://github.com/talentlesssghoul/locqa)** · Drop two braces and the game calls everyone “name”. [Run three Flutter ARB checks](https://github.com/talentlesssghoul/locqa/tree/main/examples/greeting) and see why a green build can still ship the bug. [Try the case where only guests lose their name](https://github.com/talentlesssghoul/locqa#a-missing-name-in-just-one-branch).
- **[Browser](https://github.com/Talentless-Studio/talentless-browser#try-both-swaps)** · The same two rows swap places in two different ways. Does the saved button still fix the right bug? [See why text alone can fool you](https://github.com/Talentless-Studio/talentless-control#a-rename-and-a-replacement-look-identical) in Python.
- **[Talentless Defence](https://github.com/talentlesssghoul/talentless-defence)** · Two clients get 20 denials each. [Change the timing](https://talentlesssghoul.github.io/talentless-defence/en/score.html) and compare the scores on synthetic data.
- **[Pult](https://github.com/Talentless-Studio/pult)** · An impulse arrives at sample 479. [Find out why sample 499 goes missing](https://github.com/Talentless-Studio/pult#does-buffer-size-change-the-result) when a host resets its limiter between blocks.

### Fixes sent upstream

A QR code could stop rendering when its accessibility labels were read-only. [My patch for qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator/pull/137) keeps the labels intact in both JavaScript builds.

I sent three fixes to NIH-plug with regression tests. A VST3 plugin could [stay in render mode](https://github.com/robbert-vdh/nih-plug/pull/291) after playback resumed. CLAP [reported latency too early](https://github.com/robbert-vdh/nih-plug/pull/292). Soft Vacuum displayed “4x” and [couldn’t read it back](https://github.com/robbert-vdh/nih-plug/pull/293).

In Freefall I [reproduced a click that looked unsuccessful](https://github.com/walidboulanouar/freefall/issues/3394) even though the result had changed behind another window. [I suggested a regression test](https://github.com/walidboulanouar/freefall/pull/3409#issuecomment-8113810946) for an unrelated notification disappearing during the click.

Have a translation that slipped through your checks? [Send an invented example](https://github.com/talentlesssghoul/locqa/issues) with the two strings and the outcome you expected.
