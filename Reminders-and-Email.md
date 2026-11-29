# Reminders and email

![Email reminder before a notice period ends](https://raw.githubusercontent.com/BrainX9/contracts-manager/main/docs/screenshots/reminder.png)

## Before you start

Reminders are sent by email, so a superuser must set up **Administration › Email settings** first (SMTP server, sender, and the **address of the app** for links). **Test** sends an email to your own address before saving. Every user needs an email address under **Settings**. [Details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#smtp-in-the-app)

## Set up a reminder

On the contract page: **Reminder › Set up** (editors of the contract).

- **Remind about:** a **fixed date**, or (since 0.13.0) the **notice period of the contract** – then the date is the last day to cancel, calculated from start date, term and notice period ([Contracts and costs](Contracts-and-Costs#term-and-notice-period)).
- **Reminder date:** only for a fixed date, e.g. the last day to send the cancellation.
- **First email:** 0–180 days before the date; **then every:** days between the emails (1 = daily); **at most:** number of emails (empty = until the date). The form shows the send dates while you type.
- **Reason:** cancellation, contract review or other; **note:** free text for the email.
- **Recipients:** users who may view the contract (the owner is preselected).

**Fixed date:** after the date the reminder switches itself off and is shown as done. For the next year, set a new date.

**Notice period:** the reminder stays active. After an automatic renewal it applies to the next period by itself; while the contract is *notice sent*, *cancelled* or *archived* it waits.

**Example:** the last day to cancel is 30 June. First email 29 days before, then every 7 days, at most 3 emails: you get emails on 1, 8 and 15 June.

Reminders created before 0.13.0 work as before: an email every day from the lead time up to the date.

## When emails are sent

The **worker** sends reminders once a day, by default at 07:00 (changeable in Email settings). Missed days are not caught up. Reminders of archived contracts are not sent. **Administration › Reminders** (superusers) lists all reminders; **Administration › System** shows the last and next run.

## System emails

Since 0.11.0, members of the group **Systemmail** receive system emails:

- **What's new** – after each update, the same summary as the *What's new* window. Versions with only bug fixes send nothing.
- **New version available** – superusers in the group only, once per version, after the daily update check.

Administrators decide who is in the group (Administration › Groups); users cannot join or leave it themselves. On the update to 0.11.0 all superusers and administrators were added; in a new installation, the first administrator. [Details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#system-emails)

Reference: [Reminders](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#reminders)
