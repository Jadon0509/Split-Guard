# Split Guard

Catch train–test leakage and conflicting labels before evaluating a classifier.

**ML DATA QUALITY** · Vanilla JavaScript · Local processing · No dependencies

**[Launch interactive demo ↗](https://jadon0509.github.io/Split-Guard/)**

## Run offline

Download [index.html](index.html) using GitHub's Download raw file button and open it in a modern browser. The sample runs immediately. Edit the input and click **Run analysis**. **Reset sample** restores the example.

Each row uses split | group ID | label | text. Split must be train or test.

```text
train | u1 | billing | refund now
train | u2 | tech | login issue
test | u1 | tech | password reset
test | u3 | tech | Refund  now
test | u4 | billing | card declined
```

## Design and trade-offs

Two indexes track group IDs and normalized text across splits. Bars show the fraction of test rows affected. Normalization folds case, Unicode compatibility forms and whitespace. Semantic duplicates require additional review.

The pure function `analyze(input)` returns a headline, an interpretation and a list of labelled results. The UI renders user values with text nodes. Data stays in memory in this tab. Use synthetic examples for evaluation.

## Verify

Click **Run self-tests**. The following cases are embedded in the page.

| Input | Expected headline |
| --- | --- |
| train&#124;1&#124;a&#124;Hi<br>test&#124;2&#124;a&#124;HI | 1 flagged |
| train&#124;1&#124;a&#124;Hi<br>test&#124;2&#124;b&#124;bye | 0 flagged |
| train&#124;1&#124;a&#124;Hi | Input rejected |

[Harshit Singh Jadon](https://www.linkedin.com/in/jadon-harshit-singh) · [Portfolio](https://jadon0509.github.io/)
