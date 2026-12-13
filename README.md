# Okta Identity Provisioning & Group Management

**Author:** Jerome Crawford Jr.  
**Project type:** Simulated IAM training lab  
**Technologies:** Okta Integrator Free Plan | Admin Console | System Log

## Project overview

Simulated Finance onboarding and department-transfer access removal for Marcus Johnson.

[Open the annotated evidence portfolio (PDF)](Evidence-Portfolio.pdf)

## Selected implementation evidence

### 01. Prepare a staged identity

**What I did:** I entered a fictional employee identity and selected Activate later.

**Verification / result:** The form shows an example.com address and deferred activation; it is not yet proof of creation.

![Prepare a staged identity](screenshots/01-staged-user-form.png)

*Source: submitted Lab 02 PDF, page 3.*

### 02. Verify user provisioning

**What I did:** I checked the People directory after creating Marcus Johnson.

**Verification / result:** The user appears with Staged status.

![Verify user provisioning](screenshots/02-staged-user-verified.png)

*Source: submitted Lab 02 PDF, page 3.*

### 03. Create the Finance group

**What I did:** I created Finance-Employees for department-based administration.

**Verification / result:** The group is listed with zero people and zero applications before assignment.

![Create the Finance group](screenshots/03-finance-group.png)

*Source: submitted Lab 02 PDF, page 4.*

### 04. Verify Finance membership

**What I did:** I assigned Marcus Johnson to Finance-Employees and checked the People tab.

**Verification / result:** The group lists Marcus as its one staged member.

![Verify Finance membership](screenshots/04-finance-membership.png)

*Source: submitted Lab 02 PDF, page 5.*

### 05. Verify obsolete access removal

**What I did:** I removed the Finance group membership following a simulated transfer.

**Verification / result:** The user Groups tab lists Everyone without Finance-Employees.

![Verify obsolete access removal](screenshots/05-membership-removed.png)

*Source: submitted Lab 02 PDF, page 6.*

### 06. Review the Okta audit trail

**What I did:** I reviewed System Log for group creation, addition and removal.

**Verification / result:** The three relevant operations show SUCCESS; unrelated token events are not evidence of application access.

![Review the Okta audit trail](screenshots/06-system-log.png)

*Source: submitted Lab 02 PDF, page 7.*

## Scope and validation boundaries

The account remained Staged; no application was configured or live application entitlement tested.

## Evidence handling

Images are extracted from the submitted lab reports. Some screenshots are cropped or masked for privacy and clarity; no command output or application result was generated or altered. Review all files before making the repository public.
