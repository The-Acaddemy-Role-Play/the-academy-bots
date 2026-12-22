# TAS RoleSync — Privacy Policy

**Effective Date:** December 21, 2026  
**Operator:** The Academy Servers Development  
**Discord Application ID:** `1562674514679177286`

## 1. Introduction

TAS RoleSync (the **Bot**) is a private Discord application operated exclusively by **The Academy Servers Development (TAS)**.

The Bot operates only in three Discord servers approved by TAS: the Partnered, Ambassador, and Outbreak communities. It refuses commands in any other server, is not listed as a public bot, and cannot be added to servers by the general public.

The Bot keeps designated membership roles consistent across these servers. It:

- compares VIP tier roles (VIP1, VIP2, VIP3) across the three servers and adds a missing tier when two servers agree on it;
- flags VIP tier disagreements for staff review instead of changing them automatically;
- grants the Ambassador Member role to members who hold the Partnered Member role, and removes the Ambassador Pre-Whitelisted role once the Ambassador Member role is present.

This Privacy Policy explains what information the Bot processes, how it is used and stored, how long it is kept, and how you can make a privacy request.

## 2. Information Processed

The Bot processes the following information obtained through Discord:

- **Discord user IDs:** to identify the same member across the participating servers.
- **Display names and usernames:** to identify members in staff previews, audit-channel reports, and conflict exports.
- **Server IDs, role IDs, and each member's roles in the participating servers:** to determine which role changes are needed.
- **Slash-command interactions:** the command used and the Discord user ID of the staff member who ran it, to check authorization and record who started a synchronization.

The Bot does **not** process:

- message content (it uses slash commands only and does not request the Message Content intent);
- presence or activity information (it does not request the Presence intent);
- direct messages, voice data, payment information, or email addresses.

## 3. Discord Gateway Intents

The Bot requests only the **Guilds** and **Server Members** intents.

The Server Members intent is required to retrieve the member list of each participating server with each member's roles. Without it, the Bot cannot tell which members hold the roles it synchronizes. Member lists are retrieved only for the three approved servers and only when a synchronization runs.

## 4. Purposes of Processing

Information is used only to:

- determine and apply the role changes described in Section 1;
- show authorized staff a preview of planned changes before anything is applied;
- record synchronization activity for staff review, auditing, and troubleshooting;
- prevent unauthorized use of the Bot.

Information is not used for advertising, sold, or used for profiling unrelated to role synchronization.

## 5. Data Storage and Retention

**Member lists (memory only).** Member lists and role information are held in the Bot's memory only for the duration of a synchronization run. The Bot does not keep a copy of member lists after a run ends.

**Synchronization log (database).** The Bot records each synchronization run and each action it takes in a private database operated by TAS. Records may include:

- the run type, how it was started (manually or on schedule), the Discord user ID of the staff member who started it, its start and end times, and a summary of counts;
- for each action: the server ID, affected user ID, role ID, action type (for example, grant, removal, skipped, or conflict), result, timestamp, and related details such as the member's display name, role names, and the reason for the action.

**Retention:** At least once a year, TAS deletes synchronization log records that are more than twelve (12) months old. Because this cleanup happens periodically, a record may remain for up to about two years before it is deleted. Records may be deleted sooner on request (see Section 8). Records are kept longer only where needed to investigate a security incident, resolve a dispute, or meet a legal requirement.

**Audit channels and exports (Discord).** The Bot posts summaries of planned and completed changes to staff-only audit channels in the participating servers. These posts mention affected members and roles. When staff request it, the Bot also posts a conflict report (a CSV file listing Discord user ID, display name, and VIP roles in each participating server) to the same staff-only channel. These messages remain in Discord until staff delete them and are subject to Discord's own data practices.

## 6. Access and Sharing

Access to the synchronization log, audit channels, and conflict exports is restricted to authorized TAS personnel and staff of the participating servers who need it for administrative purposes. Access to audit channels is controlled by Discord channel permissions.

Information is transmitted through Discord's API and stored on the hosting and database infrastructure used to operate the Bot.

TAS does not sell personal information or provide it to advertisers or data brokers.

Information may be disclosed when required by applicable law or when reasonably necessary to investigate security incidents, prevent unauthorized access, or protect the integrity of the Bot and the participating communities.

## 7. Security

TAS maintains reasonable technical and administrative safeguards to protect information processed by the Bot, including:

- restricting the Bot to approved servers;
- requiring designated staff roles to run synchronization commands;
- requiring staff confirmation of a preview before changes are applied;
- keeping Bot credentials and database credentials out of the source code and limiting access to authorized personnel.

No online service can guarantee absolute security.

## 8. Your Choices and Requests

You can ask what synchronization records exist about you, or request their deletion:

1. Join the [official support server](https://discord.gg/officermesser).
2. Open the [support ticket channel](https://discord.com/channels/810199864264097843/838081486502494239).
3. Submit a ticket marked as a privacy, access, or deletion request.
4. Provide your Discord user ID if asked, so the relevant records can be found.

TAS may verify that you control the account before disclosing or deleting information. Requests are handled under applicable law, subject to any security or legal retention exceptions. Deleting records held by TAS does not delete data held independently by Discord.

If you leave a participating server, the Bot no longer processes your membership in that server. Existing log records are kept until the retention period in Section 5 ends, unless you request earlier deletion.

## 9. Children's Privacy

The Bot is intended for Discord users who meet the minimum age requirements that apply in their country. It is not directed at children and does not knowingly collect children's personal information contrary to law.

## 10. Third-Party Services

The Bot runs on Discord's platform and API. Discord processes account information independently under the [Discord Privacy Policy](https://discord.com/privacy). The Bot also relies on the hosting and database infrastructure needed to operate it.

## 11. Changes to This Policy

This policy may change when the Bot's functionality, data practices, applicable law, or Discord requirements change. The effective date above will be updated when revisions are published.

## 12. Contact

**Operator:** The Academy Servers Development  
**Support Server:** https://discord.gg/officermesser  
**Support Ticket Channel:** https://discord.com/channels/810199864264097843/838081486502494239

Privacy questions, access requests, and deletion requests can be submitted through the official ticket channel.
