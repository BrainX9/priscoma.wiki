# Reminders and email

![Email reminder before a notice period ends](https://raw.githubusercontent.com/BrainX9/contracts-manager/main/docs/screenshots/reminder.png)

## Before you start

Reminders are sent by email, so a superuser must set up **Administration › Email settings** first (SMTP server, sender, and the **address of the app** for links). **Test** sends an email to your own address before saving. Every user needs an email address under **Settings**. [Details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#smtp-in-the-app)

## Set up a reminder

On the contract page: **Reminder › Set up** (editors of the contract).

- **Reminder date:** the key date, e.g. the last day to send the cancellation.
- **Remind in advance:** 0–60 days. From this many days before the date, an email is sent **every day**, up to and including the date.
- **Reason:** cancellation, contract review or other; **note:** free text for the email.
- **Recipients:** users who may view the contract (you are preselected).

After the date the reminder switches itself off and is shown as done. For the next year, set a new date.

**Example:** a contract can be cancelled with three months' notice to 31 December. Set the reminder date to 30 September and remind 14 days in advance: you get a daily email from 16 September.

## When emails are sent

The **worker** sends reminders once a day, by default at 07:00 (changeable in Email settings). Missed days are not caught up. Reminders of archived contracts are not sent. **Administration › Reminders** (superusers) lists all reminders; **Administration › System** shows the last and next run.

## System emails

Since 0.11.0, members of the group **Systemmail** receive system emails:

- **What's new** – after each update, the same summary as the *What's new* window. Versions with only bug fixes send nothing.
- **New version available** – superusers in the group only, once per version, after the daily update check.

Administrators decide who is in the group (Administration › Groups); users cannot join or leave it themselves. On the update to 0.11.0 all superusers and administrators were added; in a new installation, the first administrator. [Details](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#system-emails)

Reference: [Reminders](https://github.com/BrainX9/contracts-manager/blob/main/docs/configuration.md#reminders)
