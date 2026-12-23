# Authentication Log Analysis

## Project Overview

This project focuses on analyzing authentication logs to identify unusual login activity and potential security risks.

The objective is to detect suspicious login patterns, identify accounts with repeated failed login attempts, and support security investigations through data analysis.

## Objectives

* Analyze authentication logs.
* Identify repeated failed login attempts.
* Detect potentially suspicious user activity.
* Calculate login failure rates.
* Classify accounts according to risk levels.

## Tools & Technologies

* Python
* Pandas
* Google Colab
* Data Visualization

## Methodology

1. Dataset creation and exploration.
2. Data cleaning and preparation.
3. Analysis of successful and failed login attempts.
4. Identification of suspicious IP addresses and user accounts.
5. Risk classification and investigation recommendations.

## Key Findings

The analysis identified two accounts requiring further investigation:

| Username | Failed Attempts | Failure Rate | Risk Level |
|---|---:|---:|---|
| admin | 5 | 83.33% | High |
| bob | 5 | 83.33% | High |

Both accounts showed repeated failed login attempts and were classified as high priority for investigation.

## Conclusion

This project demonstrates how data analytics can support cybersecurity investigations by identifying unusual authentication patterns and highlighting accounts that require further attention.

## Author

AnneSophieCyberData

Data Analytics | Cybersecurity
