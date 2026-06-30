# Azure Entra ID Lab — Conditional Access, MFA & SSPR

Hands-on implementation of Microsoft Entra ID (Azure AD) identity security controls: Conditional Access policies, Multi-Factor Authentication enforcement, and Self-Service Password Reset. Built to reflect real enterprise IAM configurations.

Maps directly to **SC-300: Microsoft Identity and Access Administrator** exam objectives.

---

## What's Covered

| Topic | Details |
|---|---|
| Conditional Access | MFA enforcement, legacy auth blocking, device compliance |
| Multi-Factor Authentication | Per-user MFA, Microsoft Authenticator, SSPR integration |
| Self-Service Password Reset | Registration policy, authentication methods, writeback |
| Named Locations | Trusted IP ranges for location-based access control |
| Break Glass Accounts | Emergency admin accounts excluded from CA policies |

---

## Lab Environment

- **Azure Subscription** (Free tier works)
- **Microsoft Entra ID** (formerly Azure Active Directory) — P2 trial for full CA features
- **Test users**: at minimum 2 (one admin, one standard user)
- **Microsoft Authenticator app** on a mobile device

---

## Lab Walkthrough

### Part 1: Set Up Break Glass Account

Before enabling any Conditional Access policy, create a break glass (emergency) account and exclude it from all CA policies. This prevents lockout.

1. Go to **Entra ID → Users → New user**
2. Name: `breakglass-admin` | Role: Global Administrator
3. Store credentials in a secure offline location (password manager or sealed envelope)
4. Create a group: `Exclude-CA-Policies` → add break glass account
5. Use this group as the `excludeGroups` value in all CA policies below

---

### Part 2: Enforce MFA for All Users

**Policy file:** `policies/conditional-access-mfa-policy.json`

1. Go to **Entra ID → Security → Conditional Access → New policy**
2. Name: `Require MFA for All Users`
3. **Assignments:**
   - Users: Include All users | Exclude: `Exclude-CA-Policies` group
   - Cloud apps: All cloud apps
4. **Conditions:**
   - Locations: Any location (exclude Trusted locations if configured)
5. **Grant:**
   - Require: Multi-factor authentication
6. **Enable policy:** On
7. Click **Create**

**Verify:** Log in as a test user — you should be prompted for MFA registration.

---

### Part 3: Block Legacy Authentication

**Policy file:** `policies/block-legacy-auth-policy.json`

Legacy protocols (SMTP, IMAP, POP3, basic auth) bypass MFA entirely. Block them.

1. New policy → Name: `Block Legacy Authentication`
2. **Users:** All | Exclude break glass group
3. **Cloud apps:** All
4. **Conditions → Client apps:** Check `Exchange ActiveSync clients` and `Other clients`
5. **Grant:** Block access
6. Enable → Create

**Why this matters:** Legacy auth is the #1 vector for credential stuffing attacks against M365 tenants. This is a Day 1 configuration in any enterprise Entra deployment.

---

### Part 4: Require Compliant Device for Corporate Apps

**Policy file:** `policies/require-compliant-device-policy.json`

1. Enroll a test Windows device in Intune first (Settings → Accounts → Access work or school)
2. New CA policy → Name: `Require Compliant Device for Corporate Apps`
3. **Apps:** Office 365 (or specific apps)
4. **Platforms:** Windows, macOS, iOS, Android
5. **Grant:** Require device to be marked as compliant OR Hybrid Azure AD joined
6. Start with **Report-only** mode → monitor sign-in logs for 1-2 weeks before enforcing

---

### Part 5: Configure Self-Service Password Reset (SSPR)

1. **Entra ID → Password reset → Properties**
   - Enable SSPR for: Selected (test group) → then All
2. **Authentication methods:**
   - Number of methods required: 2
   - Enable: Microsoft Authenticator, Email, Mobile phone
3. **Registration:**
   - Require registration at sign-in: Yes
   - Days before re-confirm: 180
4. **Notifications:**
   - Notify users on password reset: Yes
   - Notify admins of other admin resets: Yes

**Verify:** Use a test account at `https://aka.ms/sspr` to confirm the flow works end-to-end.

---

### Part 6: Configure Named Locations (Trusted IPs)

1. **Entra ID → Security → Conditional Access → Named locations**
2. Add your corporate IP ranges as a trusted location
3. Mark as **Trusted location**
4. Exclude from MFA policy if users on-prem should not be re-prompted

---

## Sign-In Log Analysis

After policies are live, review results:

1. **Entra ID → Sign-in logs**
2. Filter by: Status = Failure | Conditional Access = Applied
3. Look for: Legacy auth blocked, MFA prompted, non-compliant devices

Key columns to review:
- `Conditional Access` — which policies applied
- `Authentication requirement` — MFA vs single-factor
- `Client app` — spot legacy protocol usage
- `Device` — compliance state

---

## Policy Templates

All three policy configurations are exported as JSON in `policies/` and can be imported via Microsoft Graph API:

```bash
# Import using Graph API (requires az cli and appropriate permissions)
az rest --method POST \
  --url "https://graph.microsoft.com/v1.0/identity/conditionalAccess/policies" \
  --body @policies/conditional-access-mfa-policy.json
```

---

## Key Takeaways

- Always create break glass accounts **before** enabling CA policies
- Use **Report-only mode** first on device compliance policies — enforce after reviewing logs
- Block legacy auth immediately — it bypasses all MFA controls
- SSPR reduces helpdesk load by 20-30% in enterprise environments (common benchmark)
- Named locations reduce false-positive MFA prompts for on-prem users

---

## Technologies

- Microsoft Entra ID (Azure AD) P2
- Conditional Access
- Microsoft Authenticator
- Microsoft Intune (device compliance)
- Microsoft Graph API
