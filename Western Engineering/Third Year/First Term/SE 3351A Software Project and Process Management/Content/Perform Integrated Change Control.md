**Perform Integrated Change Control** is the *Integration* process (2 of 12) in [[Monitoring and Controlling Process Group|Monitoring and Controlling]]: review change requests and coordinate decisions about them across the whole project. The goal is not to eliminate change but to make sure every change is **properly controlled and approved** — and to prevent unnecessary ones.

**Evidence:** change requests · performance reports · project management plan and documents
**Techniques:** impact analysis · change control tools · expert judgment · decision meetings
**Outputs:** approved change requests · change log updates · plan/document updates

**Key artifacts:** [[Change Management Plan]] · [[Configuration Management Plan]]

**Typical reasons for change:**
- The team realizes it missed a requirement · the customer wants more requirements · senior management increases scope
- A machine breaks and needs fixing ([[Corrective Action]]) · a part is wearing out and should be replaced first ([[Preventive Action]])
- Regulatory changes

*The seven-step change control process (slides 15–16)*

```mermaid
flowchart TD
    s1["1. A stakeholder identifies the need for a change<br>(documented in the change log)"] --> s2["2. Perform an impact analysis<br>budget, schedule, resources, other processes and teams, alternatives"]
    s2 --> s3["3. Submit the change request to the change control board"]
    s3 --> s4{"4. Follow the change management plan to get a decision<br>(CCB, sponsor or other authority)"}
    s4 --> s5["5. Update the change log and project documents<br>communicate status to interested stakeholders"]
    s5 --> s6["6. Implement the change"]
    s6 --> s7["7. Verify / test the change (control quality)"]
```

> [!example] LMS project
> The sponsor asks for an AI feedback feature. The team estimates the impact on scope, security, cost and delivery before the authorized body decides.

> [!tip]
> Approval authority comes from the change management plan. Record **rejected and deferred** requests too, communicate approved decisions, and verify they were implemented.
