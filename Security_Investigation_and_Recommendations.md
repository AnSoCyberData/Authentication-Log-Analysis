Security Investigation & Recommendations

Project A – Authentication Log Analysis

1. Investigation Overview

This investigation builds upon the initial authentication log analysis to assess suspicious login patterns and identify potential account security risks.

The objective is to translate analytical findings into actionable cybersecurity recommendations.

Dataset: Synthetic authentication logs
Total authentication events: 20
Successful logins: 9
Failed logins: 11
User accounts: 6
Source IP addresses: 6

2. Key Security Findings

Finding 1 – Suspicious activity involving the admin account

* 5 failed authentication attempts.
* 1 successful authentication.
* Failure rate: 83.33%.
* Risk classification: HIGH.

Finding 2 – Suspicious activity involving the bob account

* 5 failed authentication attempts.
* 1 successful authentication.
* Failure rate: 83.33%.
* Risk classification: HIGH.

Finding 3 – Additional authentication anomaly

* The david account recorded 1 failed attempt.
* Its failure rate was 33.33%.
* Risk classification: LOW.

Finding 4 – Other accounts

Alice, Charlie and Emma recorded no failed authentication attempts in the dataset.

3. Security Assessment

The repeated failed authentication attempts associated with the admin and bob accounts represent suspicious activity requiring further investigation.

The successful authentications following repeated failures deserve particular attention.

These patterns may indicate:

* Password guessing attempts.
* Potential brute-force activity.
* Possible credential compromise.

However, the available evidence does not establish that either account was compromised.

Further investigation would be necessary to establish the origin and intent of the activity.

4. Security Recommendations

1. Strengthen authentication security

* Enable Multi-Factor Authentication (MFA).
* Enforce strong password policies.
* Review privileged account access.

2. Improve suspicious activity detection

* Monitor repeated failed authentication attempts.
* Implement account lockout or progressive delays.
* Configure alerts for unusual authentication patterns.

3. Investigate potentially affected accounts

* Review authentication history for admin and bob.
* Verify the legitimacy of successful login events.
* Investigate the source IP addresses.
* Consider password resets if compromise is suspected.

4. Improve continuous monitoring

* Centralize authentication logs.
* Establish regular security reviews.
* Monitor unusual login frequency and behaviour.

5. Investigation Limitations

This investigation is based on a small synthetic dataset containing 20 authentication events.

Consequently:

* Findings cannot establish an actual security breach.
* The dataset does not provide sufficient evidence to attribute malicious intent.
* Larger datasets and additional contextual information would be required for stronger conclusions.

6. Final Conclusion

This investigation demonstrates how authentication log analysis can help identify suspicious login patterns and potential security risks.

The admin and bob accounts were identified as requiring further investigation due to repeated failed authentication attempts followed by successful logins.

By combining Python, Pandas and SQL with security-oriented interpretation, this project illustrates how data analysis can support cybersecurity monitoring and incident investigation.

Core takeaway: Effective cybersecurity requires not only collecting and analysing data, but also interpreting suspicious behaviour and translating findings into appropriate protective measures.
