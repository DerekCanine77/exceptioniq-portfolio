# ExceptionIQ | Manufacturing parts reconciliation

After an acquisition, two plants may buy the same component under different part numbers and at different unit costs. Before a buyer can use that difference to estimate savings, someone has to decide whether the records describe the same part.

**What I designed.** I separated investigation, validation and execution. A recommendation proposes a match. Deterministic rules check the current records, and an analyst reviews the evidence. A separate approver must authorize that exact revision before the mapping can be staged for write-back. I directed AI-assisted development, tested the workflow and investigated failures.

The walkthrough uses **synthetic manufacturing data**, **controlled investigation outputs** from a deterministic mock, and **simulated execution** against a local target. The analyst and approver are separate demo identities.

## EX-A-0001 · Confirmed simulated write-back

The acquired plant lists the component at $12.50 per unit and the parent at $10.00. All eight checks passed. The analyst recorded review at revision 1, the approver approved revision 2, and the mapping was staged at revision 3. Audit View shows one confirmed write to the simulated target. The original ERP costs stayed unchanged.

![Audit View receipt for EX-A-0001 showing the approved revision, committed mapping and write-back applied event](screenshots/ex-a-0001-audit-receipt.png)

## EX-A-0003 · Missing unit cost blocks approval

The acquired record has no unit cost. Currency and unit checks pass, but the system cannot calculate cost variance or margin. Even after analyst review, **Approve mapping** stays disabled for the approver. With no approved mapping to stage, execution is blocked.

![EX-A-0003 failed financial checks, disabled Approve mapping button and staging block for the Approver role](screenshots/ex-a-0003-missing-cost.png)
