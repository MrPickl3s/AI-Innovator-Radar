# PROJECT_OneTouchDVIR

**What it does:** A minimalist web app for CDL bus drivers to complete legally compliant pre-trip and post-trip vehicle inspections with a single tap when no defects are found, and a streamlined defect-reporting workflow when issues exist.

**Current state:** Research/validation phase. Legal viability confirmed — federal regulations (49 CFR 396.11, 396.13, 392.7) do not require itemized checklist documentation when no defects are found. FMCSA's eDVIR final rule (effective March 23, 2026) explicitly authorizes electronic creation, maintenance, and signature of DVIRs. Washington State adopts federal CFR via WAC 446-65-010. No code written yet. Architecture not yet defined.

**Key challenges:**
- Validating that specific bus operations (school district contracts, transit agency agreements) don't impose checklist requirements above federal/state minimums
- Designing the one-touch UX so it's genuinely faster than paper while still capturing legally defensible timestamps
- Building a robust defect notification system when defects are reported
- Offline capability for rural garages with poor cell coverage
- Making the backend simple enough that small rural bus garages can self-administer without IT staff
- Audit-ready record retention (minimum 90 days per FMCSA, best practice 12-24 months)

**Next steps:**
- Confirm with supervisor (WA State Safety Transportation Board member) whether any local/district policies require itemized checklists despite federal exemption
- Define MVP feature set: one-touch no-defect logging, defect report with photo capture, mechanic alert, basic admin dashboard
- Choose architecture (likely PWA/web app for cross-device compatibility, no app store friction)
- Build clickable prototype for supervisor review and feedback from drivers at the garage

**Constraints:**
- Solo developer (the user is a bus driver who codes on the side)
- Target users are bus drivers — many not tech-savvy, app must be dead simple
- Must work across phones (Android and iOS) without requiring app store deployment
- Backend must be affordable to run at small scale (under $50/month ideal)

**Opportunity:**
The supervisor is a Washington State Safety Transportation Board member with regulatory insight and multi-garage network visibility. Validates that this isn't just a solo project—it's state-level safety board connections and sees multi-garage adoption potential

**Success metrics:**
- A driver can complete a no-defect inspection log in under 5 seconds (one tap)
- Defect reporting takes under 60 seconds including photo
- Mechanic receives defect alert within 1 minute of submission
- App passes legal review for FMCSA/Washington State compliance
- Adoption by home garage, then expansion to neighboring rural garages
- Supervisor validates it as a viable tool to present to WA State Safety Transportation Board contacts
