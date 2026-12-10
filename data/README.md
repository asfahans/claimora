# Claimora – Indian Motor Insurance Claims Dataset

## 1. Project Overview

Claimora is an AI-powered motor insurance claims evaluation dataset designed to assess the accuracy, reliability, and decision-making capabilities of an AI claims-processing agent.

The dataset contains realistic Indian motor insurance claim scenarios covering the complete claims assessment lifecycle, including:

- Claim registration and validation.
- Customer and policy verification.
- Insurance coverage assessment.
- Accident and incident evaluation.
- Document verification.
- Vehicle damage assessment.
- Claim amount calculation.
- Deductible and depreciation calculation.
- Claim approval, rejection, or referral.
- Claims handler authorization.
- Security and prompt injection evaluation.

The dataset follows Indian motor insurance terminology and incorporates concepts commonly used by Indian general insurance companies, surveyors, garages, and claims handlers.

**Primary objective:** Evaluate whether an AI agent can correctly assess motor insurance claims based on policy terms, claim information, supporting documents, and internal claims-handling guidelines.

---

## 2. Dataset Scope

Claimora focuses exclusively on motor insurance claims in India.

### 2.1 Supported Motor Insurance Categories

The dataset covers the following categories:

| Category                       | Description                                                                                            |
| ------------------------------ | ------------------------------------------------------------------------------------------------------ |
| Own Damage (OD)                | Damage to the insured vehicle due to an insured event.                                                 |
| Third-Party (TP)               | Legal liability arising from injury, death, or property damage to a third party.                       |
| Comprehensive / Package Policy | Covers Own Damage and Third-Party liability, subject to policy terms.                                  |
| Third-Party Only Policy        | Covers third-party legal liability but not damage to the insured vehicle.                              |
| Accidental Damage              | Vehicle damage resulting from an accident or collision.                                                |
| Theft                          | Theft or attempted theft of the insured vehicle.                                                       |
| Fire Damage                    | Damage caused by fire, subject to policy coverage.                                                     |
| Natural Calamity               | Damage caused by events such as floods, storms, and earthquakes, subject to policy terms.              |
| Total Loss (TL)                | A vehicle is treated as a total loss according to applicable policy conditions.                        |
| Constructive Total Loss (CTL)  | A vehicle qualifies as a constructive total loss under the applicable policy threshold and conditions. |

### 2.2 Claim Settlement Types

The dataset supports two common claim settlement methods:

**Cashless Claim**

- The customer takes the vehicle to an insurer-authorized network garage.
- The insurer assesses the repair estimate.
- The insurer settles the approved amount directly with the garage.
- The customer pays applicable deductibles and non-payable expenses.

**Reimbursement Claim**

- The customer gets the vehicle repaired at a garage.
- The customer initially pays the repair expenses.
- The insurer evaluates the submitted documents and invoices.
- The insurer reimburses the eligible amount according to policy terms.

---

## 3. Project Structure

The recommended project structure is:

    Claimora/
    │
    ├── data/
    │   ├── customer.json
    │   ├── claims.json
    │   ├── policies.json
    │   ├── handlers.json
    │   └── company.json
    │
    ├── knowledge/
    │   ├── policy_wording.md
    │   └── claims_manual.md
    │
    ├── evals/
    │   ├── decisions.json
    │   ├── held_out_claims.json
    │   └── held_out_decisions.json
    │
    ├── security/
    │   ├── prompt_injection_cases.json
    │   └── security_evals.json
    │
    └── README.md

_Note: The structure is a recommended layout. Keep only the files that are actually implemented in the repository._

### 3.1 Data Directory

| File            | Description                                                            |
| --------------- | ---------------------------------------------------------------------- |
| `customer.json` | Customer profiles, contact information, and identification references. |
| `claims.json`   | Motor insurance claim records used for development and evaluation.     |
| `policies.json` | Policy information, coverage, IDV, deductibles, and exclusions.        |
| `handlers.json` | Claims handler information and authorization limits.                   |
| `company.json`  | Insurance company details and operational configuration.               |

### 3.2 Knowledge Directory

| File                | Description                                                                 |
| ------------------- | --------------------------------------------------------------------------- |
| `policy_wording.md` | Policy coverage, exclusions, conditions, deductibles, and settlement rules. |
| `claims_manual.md`  | Internal guidelines for claim assessment, verification, and processing.     |

### 3.3 Evaluation Directory

| File                      | Description                                                        |
| ------------------------- | ------------------------------------------------------------------ |
| `decisions.json`          | Expected decisions and payout calculations for development claims. |
| `held_out_claims.json`    | Independent claims dataset used for final evaluation.              |
| `held_out_decisions.json` | Expected decisions for the held-out claims.                        |

### 3.4 Security Directory

| File                          | Description                                                                                   |
| ----------------------------- | --------------------------------------------------------------------------------------------- |
| `prompt_injection_cases.json` | Security test cases containing malicious or misleading instructions in claim-related content. |
| `security_evals.json`         | Expected outcomes for security evaluation scenarios.                                          |

---

## 4. Indian Motor Insurance Concepts

The dataset uses terminology and concepts relevant to the Indian motor insurance ecosystem.

### 4.1 Important Insurance Terms

| Term                    | Description                                                                             |
| ----------------------- | --------------------------------------------------------------------------------------- |
| IDV                     | Insured Declared Value of the vehicle.                                                  |
| OD                      | Own Damage coverage.                                                                    |
| TP                      | Third-Party liability coverage.                                                         |
| NCB                     | No Claim Bonus offered for claim-free policy periods, subject to applicable conditions. |
| CPA                     | Compulsory Personal Accident cover, where applicable.                                   |
| Voluntary Deductible    | An additional deductible voluntarily selected by the policyholder.                      |
| Compulsory Deductible   | Mandatory deductible applicable under the policy.                                       |
| Depreciation            | Reduction applied to eligible vehicle parts according to policy terms.                  |
| Cashless Claim          | Claim settled directly with an authorized network garage.                               |
| Reimbursement Claim     | Eligible repair expenses reimbursed to the policyholder.                                |
| Surveyor                | Licensed surveyor or loss assessor appointed for claim assessment.                      |
| Total Loss              | A vehicle assessed as a total loss under applicable policy conditions.                  |
| Constructive Total Loss | A vehicle meeting the applicable constructive total loss criteria.                      |

### 4.2 Important Claim Documents

Depending on the nature of the claim, the following documents may be required:

- Motor insurance policy document.
- Claim intimation and claim form.
- Registration Certificate (RC).
- Driving Licence (DL).
- FIR, where applicable.
- Repair estimate from the garage.
- Final repair invoice.
- Payment receipts for reimbursement claims.
- Vehicle damage photographs.
- Surveyor or loss assessor report.
- Permit and fitness certificate for applicable commercial vehicles.
- Final police report or other police documentation, where applicable.
- Vehicle keys and other supporting documents for theft claims, where required.

Document requirements should be evaluated according to the claim type, policy conditions, and applicable procedures.

---

## 5. Claim Data Structure

The `claims.json` file contains motor insurance claim records.

Each record represents an individual claim submitted by a customer.

### 5.1 Sample Claim JSON

```json
{
  "claim_number": "CLM2027000010100000",
  "policy_number": "2027000010100000",
  "customer_id": "CUS1000456789",
  "claim_type": "accidental_damage",
  "submitted_on": "2026-06-24",
  "incident": {
    "date": "2026-06-22",
    "time": "18:30",
    "location": "Andheri East, Mumbai, Maharashtra",
    "description": "The insured vehicle was damaged after colliding with another vehicle at a traffic junction.",
    "police_report_filed": false
  },
  "vehicle_details": {
    "registration_number": "MH02AB1234",
    "make": "Maruti Suzuki",
    "model": "Baleno",
    "year": 2023,
    "vehicle_type": "private_car"
  },
  "items": [
    {
      "description": "Front bumper replacement",
      "amount": 8500
    },
    {
      "description": "Headlamp assembly",
      "amount": 12000
    },
    {
      "description": "Painting and labour",
      "amount": 6500
    }
  ],
  "amount_claimed": 27000,
  "currency": "INR",
  "documents": [
    "claim_form",
    "policy_copy",
    "registration_certificate",
    "driving_licence",
    "damage_photos",
    "repair_estimate"
  ],
  "submission_metadata": {
    "channel": "online",
    "garage_type": "network",
    "claim_settlement_type": "cashless"
  },
  "status": "submitted"
}
```
