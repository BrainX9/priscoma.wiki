# Sharing and roles

Contracts Manager is made for households: everyone has their own contracts and shares what others should see.

## Roles per object

Every contract, contract partner, category, consumer and payment method has exactly one **owner**:

| Role | May |
|---|---|
| Owner | view, edit, delete, change sharing and owner |
| Editor | view and edit |
| Reader | view |

Cost entries, documents and reminders follow their contract. Superusers may do everything.

To share, open the object and choose **Sharing**: one role per user or group (no access, reader or editor). When you hand over ownership, you automatically stay an editor.

**Several entries at once** (since 0.13.0): in the list of contracts, contract partners, categories, consumers or payment methods, tick the entries and click **Share selection**. Per user and group choose *Unchanged* (default), no access, reader or editor – only what you change is applied. You can also hand all of them over to a new owner. Entries you may not share are skipped. [Details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#users-and-sharing)

## Default groups

| Group | Meaning |
|---|---|
| **Benutzer** | may create own contracts and master data; without it, a user only sees what was shared with them |
| **Alle** | every user is in it; sharing with it makes an object visible to everyone |
| **Administratoren** | may manage users and groups |
| **KI** | may use the [AI assistant](AI-Assistant) |
| **Systemmail** | receives [system emails](Reminders-and-Email#system-emails); managed by administrators |

## Typical setups

- **Shared household budget:** share each contract with **Alle** as reader – everyone sees the totals, only the owner changes the contract.
- **Partner manages it with you:** share the contracts with that person as **editor**.
- **Read-only access for a family member:** create the user without the group *Benutzer* and share the contracts as reader.

## Users

![Administration of users and groups](https://raw.githubusercontent.com/BrainX9/contracts-manager/main/docs/screenshots/admin-groups.png)

Under **Administration › Users** administrators create users with an **email invitation** (the link to choose a password is valid for 7 days), deactivate or delete them. A user who still owns objects can only be deleted after a superuser has transferred them (**Users › Transfer**).

Reference: [Users and sharing](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#users-and-sharing) · [Administration in the web interface](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#administration-in-the-web-interface)
