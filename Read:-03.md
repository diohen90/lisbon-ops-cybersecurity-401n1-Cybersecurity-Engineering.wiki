# Cyber Risk Analysis


1. Consider a bank ATM that allows users to access bank account balances. What measures can the ATM incorporate to cover the principles of the CIA triad?

* The ATM should ensure that user account information is kept confidential. This can be achieved by implementing strong authentication mechanisms, such as PINs and biometric authentication. Additionally, the ATM can use encryption to protect user data during transmission.

* The ATM should ensure that user account information is not tampered with or modified in any way. This can be achieved by implementing measures such as checksums and digital signatures to detect any unauthorized changes to user data.

* ATM should ensure that users are able to access their account information when needed. This can be achieved by implementing redundancy and failover mechanisms to ensure that the ATM is always available, even in the event of hardware or software failures.

2. Name three best practices that support the CIA triad.

* Need to know: In addition to clearance, users must also have a “need to know” to access classified data.

* Separation of duties: Prevents any one person from becoming too powerful within an organization. This policy also provides singleness of focus. For instance, a network administrator who is concerned with providing users access to resources should never be the security administrator. This policy also helps prevent collusion, as there are many individuals with discrete capabilities. Separation of duties is a preventative control.

* The Least privilege: Allowing users to have only the required access to do their jobs.

3. What are the three stages of the risk management lifecycle? What is each stage’s main goal or objective?

1. Risk assessment

Looks at risks corresponding to identified parameters for a specific period and must be reevaluated periodically. Managing risks is an ongoing process. The following steps are officially part of a risk assessment as per NIST 800-30:

* System characterization
* Threat identification
* Vulnerability identification
* Control analysis
* Likelihood determination
* Impact analysis
* Risk determination
* Control recommendation
* Results documentation

2. Risk analysis

Risk can be analyzed through a qualitative and quantitative lens.

Qualitative analysis is subjective in nature and uses words like “high,” “medium,” “low” to describe the likelihood and severity of the impact of a threat exposing a vulnerability.

Quantitative analysis is objective and numbers-driven. It requires more experience than qualitative analysis and involves calculations to determine a dollar value associated with each risk element. Business decisions are fundamentally driven by this type of analysis. It is essential in order to conduct a cost/benefit analysis.

Key pointers to be remembered for risk analysis include:

* AV: Asset value
* EF: Exposure factor
* ARO: Annual rate of occurrence
* Single loss expectancy = AV * EF
* Annual loss expectancy = SLE * ARO
* Risk value = probability * impact (Probability is how likely it is for the threat to materialize and impact the extent of the damage)

3. Mitigating risk

There are three acceptable responses to risk mitigation:

* Reduce
* Transfer
* Accept

Organizations need to continue to monitor for risks. How an organization decides to mitigate business risks becomes the basis for security governance and policy.
