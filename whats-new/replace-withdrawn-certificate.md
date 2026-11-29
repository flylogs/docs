---
plan: premium
---

# Fixed: replacing a withdrawn course certificate

**November 2026** · Training courses

A withdrawn course completion certificate can now be replaced. Before this fix, once a certificate was withdrawn the student record kept treating the enrollment as certified, so the issue step never appeared again and the student was left without a valid certificate.

***

### What changed

* **Issue certificate comes back.** On a completed enrollment whose certificate is withdrawn, the student record header shows the green **Issue certificate** button again, next to the red download of the withdrawn one, and **Manage enrollment** offers **Issue a replacement certificate**. There is no need to undo the completion first.
* **Same issue step as a first certificate.** Completion date, the course's certificate fields and the watermarked preview, with a note naming the certificate being replaced. The replacement takes the next number from your sequence.
* **The two certificates are linked.** The replacement prints *Replaces certificate No. …* above its number. In **Trainings → Certificates** it shows **Replaces …**, and the withdrawn certificate shows **Replaced by …**. The withdrawn record itself is never changed.
* **Verification names the withdrawn number.** The QR code on a withdrawn paper copy still opens the verification page; it now shows the replacement as valid and lists the withdrawn number with its withdrawal date.
* **The header date.** While a certificate is withdrawn, **Training completed on** in the student record shows the enrollment's own completion date rather than the withdrawn certificate's.

<figure><img src="../.gitbook/assets/trainingsCertificateReissueRegister.png" alt="The certificates register with a live certificate marked Replaces 2026-0003 and the revoked one marked Replaced by 2026-0004"><figcaption><p>A replacement and the certificate it replaces, linked both ways in the register.</p></figcaption></figure>

Replacing a certificate is for company managers, like issuing, correcting and withdrawing.

***

See [Student management](../training-courses/student-management.md#replacing-a-withdrawn-certificate) for the step by step.
