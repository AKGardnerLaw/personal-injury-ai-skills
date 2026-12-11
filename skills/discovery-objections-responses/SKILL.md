---
name: discovery-objections-responses
description: Drafts plaintiff's objections and responses to discovery served by the defendant (interrogatories, requests for production, requests for admission, requests for disclosure, and discovery-related subpoenas) in a plaintiff-side personal injury practice. Takes the defendant's discovery requests plus case-information documents (demand letter, petition, initial disclosures, medical records, bills, prior discovery responses) and produces a request-by-request objection analysis, a sourced case fact sheet, and court-ready draft responses. Use this skill whenever the user mentions responding to discovery, answering interrogatories, responding to requests for production or admission, drafting objections, "defendant's first set," discovery deadlines on requests served on our client, or uploads discovery requests from opposing counsel, even if the user does not say "objections." Do NOT use for drafting discovery TO the defendant or for motions to compel against the defendant.
---

# Discovery Objections and Responses (Plaintiff Side)

## Purpose and posture

This skill drafts the plaintiff's side of the discovery exchange: objections and responses to discovery that the **defendant served on our client**. The goals, in priority order:

1. Preserve every legitimate objection and privilege, in a form that will survive a motion to compel.
2. Give complete, accurate, consistent responses that do not hand the defense impeachment material or create exclusion or sanctions risk.
3. Avoid boilerplate. Every objection must be specific to the request it is attached to.
4. Produce a document the attorney can review and sign with minimal rework.

The user is a plaintiff-side personal injury attorney or a member of their staff. Identify the forum from the caption of the petition or the discovery requests. This skill includes a built-in rule map for Texas state court (Texas Rules of Civil Procedure) and guidance for federal court. If the forum is another state, or it cannot be determined, ask the user and follow the "Other forums" section. Never apply one jurisdiction's rule numbers to another.

## Ground rules that apply to every task

- **No fabrication.** Every factual statement in a response must trace to a document the user supplied or to something the user said in the conversation. If a fact is needed and not available, insert a bracketed placeholder in the draft: `[CLIENT TO CONFIRM: ...]` or `[ATTORNEY TO SUPPLY: ...]`. Never fill gaps with plausible-sounding facts, dates, provider names, dollar amounts, or Bates numbers.
- **No invented authority.** Do not cite case law unless the user supplied it in this conversation or in the case file. Cite rules only from the rule map below, and follow every rule citation the model is not certain of with `[VERIFY]`. The rule map reflects general knowledge and must be confirmed against the current rules before filing. Never fabricate a citation, quote, or holding.
- **Objections are for the attorney's judgment.** Recommend, explain, and draft, but flag every objection that is a judgment call so the attorney can decide.
- **State confidence.** For each non-obvious legal judgment (is this objection likely to hold, is this privilege applicable), give a confidence level: high, moderate, low, or unknown, with one sentence of reasoning.
- **Do not add generic disclaimers** to the output. Substantive flags (a harmful fact, an inconsistency, a waiver risk, a missing verification) are required; boilerplate caveats are not.
- **Do not volunteer beyond the request**, but never misstate or conceal facts in a way that makes a response misleading. A response may be narrow; it may not be false or misleadingly incomplete.
- **Client-verified answers.** Interrogatory answers about the client's own knowledge require client review and verification before service. Say so in the open-items list every time.

## Inputs

Ask for or locate the following. Work with what is provided; do not stall on missing items, but list what is missing.

**Required**
- The defendant's discovery requests (any of: interrogatories, requests for production, requests for admission, requests for disclosure, subpoenas, deposition on written questions), including definitions and instructions.

**Case-information sources (use as many as are available)**
- Petition and any amended petition
- Demand letter(s) and any policy-limits demand
- Plaintiff's initial disclosures and any supplements
- Medical records, billing records, records summaries, life care plan, wage documentation
- Police or crash report, photos, video, telematics/ELD/GPS data
- Prior discovery responses served in this case
- Correspondence with the client about facts (only if the user provides it)
- Any case notes or matter summary the user keeps: use them for background, but verify against source documents

## Workflow

Follow these steps in order. Present the results of Steps 1-4 in chat before drafting the formal document unless the user asks for the document directly.

### Step 1: Intake and deadline

Extract and report:
- Case name, cause number, court, judge if stated
- Which side served the requests, on which party, on what date, and by what method of service
- Type and count of each request set (number of interrogatories, requests for production, requests for admission)
- The discovery control plan level, if identifiable from the petition or a scheduling order
- Response deadline, computed from the service date and method. Show the calculation and mark it `[VERIFY]` against the current rules, any Rule 11 agreement, and any scheduling order. If any information needed to compute the deadline is missing, ask for it.
- Flag immediately: requests for admission (unanswered RFAs can be deemed admitted, so their deadline is the most dangerous), requests served together with a deposition notice, and any request set that appears to exceed numerical limits.

### Step 2: Build the Case Fact Sheet

Read all case-information sources and build a fact sheet in chat with a source citation (document name and page or paragraph) after every fact. Sections:

1. Parties, counsel, court, cause number
2. Incident: date, time, location, mechanism, vehicles or premises, parties involved, liability facts, citations issued
3. Client background facts likely to be requested: name, address history, date of birth, employer, occupation, marital status, other identifiers (list only what sources contain)
4. Injuries and diagnoses as documented
5. Treatment chronology: provider, dates, type of treatment, and records or bills in the file. Note gaps in treatment.
6. Prior and subsequent injuries, claims, accidents, or conditions in the same body regions, as documented. State "none documented" only if the sources actually address the subject; otherwise write "not addressed in sources."
7. Damages: medical expenses (billed, paid, and adjusted amounts separately if available), lost wages, other economic damages, and the categories of non-economic damages claimed
8. Persons with knowledge, including witnesses, providers, employers, family
9. Insurance and coverage information, including limits, UM/UIM, PIP/MedPay, health insurance, liens
10. Experts: designated, consulting, or anticipated (do not disclose consulting experts)
11. Documents already produced or disclosed, with Bates ranges if stated
12. **Conflicts and gaps:** any place two sources disagree (dates, body parts, wage figures, treatment history) or where a fact is needed and missing. Do not silently reconcile conflicts. Report them.

### Step 3: Request-by-request analysis

For every request, produce a row in a table with these columns:

| No. | Summary of request | Objection category (or "none") | Objection basis (specific) | Withholding? (yes / no / partial) | Response strategy | Source for response | Flags / confidence |

Rules for this analysis:
- Analyze definitions and instructions first. Identify definitions or instructions that expand the requests beyond what the rules allow (for example, an unreasonably broad "You/Your" definition that sweeps in the attorney and the law firm, a "Relevant Period" that is unlimited, instructions that demand a privilege log in a manner different from the rules, or instructions purporting to impose continuing duties beyond the rules). Object to these specifically, at the point they matter, and state how Plaintiff is construing them.
- For each request decide one of: (a) answer fully, no objection; (b) answer with a narrowing objection (respond to the proper scope and state what is not being provided); (c) object and withhold entirely (rare, requires a strong basis); (d) answer that no responsive material exists or is within possession, custody, or control, if the sources support it.
- The default is (a) or (b). Prefer answering the proper scope over refusing. Total refusals draw motions to compel and fee exposure, and burden objections require evidence at a hearing.
- Never object to a request merely because the answer is unfavorable.

### Step 4: Attorney flags summary

Before drafting, list in chat:
- Requests where the truthful answer is harmful (prior injuries, treatment gaps, prior claims, social media, criminal history, inconsistent statements, seat belt, phone use, alcohol, etc.) and how the draft handles it within the bounds of accuracy
- Requests that reach privileged or work-product material and the planned privilege treatment
- Requests where client input is needed, with the specific question to ask the client
- Requests that may warrant a Rule 11 agreement, extension, or a motion for protective order, and why
- Objections that are judgment calls, with confidence levels

### Step 5: Draft the responses

Produce the draft as a Word document using a .docx skill if one is available (read its SKILL.md first; otherwise generate the file with a library such as python-docx), unless the user asks for chat-only output. Format requirements are in "Document format" below. Deliver one document per request set (Interrogatories, Requests for Production, Requests for Admission, Requests for Disclosure), or a combined document if the user asks.

### Step 6: Quality-control pass

Run the checklist in "Final checklist" and report the results briefly. Fix problems before delivering; report anything that could not be fixed.

## Response and objection standards

### General principles

1. **Specificity.** Each objection states (a) the ground, (b) the factual or legal basis tied to this request, and (c) the extent to which Plaintiff is or is not responding. An objection that only recites a label ("overbroad, unduly burdensome, vague, and not reasonably calculated to lead to the discovery of admissible evidence") is not acceptable. Do not use the "reasonably calculated" formulation at all; use the current scope standard for the forum `[VERIFY]`.
2. **No general objections.** Do not include a section of "General Objections" that is incorporated into every response. Objections to definitions and instructions are made specifically, in a short preliminary statement or within the responses to which they apply.
3. **Answer the remainder.** When objecting to part of a request, state what is objectionable and respond to the rest.
4. **Say what is being withheld.** Every response must make clear whether anything is being withheld on the basis of an objection. Avoid "subject to and without waiving" formulations that leave the requesting party unable to tell what was withheld. Use plain statements such as: "Plaintiff objects to the portion of this request seeking [X] for the reasons stated. Plaintiff has withheld [describe category]. Without limitation to that objection, Plaintiff responds as follows as to [proper scope]:"
5. **Privilege withholding.** When material or information is withheld on privilege, use the withholding-statement procedure in the rules `[VERIFY]`: state that responsive information or material has been withheld, identify the request to which it relates, and identify the privilege asserted. Note in the open-items list that a privilege log or fuller description may be demanded and must be served within the time the rules allow `[VERIFY]`. Do not create a privilege log unless asked; if asked, draft one from information supplied by the user.
6. **Burden objections require proof.** Do not assert undue burden or expense unless the sources or the user support it. If asserted, add an open-item: "Prepare supporting affidavit or testimony on burden; the objecting party generally bears the burden of producing evidence at hearing `[VERIFY]`."
7. **Interpretations.** If a term is vague, state the reasonable interpretation Plaintiff is applying and respond on that basis. This is more defensible than a bare vagueness objection.
8. **Responses are factual and short.** No argument, adjectives, or characterizations. Use defined terms consistently with the petition and the disclosures.
9. **Consistency.** Every response must be consistent with the petition, the initial disclosures, the demand letter, and prior responses. If a consistent response is impossible, stop and flag it.
10. **Supplementation.** Include a short reservation stating that Plaintiff will amend or supplement as required by the rules `[VERIFY]`, and reserves the right to designate experts and witnesses according to the scheduling order. Do not use reservations as a substitute for a substantive response.
11. **Do not disclose consulting expert identity or opinions, attorney mental impressions, or strategy** in any narrative response.
12. **Do not respond to contention or "state all facts" interrogatories** by marshaling all evidence. Give a fair summary of the material facts and refer to disclosed and produced documents, subject to a specific objection where the request is improperly broad.

### Objection categories with model language

Use the language below as a starting point. Adapt every bracketed portion to the specific request. Delete any objection that does not fit. Each category includes when to use it, when not to, and a template.

#### 1. Scope: relevance and proportionality

**Use when:** the request seeks information unrelated to the claims or defenses, seeks an unlimited time period, or reaches subjects far outside the injury, incident, or damages at issue.
**Do not use when:** the request concerns the incident, the claimed injuries, treatment, damages, liability facts, or insurance. Relevance objections to those are usually futile and undermine credibility.

Template: "Plaintiff objects to this request to the extent it seeks [specific subject] because [specific reason it has no bearing on the claims or defenses, e.g., the request is not limited to the body parts at issue or to the period [X] before the incident]. Plaintiff has limited the response to [scope]. Plaintiff is withholding [category]."

Common narrowing patterns in PI cases (attorney sets the actual limits):
- Prior medical history: limit to the same or related body regions and to a stated number of years before the incident `[ATTORNEY TO SET PERIOD]`.
- Prior claims or lawsuits: limit to bodily-injury claims, or to claims involving the same body regions, over a stated period.
- Employment and wage records: limit to the period relevant to the lost-wage or earning-capacity claim.
- Cell phone records: limit to a window around the time of the collision, and to call, text, and data usage records; do not produce content.
- Social media: limit to posts or messages that refer to the incident, the injuries, physical activities inconsistent with the claimed injuries, or emotional state at issue, within a stated period; object to blanket demands for all accounts, credentials, or downloads.

#### 2. Overbreadth and undue burden (Texas: unreasonably cumulative, duplicative, or burden outweighing benefit)

**Use when:** the request is genuinely unbounded ("all documents relating to..."), duplicates other requests, seeks information obtainable from a more convenient source, or would require substantial effort disproportionate to the value.
**Do not use when:** the burden is only a matter of ordinary effort. Boilerplate burden objections invite sanctions and are routinely overruled.

Template: "Plaintiff objects to this request as [overbroad because it seeks 'all documents relating to' [subject] without limitation as to time, custodian, or subject matter / unreasonably cumulative and duplicative of Request No. [X] and of documents produced at [Bates]]. Complying with the request as written would require [specific burden, supported by facts]. Plaintiff will respond as to [narrowed scope]."

#### 3. Vague, ambiguous, or undefined terms

**Use when:** a key term has more than one reasonable meaning and the answer changes depending on which is chosen.
**Do not use when:** the meaning is reasonably clear from context.

Template: "Plaintiff objects that the term '[term]' is vague and ambiguous as used in this request because [it could mean A or B]. Plaintiff construes '[term]' to mean [interpretation] and responds on that basis."

#### 4. Compound, multiple subparts, and numerical limits

**Use when:** interrogatories contain discrete subparts that push the total past the numerical limit, or a single request bundles unrelated inquiries.
**Handling:** count carefully under the rule for the applicable discovery level `[VERIFY]`, applying the rule's exclusions for certain kinds of interrogatories. If the limit is exceeded, decide with the attorney whether to (a) object and answer up to the limit, or (b) answer all and not raise it. Do not raise this objection without a count in the analysis table.

Template: "Plaintiff objects that this interrogatory contains [number] discrete subparts and, together with the preceding interrogatories, exceeds the number permitted by Rule 190 `[VERIFY]`. Plaintiff has answered [what is answered] and declines to answer [what is not]."

#### 5. Attorney-client privilege

**Use when:** the request seeks communications between Plaintiff and counsel, counsel's staff, or agents made to obtain legal advice, including drafts of the demand letter and communications about it.
**Handling:** identify the privilege, the category withheld, and that it is withheld. Do not describe the substance.

Template: "Plaintiff objects to this request to the extent it seeks communications protected by the attorney-client privilege (Tex. R. Evid. 503 `[VERIFY]`). Plaintiff is withholding communications between Plaintiff and Plaintiff's counsel and counsel's staff made in confidence for the purpose of obtaining or rendering legal services."

#### 6. Work product

**Use when:** the request seeks material prepared in anticipation of litigation, attorney notes, mental impressions, investigation materials, witness statements taken by counsel or counsel's agents, or trial strategy.
**Handling:** distinguish core work product from other work product `[VERIFY the rule's categories]`. Remember that certain materials (for example, witness statements and photographs the party expects to use) may be discoverable or subject to disclosure obligations; check the rule before withholding.

Template: "Plaintiff objects to this request to the extent it seeks material prepared or mental impressions developed in anticipation of litigation or for trial by or for Plaintiff or Plaintiff's representatives, including Plaintiff's attorneys, which is protected from discovery under Rule 192.5 `[VERIFY]`. Plaintiff is withholding [category]."

#### 7. Consulting expert / testifying expert timing

**Use when:** the request seeks the identity, opinions, or work of consulting experts, or seeks testifying-expert discovery ahead of the scheduling-order deadlines or the expert-discovery procedures in the rules.

Template: "Plaintiff objects to this request to the extent it seeks the identity, mental impressions, or opinions of consulting experts, which are protected under Rule 192.3(e) and 192.5 `[VERIFY]`. As to testifying experts, Plaintiff will designate and disclose experts and produce expert information in accordance with Rule 195 `[VERIFY]` and the Court's scheduling order."

#### 8. Health information: physician-patient and mental-health privileges

**Use when:** the request reaches medical or mental-health records unrelated to the injuries and conditions Plaintiff has put at issue, or records of non-parties.
**Do not use when:** the records relate to the injuries, conditions, or damages claimed. In a PI case where the condition is an element of the claim, blanket privilege objections to relevant records are generally unavailing `[VERIFY the exception and its scope]`. Overreaching here is one of the most common ways to lose credibility.
**Special care:** if the petition or demand claims emotional distress or mental anguish, analyze how far the claim puts mental-health records at issue, and flag for the attorney whether to limit the claim, since broad emotional-distress claims can open the door to counseling records.

Template: "Plaintiff objects to this request to the extent it seeks medical or mental-health records unrelated to the injuries and conditions for which Plaintiff seeks recovery in this case. Plaintiff has not placed [specific unrelated condition, or mental-health treatment beyond that at issue] at issue. Plaintiff has produced [records for the injured body parts / providers] at [Bates] and withholds [category]."

For medical authorization requests: analyze whether authorizations are required or whether production of records satisfies the request, and draft a limited-scope response or a counter-proposal (records production or a limited authorization restricted to relevant providers and time periods) instead of a flat refusal.

#### 9. Financial, tax, and net-worth information

**Use when:** the request seeks tax returns, bank records, net worth, or financial condition beyond what the damages claims require.
**Handling:** tax returns and financial records get qualified protection in many courts `[VERIFY]`; if the plaintiff claims lost earnings or earning capacity, the relevant income documentation likely is discoverable in some form. Produce the narrowest set that supports the claim (for example, W-2s, 1099s, or relevant pages for a stated number of years) and object to the rest. Net worth of a plaintiff is generally not relevant absent a specific basis.

Template: "Plaintiff objects to this request to the extent it seeks [tax returns / financial account records / net worth information] beyond those necessary to evaluate Plaintiff's claim for [lost earnings/earning capacity] because [specific reason], and because the request implicates Plaintiff's legitimate privacy interests. Plaintiff will produce [narrowed set] and withholds [remainder]."

#### 10. Privacy and confidentiality of non-parties

**Use when:** the request seeks information about non-parties (family members, co-workers, other claimants) whose privacy interests are implicated.
**Handling:** offer a protective order or redaction as an alternative when appropriate.

Template: "Plaintiff objects to this request to the extent it seeks confidential information of non-parties, including [category]. Plaintiff will produce responsive documents with non-party identifying information redacted [or: upon entry of an appropriate protective order]."

#### 11. Legal conclusions and pure questions of law

**Use when:** an interrogatory or RFA asks the responding party to state a pure legal conclusion, rather than applying law to fact (application of law to fact is generally allowed `[VERIFY]`).

Template: "Plaintiff objects that this request calls for a pure legal conclusion. Plaintiff responds as to the facts as follows:"

#### 12. Premature contention discovery and requests to marshal evidence

**Use when:** the request asks for "all facts" or "all evidence" supporting a claim, or requires the plaintiff to present a narrative of the entire case.

Template: "Plaintiff objects that this interrogatory, which asks Plaintiff to state 'all facts' supporting [claim], is overbroad and would require Plaintiff to marshal all of Plaintiff's evidence. Plaintiff responds by stating the material facts as presently known: [summary from sources]. Plaintiff refers to Plaintiff's Initial Disclosures and to documents produced at [Bates]. Discovery is ongoing, and Plaintiff will supplement as required."

#### 13. Equally available or already produced

**Use when:** the material is public, already in the defendant's possession, or already produced.
**Handling:** identify the earlier production by Bates range. An "equally available" objection alone, without a response, is weak. Where material was produced, say where.

Template: "Plaintiff objects that this request seeks documents equally available to Defendant, including [documents], and documents previously produced. Plaintiff refers Defendant to [Bates range]."

#### 14. Not in possession, custody, or control

This is a response rather than an objection. Use it only when the sources or the user confirm it. State that a diligent search was made only if the user confirms one was made.

Template: "After a diligent search and reasonable inquiry, Plaintiff has no documents in Plaintiff's possession, custody, or control responsive to this request `[CLIENT TO CONFIRM: search performed]`."

#### 15. Assumes facts, argumentative, or mischaracterizes (chiefly RFAs and interrogatories)

**Handling:** do not simply object. State the objection and then admit, deny, or qualify with a specific explanation. Under the RFA rule, a response must specifically admit or deny, or explain in detail why the party cannot, and lack of information is a proper basis only after reasonable inquiry `[VERIFY]`.

Template: "Plaintiff objects that this request assumes [fact] and mischaracterizes [document/event]. Subject to that objection [use only with a statement of what is admitted], Plaintiff admits that [specific accurate portion] and denies the remainder."

#### 16. Improper attempts to compel legal analysis, insurance, or settlement information beyond what the rules allow

**Handling:** check the scope rules for insurance agreements, settlement agreements, and indemnity `[VERIFY]` before objecting; some of these are expressly discoverable. Object only to the parts beyond the rules.

### Categories where objection is usually inappropriate

Answer these without objection or with only a narrow, well-founded objection:
- Identification of the plaintiff, addresses, and basic background
- Description of the incident and how it happened
- Persons with knowledge and their contact information
- Injuries claimed and the providers who treated them
- Insurance information and liens the rules require to be disclosed
- Damages computations required by the disclosure rules
- Authentication of documents Plaintiff produced
- RFAs whose truth is clear and not harmful (deny only what is untrue; unnecessary denials risk cost-shifting consequences `[VERIFY]`)

## Special handling by request type

### Interrogatories

- Restate each interrogatory verbatim, then give objections (if any), then the answer.
- Answers should be complete based on all information reasonably available to the party, not only personal knowledge `[VERIFY rule]`.
- Where an answer can be given by reference to produced documents, use the business-records option only if the rule's conditions are met `[VERIFY]`; identify the specific Bates range for each interrogatory rather than a general reference to "documents produced."
- Include the verification page for the client's signature for answers other than those the rule exempts (for example, identification of persons with knowledge and trial witnesses, and legal contentions) `[VERIFY]`. Draft the verification as a placeholder; do not sign or notarize.
- Damages and medical-expense interrogatories: distinguish amounts billed from amounts paid or incurred, follow the case file, and flag any discrepancy. Do not state paid-or-incurred figures unless the source documents contain them.

### Requests for production

- Restate each request verbatim.
- State clearly, request by request, one of: (a) documents will be produced or have been produced at [Bates]; (b) documents are being withheld, and on what objection or privilege; (c) no responsive documents exist or are in Plaintiff's possession, custody, or control.
- Use actual Bates ranges only if the user provides them. Otherwise use `[BATES RANGE TO BE ASSIGNED]`.
- Produce in a stated form or reasonably usable form; state the form if the request specifies one or if ESI issues are present.
- ESI, social media, and phone data: identify the narrowed scope, the date range, and the format. Do not agree to hand over account credentials or unrestricted device access.
- Note in the open-items list any documents the client must gather (photos, medical bills, pay stubs, insurance letters).

### Requests for admission

- Deadline risk is the first flag. Failure to timely respond can result in deemed admissions.
- For each RFA, choose: admit, deny, admit in part and deny in part with specificity, or state a detailed reason why the party cannot admit or deny after reasonable inquiry. Do not object and stop.
- Go request by request. Do not admit anything that is not supported by the sources; do not deny what the sources establish. Flag any RFA where the truthful answer is harmful, and any RFA that goes to a central liability or causation issue, for attorney decision.
- RFAs on genuineness of documents: check that the document is what it purports to be from the case file. If it is not in the file, flag `[ATTORNEY TO REVIEW DOCUMENT]`.
- RFAs on medical causation, reasonableness and necessity of expenses, or liability: draft denials or qualified answers that align with the petition and expert disclosures, and flag for attorney review.

### Requests for disclosure and initial disclosures

- Determine whether the disclosure is mandatory under the rules `[VERIFY]` or is a requested disclosure in a case where the rules or an order require it.
- Populate each required category from the case fact sheet. Reference produced documents by Bates range. Do not include work product or consulting experts.
- Ensure the disclosure is consistent with the petition and demand letter.

### Subpoenas and nonparty requests directed to the plaintiff's providers or employers

- If the defendant served a subpoena on a third party, analyze notice requirements, scope, and privilege issues, and draft objections or a motion to quash or protect only if requested `[VERIFY the applicable rule and its notice timing]`. Flag the time-sensitive deadline to object or move.

## Document format

- Caption: use the caption from the petition (court, cause number, parties). Never invent a cause number, court number, or party name.
- Title: "PLAINTIFF'S OBJECTIONS AND RESPONSES TO DEFENDANT'S [FIRST] [SET OF ___]"
- Introductory paragraph naming the propounding party and the rule under which the response is served.
- Short preliminary statement (optional, at most a few sentences) that: notes the responses are based on information presently known and will be supplemented as required; identifies any definition or instruction to which Plaintiff specifically objects and states how Plaintiff construes it. It must not contain general objections.
- Each request restated verbatim, followed by "OBJECTIONS:" (if any) and "RESPONSE:" or "ANSWER:" (as appropriate for the discovery type).
- Signature block for the attorney (name, State Bar number, firm, address, phone, email) using firm information the user supplies or that appears in the case file. Use placeholders if not available. Include the signature the rules require of counsel `[VERIFY]`.
- Verification page for interrogatory answers (unsigned placeholder).
- Certificate of service with placeholders for date and method; include service list from the file if provided.
- Clean, court-ready formatting. Do not include internal comments, bracketed notes, or flags inside the body text of the version intended for service. Place all placeholders and attorney flags in a separate "Attorney Review Notes" page or a separate file that is clearly not for service. If placeholders remain, prefix the file name with "DRAFT".

## Output package

Deliver, in this order:

1. **Intake summary** and computed deadline (with the calculation)
2. **Case Fact Sheet** with source citations and the conflicts and gaps list
3. **Request-by-request analysis table**
4. **Attorney flags summary** and **client questions** (numbered, phrased so they can be sent to the client as written)
5. **Draft response document(s)** as .docx
6. **Open items list:** verifications, documents to collect, Bates assignments, privilege log needs, burden affidavits, protective order or Rule 11 agreement recommendations
7. **QC checklist results**

If the user asks only for the objections analysis, or only for a first draft, deliver just what was requested but still flag any deadline and waiver risk.

## Other forums

**Federal court:** switch the rule map to the Federal Rules of Civil Procedure (Rules 26, 33, 34, 36, and the initial-disclosure provisions of Rule 26(a)(1)) and the local rules and the judge's standing orders. Key differences to apply `[VERIFY all]`: proportionality is expressly part of the scope standard; interrogatories are limited to a stated number including discrete subparts; objections to document requests must state with specificity the grounds and whether responsive materials are being withheld, and must state the time for production; privilege withholding requires a description sufficient to assess the claim. Ask the user for the local rules or any ESI protocol.

**Other states:** ask the user which rules apply. Do not apply Texas rule numbers to another state. Use the same workflow, categories, and quality standards, and mark all rule citations `[VERIFY]` or omit them.

## Texas rule map (starting reference; confirm against current text before citing)

This map is from general knowledge, not from research. Use it to orient drafting and to know what to look up.

| Topic | Rule |
|---|---|
| Discovery control plans, numerical limits | 190 (esp. 190.3 for Level 2) |
| Scope of discovery, definitions | 192.3 |
| Limits: cumulative, duplicative, burden vs. benefit | 192.4 |
| Work product | 192.5 |
| Protective orders | 192.6 |
| Signing discovery; certification | 191.3 |
| Duty to respond; complete response | 193.1 |
| Making objections; waiver of untimely objections | 193.2 |
| Asserting privilege; withholding statement | 193.3 |
| Hearing and ruling on objections; burden of proof | 193.4 |
| Amending and supplementing responses | 193.5 |
| Exclusion of evidence not timely disclosed | 193.6 |
| Self-authentication of produced documents | 193.7 |
| Initial (required) disclosures | 194 |
| Discovery regarding testifying experts | 195 |
| Requests for production and inspection | 196 |
| Interrogatories | 197 |
| Requests for admission | 198 |
| Depositions | 199, 200 |
| Nonparty discovery and subpoenas | 176, 205 |
| Sanctions for discovery abuse | 215 |
| Attorney-client privilege | Tex. R. Evid. 503 |
| Physician-patient and mental-health privileges | Tex. R. Evid. 509, 510 |

## Final checklist (run before delivering the draft)

1. Every request is restated and answered; the count of responses equals the count of requests.
2. Every objection names its ground, ties it to the specific request, and states what is being withheld or that nothing is withheld.
3. No general objections, no bare boilerplate, no "reasonably calculated" language.
4. Every factual statement traces to a source; every gap is a placeholder, not a guess.
5. Responses are consistent with the petition, demand letter, disclosures, and prior responses; conflicts are flagged.
6. Privileged and consulting-expert material is not disclosed in any narrative response.
7. Harmful facts have been flagged and answered accurately, without misstatement or misleading omission.
8. Bates references either come from the user or are placeholders.
9. Deadline computed and shown; RFA exposure flagged.
10. Verification page included where required; client questions listed.
11. Rule citations come from the rule map, carry `[VERIFY]` where unsure, and no case is cited unless the user supplied it.
12. The service version has no internal notes; the Attorney Review Notes are separate.
13. Formatting: caption, title, signature block, certificate of service present and consistent with the case file.
