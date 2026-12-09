# SetuTrace demo walkthrough

[Hosted demo](https://setutrace-sih.vercel.app/) · [Local setup](../README.md#try-the-demo) · [Architecture](ARCHITECTURE.md)

The demo follows one fictional student record from a reported discrepancy to a correction, an approved snapshot, and a limited verifier receipt. The hosted demo opens directly to the synthetic institution workspace. Use a fresh local data directory to replay the workflow with the starting dataset.

## Start with a finding

Open **Our approach → Walk through one record**, or select **3-minute walkthrough** in the sidebar. The Aster Institute overview starts at **7 CSE records for 6 fictional seats**. Open Meera's record to see the source disagreement. The letter mismatch comes from a seeded fixture.

## Inspect the record and correct the source

In **Records & evidence**, account linkage, source status, and revision appear as separate columns. Opening a record shows the claim, policy context, and history. In the student persona, submit Meera's programme correction to **ECE**. In the institution operator persona, reopen the record, enter a review reason, and accept the correction. Expect revision **v2** and a CSE count of **6/6**. Revision **v1** remains in the history.

![Records and evidence table with separate academic linkage, source status, and revision columns](screenshots/records-and-evidence.png)

[View the correction review screen](screenshots/correction-review.png)

## Freeze the report and verify a claim

As the approver, open **Submission snapshots**, add a review note, acknowledge the remaining findings, and approve the local snapshot. The frozen manifest identifies the exact record revisions counted and retains unresolved findings.

As the student, grant **Northstar Skills** permission to view name and programme. As the verifier, open the receipt and check that it shows only those fields. Withdraw the permission in the student view and recheck to see **Student fields withheld**.

[Approved snapshot](screenshots/approved-snapshot.png) · [Limited verifier receipt](screenshots/limited-verification.png) · [Withdrawal result](screenshots/submission-withdrawal.png) · [Reports and audit](screenshots/submission-audit.png)

## Preview a sample CSV

In the operator workspace, open **Import workspace → Use demo source instead**. With a fresh local dataset, the sample preview includes one new row, one source correction, and one unchanged row. Commit locally to get a receipt. Repeating the committed sample creates no additional changes.

![Import workspace showing the sample CSV and the choose, preview, and commit stages](screenshots/import-workspace.png)

[View the import preview](screenshots/import-preview.png) · [Read the validation history](VALIDATION.md)
