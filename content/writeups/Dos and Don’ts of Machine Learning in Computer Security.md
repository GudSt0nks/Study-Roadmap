There are many pitfalls of training machine learning models for the Cybersecurity field. These models are intrusion detection, malware analysis, vulnerability discovery, and binary code analysis. These pitfalls come from the wrong assumptions and specificality of the Cybersecurity use case (insufficiency of true data, poor attacker model).

---
# Data Collection and Labeling
## Sampling Bias

We can't get the true data distribution, which force us to use finite collected data which can be imperfect and insufficient. That introduce representation imbalance and also incorrect assumptions made by the model. We can never predict what will be the next zero-day attack, so it will never appear in the training data for the supervised learning. Yet we still can construct a good enough data that will represent data for a specific security problem.

Due to the difficulty of data collection we have to be cautious when choosing the representation data so it does represent the most of the distribution with least imbalances. There are some strategies to generalize better for a given problem like Extension With Synthetic Data and Transfer Learning. Combining incompatible sources on the other hand should be avoided.

## Label Inaccuracy

Sometimes the labels in the data are incorrect, inaccurate, or unstable. That makes the model make incorrect predictions. We have to be cautious of the inaccuracy and noise in the data. In some cybersecurity implications like detecting network attacks or malware are not available. What is considered dangerous by some sources, can be benign and vice versa. That makes a problem that we have to teach the model to what we may not even know the answer yet. Some old data also can be used in the recent attacks, changing the label, which has to change the models predictions over time. That provides a label noise bias.

When possible the labels have to be perfectly correct and up to date. But it is not always the case. There are some ways to partially mitigate the noise and bias: use of robust model and regulations, reconstruct the noise model, and/or clean the noised labels (Not delete them, they provide the useful variance and when absent produce Sampling Bias and Data Snooping).

# System Design and Learning

## Data Snooping

Sometimes the data that we collect and feed to the model is not always available in actual use. 
### Test Snooping
Changing the model using test set. The test set should never be used to change the model. The sole purpose of test set is to get a final check of fitting performance.

To mitigate it split the dataset early in the process and never touch the test sets until the last evaluation. And even that final evaluation is only used to benchmark the model, not to change it later. 

### Temporal Snooping
The temporal snooping occurs when a chronological data is mixed by time. When a prediction for an older data is affected by a recent data.

It is always essential to split the dataset by time and never mix it. In real world we can't see future.

### Selective Snooping
We should not delete or update an initial dataset based on information of the dataset as whole. When the model is utilized, it does not see the future data, so it can't update current data with the statistics as whole.

Should never use overall statistics of the dataset to change the dataset.

### Difficulties
The data snooping is not easy to identify in the start. The models are very lazy and will learn the easiest ways to classify. So if we give it how the malware appears to be it will learn it. But malware mutate over time. The appearance does not provide generalization. The model should generalize how the malware behave in the core. We should not feed the model with an information that is not available during actual use, the model will use it to cheat.

There are others types of snooping that are challenging to address.

## Spurious Correlations

Some data may be highly correlated while having different reason to appear so. For example the IP address range. That can't give a proper reason for classification, but it may be highly correlated. That may come from the sampling bias, but can't be certainly identified without applying explanation techniques. This pitfall may lead to overestimation of the models' capabilities.

The learned generalization should satisfy the learning objective. The problem is that the machine learning is a black box algorithm and mostly unexplainable. But there are some ways to identify what the model actually looking for in the data.

## Biased Parameter Selection

This is another type of Data Snooping. It happens when we change the hyperparameters or the training set depending on the test set performance. That may introduce poor generalization, which lead to overestimation of the model's performance. A very usual mistake is to change the threshold because of the test results.

Once again, do not use the test set for anything but the final testing. If hyperparameters are needed to be changed, it is better to introduce the validation set, which performance may be used to change the hyperparameters. That already enough to mitigate the Biased Parameter Selection.


# Performance Evaluation
## Inappropriate Baseline 

There is a need to show how much the model is better than the existing solutions. The new model is rarely is better in everything, so whatever the characteristic improved should be shown, as well as the performance and technical costs of the new solution. Also a good baseline could be a simpler model that does not overfit, generalizes well and does not cost much in performance. Sometimes the traditional methods are far better for less cost.

## Inappropriate Performance Measures

For different problems different benchmarks are needed. Some maximize accuracy, some ROC area, Recall, Precision. That fully depends on the problem. Usually, when we classify a malicious activity, we want all of the attacks to be caught, meaning the recall should be maximum. But different problems still may need different properties, some may be even be very specific to the problem.
So we should not score for truth if a decision has to be made within a millisecond. May be it is better to look for a complexity instead?

## Base Rate Fallacy

Classifying everything as not malicious may give a really high accuracy if the most of the data set is not malicious. In real world we do not get attacks every single second, so if we just say that there is no attack we will be right most of the time. That is a fallacy that makes us think that high accuracy model scores good. Even one undetected attack can be fatal, so even the high accuracy won't mean anything. That is why for benchmarking we have to look for other metrics like precision, recall, and others to give a metric that does show the real performance.

# Deployment and Operation

## Lab-Only Evaluation

The lab can't provide the real world data. Ideally the system should be used in real scenarios and evaluated properly. The lab can't predict all possible ways to attack the model and can't provide all ways to breach the system. A lab-only evaluated system tends to overestimate the capabilities. If a real world settings are unavailable, the lab should approximate the real world conditions as much as possible.
It is actually a very hard problem that needs time.

## Inappropriate Threat Model

The model should be tested on all variety of attacks that you are able to implement. If not tested it opens a possibility for an attacker. The model will be working in a hostile environment and that can't be avoided. The best we can do is to prepare for all possibilities that we know about.
But we do have an advantage. When we propose a system, it has its own weak spots that we can target first, before an attacker does. By finding them and mitigating we decrease chances of a intrusion. So even if everything about the system is known except the key, it still should remain safe.
Also we should not forget that learning-based models may also have their own weaknesses that are related to the algorithm like feature injections.

---
# Findings

The Sample Bias (P1) and the Data Snooping (P3) are the largest problems, followed by the Inappropriate Threat Model (P10), Lab-Only Evaluation (P9), and Inappropriate Performance Measures (P7). Every of the 30 papers are affected by at least one pitfall which show how hard the problems are. The data collection is by far one of the most difficult and uncertain processes as the true data distribution is not possible to be represented perfectly.

There are many papers that do not show the process of the learning in details that leave us wonder whether the pitfalls related to features and data split exist in there. It also does not allow us to reproduce the experiments.

The authors collected responses from the papers' authors. All of the answered authors agree that at least one pitfall is present in their paper. Most say that their paper contains Lab-Only Evaluation, Base Rate Fallacy, Inappropriate Performance Measures, and Sampling Bias. Yet they agree that Inappropriate Performance Measures, Biased Parameter Selection, and Base Rate Fallacy can be easily avoided. in practice, while other pitfalls require more effort.

# 4 Settings

## Mobile Malware Detection

The first setting shows how different data sources are collected and combined together. Using them the authors have identified pitfalls such as Spurious Correlation. The Chinese market applications have the most chance of getting a malware application and that is why an app from there has more correlation with malware from the start. Using malwares from different collections the author identified that by changing Chinese market malwares with Google Play's malware have made the Recall to fall because it is likely that the fact the malware were from the Chinese market helped to identify more malwares in the first case. Also the Performance Measurement is crucial because all of the metrics have changed in different ratios. It really depends on the problem which measure is more appropriate for it. The correlation here comes from the sample bias specifically.

## Vulnerability Discovery

The dataset the authors collected contains some artifacts that occur only in one class, which instantly leads to the Spurious Correlation. Also on the same tests, a more complex model VulDeePecker uses only the simple artifacts for the classification, which can be done with a simple linear model more effectively, which leads to Inappropriate Baseline (The baseline outperforms the complex model in some cases). Also the step of truncating makes it impossible to make a good label for a snippet as it may or may not contain the information sufficient to identify buffer overflow, which lead to the label inaccuracy (can't identify it).

## Source Code Author Attribution

The codes that were collected are from jam, where people use macros and templates that give out their identity. Also they write in very high pace, making mistakes and probably abandon some code. That make the data set to be imperfect and have some correlation between the artifacts and the classes (identities). The Benchmarking including templates and excluding them show how much the model have relied on the correlations. Here the sample bias also led to the Spurious Correlation.

## Network Intrusion Detection

First of all it is always very hard to make a proper evaluation for the network intrusion detection model. Synthetic data is sometimes inevitable. The Lab-Only Evaluation makes the performance measurements overly optimistic. The lab-recorder regular data mostly introduce very predictable variance that can be predicted by even small models that introduce the Inappropriate Baseline pitfall.