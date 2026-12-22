# TAS RoleSync — Terms of Service

**Effective Date:** December 21, 2026  
**Operator:** The Academy Servers Development  
**Discord Application ID:** `1562674514679177286`

## 1. Acceptance of Terms

By using or authorizing TAS RoleSync (the **Bot**), you agree to these Terms of Service and to the [Discord Terms of Service](https://discord.com/terms) and policies.

The Bot is developed, maintained, and operated by **The Academy Servers Development (TAS)** exclusively for the Discord communities authorized to take part in The Academy Servers' role synchronization system.

## 2. Description of Service

TAS RoleSync is a private Discord application that keeps designated membership roles consistent across the authorized Partnered, Ambassador, and Outbreak Discord servers.

Its functions are started by authorized staff with slash commands:

- **`/syncvip`:** compares VIP tier roles (VIP1, VIP2, VIP3) across the three servers. When two servers agree on a member's tier and the third server is missing it, the Bot adds the missing role. When the servers disagree in a way the Bot cannot settle automatically, it makes no change and flags the member for staff review.
- **`/syncroles`:** grants the Ambassador Member role in the Ambassador server to members who hold the Partnered Member role in the Partnered server, and removes the Ambassador Pre-Whitelisted role from members who already hold the Ambassador Member role.

When staff start a run, the Bot shows them a preview of the planned changes, and no changes are applied until that staff member confirms. TAS may also enable scheduled runs, which apply the same rules automatically without a preview and post their results to the audit channels. Scheduled runs never change members flagged for VIP conflict review.

The Bot records synchronization activity for staff review and troubleshooting, and posts summaries to staff-only audit channels.

## 3. Exclusive Use and Authorization

TAS RoleSync is a proprietary Discord application operated exclusively by TAS. The following restrictions apply:

- **Approved servers only:** The Bot operates only in servers approved by TAS and refuses commands elsewhere.
- **Restricted access:** Installation, configuration, and operation of the Bot are limited to individuals and Discord servers explicitly authorized by TAS. Synchronization commands can be run only by holders of designated staff roles.
- **No public distribution:** The Bot is not offered as a public service and may not be installed, hosted, copied, redistributed, or made available to third parties without prior written authorization from TAS.
- **No unauthorized use:** Any attempt to access, operate, replicate, exploit, or interfere with the Bot or its associated systems without authorization is prohibited.
- **Participating servers:** The Partnered and Ambassador servers take part in synchronization only while authorized by TAS. Taking part does not grant ownership of, distribution rights to, or independent control over the Bot.
- **Revocation:** TAS may suspend or revoke authorization, restrict access, or stop synchronization for any participating server or user at its discretion, subject to applicable law.

All rights not expressly granted are reserved by TAS.

## 4. Discord Permissions

The Bot uses the following Discord intents and permissions:

- **Guilds intent:** to access the participating servers and their roles and channels.
- **Server Members intent:** to retrieve each participating server's member list with members' roles, so the Bot can determine which role changes are needed.
- **Manage Roles permission:** to grant and remove the specific roles described in Section 2.
- **View Channel, Send Messages, Embed Links, and Attach Files** in designated audit channels: to post synchronization reports and conflict exports.

The Bot does not use the Message Content or Presence intents.

Participating server administrators are responsible for granting the needed permissions and for keeping the Bot's role above the roles it manages. Granting permissions does not authorize the Bot to act outside its synchronization purpose.

## 5. Eligibility and Synchronization

Synchronization depends on configured role mappings, Discord membership information, the Bot's permissions, and Discord's availability. It may not succeed if a member does not meet eligibility requirements, if a server or role is unavailable, or if Discord permissions prevent a change.

TAS does not guarantee that every synchronization attempt will succeed.

A role granted by the Bot does not by itself establish entitlement to a paid membership, subscription, or other benefit. The Bot does not process payments or determine financial eligibility. Questions about a member's VIP status are settled by TAS staff, not by the Bot.

## 6. Service Availability

The Bot is provided on an **"as available"** basis. TAS does not guarantee uninterrupted operation or error-free synchronization. Service may be affected by maintenance, Discord API changes or outages, hosting or network interruptions, incorrect server configuration, or other technical issues.

TAS may perform maintenance, change functionality, or temporarily suspend operation when necessary.

## 7. Privacy and Data Processing

The Bot processes limited Discord information to perform synchronization: Discord user IDs, display names and usernames, server and role IDs, members' roles in the participating servers, and the slash commands used by staff.

The Bot keeps a synchronization log in a private database and posts reports to staff-only audit channels. Log records are deleted automatically after seven (7) days.

For details on what is processed, how long it is kept, and how to request access or deletion, see the [TAS RoleSync Privacy Policy](https://github.com/The-Acaddemy-Role-Play/the-academy-bots/blob/main/tas-role-sync/privacy.md).

## 8. Modification, Suspension, and Termination

TAS may modify, restrict, suspend, or discontinue the Bot for operational, administrative, security, or compliance reasons, and may revoke access when a server or user no longer meets authorization requirements or violates these Terms.

Authorized server administrators may remove the Bot from their server using Discord's administrative controls. Removing the Bot does not remove roles previously granted through synchronization.

## 9. Disclaimers and Limitation of Liability

To the extent permitted by applicable law, the Bot is provided **without warranties of any kind**, express or implied.

To the extent permitted by applicable law, TAS is not liable for losses or damages resulting from Discord outages or API restrictions, incorrect role configurations, interrupted or unsuccessful synchronization, unauthorized use of the Bot, or failures of third-party infrastructure.

Nothing in these Terms excludes or limits liability that cannot legally be excluded.

## 10. Intellectual Property

TAS RoleSync, including its source code, synchronization logic, configuration, and documentation, is maintained by TAS. Except where otherwise licensed or permitted by law, unauthorized reproduction, distribution, modification, resale, or independent hosting is prohibited.

The Bot uses third-party libraries governed by their own licenses. Using the Bot does not grant ownership of its systems or intellectual property. Discord and its trademarks belong to their respective owners.

## 11. Changes to These Terms

TAS may update these Terms to reflect changes in the Bot's functionality, operational needs, Discord policies, or applicable law. Material changes will be announced in an appropriate official channel where reasonably practicable, and the effective date above will be updated.

Continued authorized use of the Bot after updated Terms are published means you accept them, to the extent permitted by applicable law.

## 12. Contact and Support

**Operator:** The Academy Servers Development (TAS)

**Official Support Server:**  
https://discord.gg/officermesser

**Support Ticket Channel:**  
https://discord.com/channels/810199864264097843/838081486502494239

Questions about these Terms, the Bot's functionality, or participation in role synchronization can be submitted through the official ticket channel. Requests to participate are subject to approval by TAS.

---

**© 2026 The Academy Servers Development. All rights reserved.**
