# Master data

Master data are the values contracts refer to. You find them in the sidebar under **Master data**.

| Type | Examples | Notes |
|---|---|---|
| Contract partners | insurer, energy supplier, gym | address, contact, customer number, logo, Paperless correspondent ID |
| Categories | *Insurance › Car insurance* | two levels: main category and subcategory |
| Consumers | a person, a car, the household | optional number, e.g. a licence plate |
| Payment methods | PayPal, direct debit | optional icon; four defaults are created on installation |

![Contract partners with logos](https://raw.githubusercontent.com/BrainX9/contracts-manager/main/docs/screenshots/providers.png)

Each entry has an **owner** and can be shared like a contract ([Sharing and roles](Sharing-and-Roles)). The name must be unique per owner. An entry can only be deleted while no contract uses it.

**Tip:** share categories and payment methods that everybody should use with the group **Alle** as readers. Readers can select them in their own contracts.

## Merging duplicates

Over time, the same company often ends up twice – for example *DEVK Versicherungen* and *DEVK Allgemeine Versicherungs-AG*, or one entry per branch. Contracts Manager has no merge button. To merge:

1. Decide which entry to keep.
2. Open the duplicate: its page lists the contracts that use it.
3. Edit each of these contracts and choose the entry you keep.
4. Delete the duplicate once no contract uses it (owner only).

The [AI assistant](AI-Assistant) points out probable duplicates (different legal form, additions, location or spelling) and, before it proposes a new contract partner, category or consumer, looks for a similar existing one. It cannot merge entries itself, because merging deletes one of them.
