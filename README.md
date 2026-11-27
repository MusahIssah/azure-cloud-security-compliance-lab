# Azure Cloud Security Compliance Lab

A personal Azure lab for assessing cloud security settings, documenting risk, applying targeted changes, and verifying the results. This case covers one Azure for Students subscription, Microsoft Defender for Cloud, and the Microsoft Cloud Security Benchmark through the Azure Policy assignment `ASC Default`.

## AZ-IA-001 — High-severity security alert email

**Status:** Configuration remediation validated through Azure Policy. Email delivery remains untested.

The lab subscription's Defender for Cloud settings lacked a configured recipient role and enabled high-severity alert email. This gap could delay incident awareness if subscription owners miss time-sensitive alerts.

In **Defender for Cloud → Environment settings → Email notifications**, I selected **Owner** as the recipient role, enabled alert email, and set the minimum severity to **High**. The portal confirmed the save. [Microsoft Defender for Cloud notification settings](https://learn.microsoft.com/en-us/azure/defender-for-cloud/configure-email-notifications)

After confirming the subscription context in Azure Cloud Shell, I requested a policy reassessment using `az policy state trigger-scan --no-wait`. The refreshed Azure Policy results provided the validation.

| Policy evaluation | Before | After |
| --- | --- | --- |
| Email notification for high severity alerts should be enabled | Non-compliant | Compliant |
| Email notification to subscription owner for high severity alerts should be enabled | Non-compliant | Compliant |

In the same subscription view, the number of noncompliant policy evaluations fell from **21 to 19**.

### Evidence

**Defender for Cloud notification settings**

![Defender for Cloud email settings showing the Owner role, alert email enabled, and minimum severity set to High](az-ia-001-notification-settings.png)

**Azure Policy baseline**

![Azure Policy before reassessment showing both notification evaluations as Non-compliant and 21 noncompliant evaluations](az-ia-001-policy-before.png)

**Azure Policy after reassessment**

![Azure Policy after reassessment showing both targeted policies as Compliant and 19 noncompliant evaluations](az-ia-001-policy-after.png)

- [Built-in policy definition](az-ia-001-policy-definition.png) — the Owner notification policy used the AuditIfNotExists effect.
- [Reassessment command](az-ia-001-reassessment-command.png) — Cloud Shell requested the evaluation. The screenshot above shows the resulting policy states.

## Next assessment

**AZ-IA-002 — Subscription security-contact email** remains pending. The first step is to inspect the assigned policy conditions and compare them with the subscription's current security-contact settings.
