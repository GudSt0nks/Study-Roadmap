# Review: "Dos and Don'ts of Machine Learning in Computer Security" (Arp et al., USENIX Security 2022)

Feedback on your write-up. Your file was not changed. Each point quotes your text, says what is off, gives another way to think about it, and a small example.

Overall: the structure follows the paper's 10 pitfalls well, and most sections capture the core idea. Three points are clearly wrong (1-3), a few are imprecise (4-7), and one part of the paper isn't covered yet (8).

---

## Clear mistakes

### 1. Inappropriate Performance Measures (P7): recall direction is reversed
> "we want all of the attacks to be caught, meaning the recall should be minimum, while maximizing the precision"

Recall = caught attacks / all attacks. "Catch all attacks" means recall should be **maximized**, not minimized. Also "Some minimize accuracy" should be "maximize".

Another way to think about it: recall answers "of the real attacks, how many did I catch?"; precision answers "of my alarms, how many were real?". You usually can't max both, so you pick an operating point that fits the use case (e.g. an analyst who can triage 50 alerts a day).

Example: 100 real attacks. A detector raises exactly 1 alarm, and it is correct. Precision = 100%, recall = 1%. That is what "minimize recall, maximize precision" produces: a detector that almost never fires.

### 2. Base Rate Fallacy (P8): AUC is not the fix, and the main mechanism is missing
> "for benchmarking we have to look for other metrics like precision, recall, AUC and others"

Your accuracy example is good, but the paper's point goes further: with heavy class imbalance, even metrics that look "safe" (TPR/FPR, ROC curves, ROC-AUC) mislead, because they ignore how many benign events there are. The paper recommends precision-recall views (and reporting at realistic base rates) for exactly this reason.

Another way to think about it: a small false-positive *rate* times a huge number of benign events is a huge number of false alarms.

Example: 1,000,000 network events, 10 of them attacks. Detector: 100% recall, 1% FPR (looks excellent, ROC-AUC near 1). False alarms = 1% of 999,990 ≈ 10,000. True alarms = 10. Precision ≈ 10 / 10,010 ≈ 0.1%. 999 of every 1,000 alerts are noise.

### 3. Temporal Snooping (P3): not only for models that "depend on previous data"
> "When the model depends on the previous data fed to it, it is essential to split the dataset by time"

The time split matters for **any** model when the data itself changes over time (malware families, attack tools, benign software all evolve), not only for sequential/stateful models. A plain random-forest on static PE features is affected just as much.

Another way to think about it: at deployment you only ever have the past. If your training set contains samples from after your test samples, the model has seen "the future".

Example: dataset of malware from 2018-2022. A random 80/20 split puts 2022 variants of family X in training and 2019 variants of X in test. The model scores ~99%. A proper split (train 2018-2020, test 2021-2022) can drop sharply, because new families in 2021-2022 were never seen. TESSERACT (#3 on your list) measures exactly this.

---

## Imprecise (worth tightening)

### 4. Biased Parameter Selection (P5): "test set variance" and what counts as a parameter
> "change the hyperparameters or the training set depending on the test set variance"

It is the test set *performance* (any result on it), not its variance. Also, "parameters" includes things people forget: the **detection threshold**, feature selection, the choice of model. Example: picking the threshold from the test ROC curve so FPR = 0.1% is P5, even if no hyperparameter was touched.

### 5. Label Inaccuracy (P2): what "label shift" means here
> "Some old data also can be used in the recent attacks which has to change the models predictions over time. That provides a label shift bias."

The paper's point is that the **labels themselves change over time**: e.g. an AV-based label for a fresh sample may flip weeks later as vendors update verdicts. The recommendation is to let labels stabilize (wait) before using them. Example: a sample flagged by 0/60 engines on day 1 (labelled benign) is flagged by 25/60 a month later. If you labelled on day 1, it is a malicious sample in your benign class.

Also, on "not delete them": the paper's specific warning is that samples with uncertain labels must not be removed **from the test data**, because that makes the test set easier than reality (a form of P1/P3). Cleaning noise in the *training* data is one of the recommended mitigations.

### 6. Sampling Bias (P1): "combining different sources ... should be avoided"
This is broader than the paper. The warning is about mixing **incompatible** sources, especially when the source correlates with the label. Example: all malware from VirusShare, all benign from Google Play. The model can learn "which store is this from?" (e.g. compiler, SDK version, signing) instead of "is this malicious?". Combining sources is fine and often necessary if each class is drawn from comparable sources.

### 7. Inappropriate Threat Model (P10): "tested on all variety of attacks"
Testing against all attacks is impossible. The paper's ask is to **state an explicit threat model** (what the attacker knows and can change) and evaluate adaptive attacks inside it, including attacks on the ML pipeline itself (evasion, poisoning, backdoors, attacks on preprocessing). Your Kerckhoffs-style line ("everything is known except the key") is the right spirit; naming it makes the point sharper. Also "zero-day" rather than "first day" in P1.

Small one in the Findings: "All of them agree that at least one pitfall is present in their paper." Double-check this against the author-survey part; I'm not certain the paper says *all* responding authors agreed, so verify the exact wording rather than taking my word for it.

---

## Not covered yet

### 8. Impact analysis (the four case studies)
The paper's second half shows how much the pitfalls change results in four settings: mobile malware detection (sampling bias from mixed sources), vulnerability discovery (spurious correlations in a deep-learning detector), source-code authorship attribution (spurious correlations), and network intrusion detection (lab-only evaluation and an inappropriate baseline, where a very simple method competes with a deep model). This is the strongest evidence in the paper; a short paragraph per case would make the write-up complete.

---

## Understanding questions (no answers; ask if you want them)

1. You build a malware detector and get 98% accuracy with a random train/test split. Name three different pitfalls that could each explain the number on their own, and for each, one experiment that would expose it.
2. Is an IP address range always a spurious feature? Describe a learning objective where it is spurious and one where it is a legitimate signal. What does that tell you about how "spurious" should be defined?
3. Sampling bias and spurious correlations often appear together. Explain how one can cause the other, and why removing the spurious feature does not fix the underlying problem.
4. Why might ROC-AUC rank two detectors one way while precision-recall ranks them the other way, in an IDS with 1 attack per 100,000 events? Which one should you trust for deployment, and why?
5. Lab-only evaluation and an inappropriate threat model both "overestimate the system". What is the difference between them: what does each assume that reality breaks?
6. Some pitfalls the surveyed authors called "easy to avoid" (P5, P7, P8) and others "hard" (P1, P9, P10). What property separates the two groups?
7. You must evaluate a new deep-learning vulnerability detector. Design a minimal evaluation plan (data, split, baseline, metric, threat model) that avoids as many of the ten pitfalls as you can, and say which one you cannot fully avoid and why.

---

## Follow-up after your comments

**Point 5 (label shift):** You meant that an artifact later found in recent attacks should change its label. That idea is correct and matches the paper (labels go stale as knowledge changes). Two refinements: call it label drift / label noise over time, since "label shift" in ML usually means class priors P(y) changing; and record when each label was assigned, because relabeling with future knowledge before a random split leaks the future into training (P3).

**Point 7 (threat model):** You meant "all attacks we can expect attackers to use". Closer to the paper. Make "expected" explicit as a threat model (attacker knowledge, capabilities, goal) and include an adaptive attacker who knows your detector. Example: 99% on real malware samples, but an attacker who knows the features adds benign imports/strings without changing behaviour and detection drops sharply.

---

## Second review (updated write-up, 2 Dec)

**Fixed since the first review:** recall direction (P7), AUC removed from P8, temporal split now applies to any model, "test set performance" and the threshold example in P5, "incompatible sources" in P1, "zero-day", threat model scoped to attacks you can implement, and the author-survey wording. All of these now read correctly.

**Still open from round 1**
- P7: "Some minimize accuracy" should be "maximize". The last two sentences (millisecond / complexity) still mix two things: latency is a deployment *constraint*, not a replacement for a detection metric. You measure both: e.g. "recall at 0.1% FPR, under 1 ms per sample".
- P8 (optional, not wrong now): the core mechanism is still missing. Low FPR × a huge number of benign events = many false alarms (1% FPR on 1M benign events = 10,000 false alarms vs 10 real attacks).

**New "4 Settings" section**
- *Mobile malware:* your explanation of the recall drop is right. Name **P1** explicitly as the root cause: the mismatch in which markets each class came from is the sampling bias, and the spurious correlation (P4) comes from it.
- *Vulnerability discovery:* good. The truncation point is a labelling problem; name it as **P2 (label inaccuracy)**. Example: a snippet cut before the `memcpy` that overflows still carries the "vulnerable" label, but nothing in it is vulnerable.
- *Authorship attribution:* good. Say which pitfalls: **P1** (competition code with templates, not representative of real-world code) leading to **P4** (the model learns the template).
- *Network intrusion detection:* "the Appropriate Baseline pitfall" should be "**Inappropriate** Baseline". Also, "synthetic" is a bit loose: the key issue is that the traffic was recorded in a controlled lab setting (P9), so it is very regular, and a very simple detector competes with the deep model (P6). Stating that concrete result would make the section much stronger.
