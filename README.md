# Family Vault and Estate Planner

**A private place on your own PC for your family's passwords and accounts, and a guided estate plan for the people you love.**

Family Vault and Estate Planner is a free Windows app for households. Your vault stays on your computer. The app contacts GitHub to check for updates and download files you request.

## What it does

- **Keeps your passwords and accounts safe.** Each family member has their own vault. You can share an entry with someone else in the family, and the app reminds you about renewals and recurring payments.
- **Helps you plan for the unexpected.** A step-by-step questionnaire walks you through your will, insurance, bank accounts, bills, digital accounts, your employer, who to contact, and your wishes. Couples can work on one plan together.
- **Prints a binder for your safe.** Print the whole plan, with revision numbers, so a paper copy is ready when it's needed. The app tells you when the printed copy is out of date.
- **Gives your family a way in.** Emergency contacts can ask for access after a waiting period you choose, and an executor checklist helps work through what needs to be cancelled, transferred or claimed.

## What's new

**Version 1.1.0 (24 December 2026): more of what you save is encrypted**

- Everything you type about an account is now encrypted, including its name, website and user name. So are the amounts in your estate plan.
- Already using the app? Open **About → Check now** and install the update. Your accounts and plans stay where they are and are converted by themselves.
- After updating, ask everyone in the family to sign in once and close the app. Then make a new backup, check that it's there, and delete the older ones, also on USB sticks. Older backups still show account names and amounts, but never passwords.
- Don't go back to version 1.0 afterwards. It can't open the updated project.

**Version 1.0.1 (23 December 2026):** signing out from the Settings page works again.

The [releases page](https://github.com/family-vault-app/FamilyVault-Releases/releases) has the full notes for every version.

## Download

1. Open the [latest release](https://github.com/family-vault-app/FamilyVault-Releases/releases/latest).
2. Download **FamilyVaultEstatePlanner-Setup-*version*.exe** (the installer).
   - The **.zip** is only for a trusted Windows account, such as a separate recovery practice. Its program files are not
     protected from another person or process using that Windows account, so do not use it as the shared live vault.
3. Verify the download before opening it. The Getting Started and Setup and Recovery guides come with the app.

You'll need Windows 10 or 11 (64-bit). The app uses Microsoft's free WebView2 runtime, which most PCs already have; if yours doesn't, the installer gets it from Microsoft for you.

## Installing

1. Check the file first: compare its SHA-256 fingerprint (see below) with the one the person who gave you the app tells you by phone, text or in person. If they're different, stop.
2. Run the installer. Windows may show **Windows protected your PC**, as it does for most new apps. If the fingerprint matched, click **More info**, then **Run anyway**. If Windows or your antivirus says the file is harmful, stop and ask that person. Then click **Yes** for administrator approval.
3. Start **Family Vault and Estate Planner** from the Start menu. A short **Before you start** note explains how the app works. Then you create the first account and print your **recovery code**: keep it with your important papers.

## Updates

Open **About → Check now**. Choose **Save and verify** for the installer or portable ZIP. Keep the original filename; the app checks that the file is genuine before saving it. Back up and close the app, then run the installer. If checking fails, try later or ask the person who gave you the app.

## Your information

- Your information stays on your own PC, in a private folder of your Windows account. You can also share one family project with other Windows accounts on the same PC. What you save about your accounts is encrypted, and so are the text and amounts of your estate plan.
- Back it up: the app makes automatic backups, and can also copy them to a USB stick or another folder you choose.
- Keep your printed recovery code safe. Without it, a forgotten administrator password can't be recovered.
- This app is a personal organizer. It is not legal, financial or tax advice.

## Checking your download

1. Open **Windows PowerShell** from the Start menu.
2. Type `Get-FileHash` and a space, drag the downloaded file onto the window, and press Enter.
3. Compare the whole SHA-256 code with the one the person who gave you the app told you. Capital or small letters don't matter. If the codes are different, don't open the file.

## Licence

Free for personal and household use, and free to share with friends: please pass it on unchanged and never sell it. It comes as is, without warranty. The full licence is in `LICENSE.txt`, inside the app's folder and on the app's **About** page.

Copyright (c) 2026 Benji Kidmose.

## Help

Questions? Ask the person who gave you the app. Inside the app, the **?** button on each screen explains that screen.
