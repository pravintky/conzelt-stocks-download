# Intelligent Investor — setup guide

Intelligent Investor is a Windows app for following Indian shares and mutual funds: your portfolio with live prices and
net P&L after broker charges, SIPs, IPOs, research and alerts. **Each person installs it on their own laptop
and has their own portfolio there.** Nobody else can see it. (Until December 2026 the app was called
**Stocks**; its data folder still has that name.)

*Designed & developed by R. Pravin · Property of CONZELT GROUP*

---

## 1. Install

**You need:** Windows 10 or 11, an internet connection, and about 1 GB of free space. No admin rights are needed.

1. Download **Intelligent-Investor-Setup.exe** from the newest release on this page (**Releases**, on the right).
2. Run it. Windows may say *"Windows protected your PC"* because the file isn't code-signed: click
   **More info**, then **Run anyway**.
3. Open **Intelligent Investor** from the desktop or the Start menu. The first start takes about a minute while the app
   downloads the list of NSE and BSE shares.

## 2. First start: create your login

The app opens with **Create your login**. Nothing else opens until you have one.

- **Your name** is shown in the sidebar and on your backups. Saving it also gives you a **person ID**
  (like `3F9K-2M7Q`), which tells your backups apart from anyone else's, even someone with the same name.
- **Your email and mobile number** are your login ID: you sign in with **either one**.
  The email is where a code goes if you forget your password.
- **A password** of 8 or more characters, with at least one letter and one digit.
- A **recovery code** (like `ABCD-EFGH-JKLM`) is shown once. **Write it down** and keep it safe.

**New laptop, or the old one was formatted?** Don't create a new login: click
**Restore my data from my cloud backup first** on that screen (see section 8).

Then Home shows a **Set up this app** card:

- **Your usual broker** is picked first when you add a share, and each share can still have its own broker.
  It is locked: click 🔒, pick, then **Yes, change**.
- Under **Portfolio → Broker charges**, set your **demat account-opened date**, so yearly account charges
  are counted from the right day.

Click **Hide this card** when you're done.

## 3. Your login

Each time the app opens, sign in with your **email or mobile number** and your **password**.
**🔒 Sign out** in the sidebar signs out at once.

Under **Settings → Profile & login** you can:

- **change your login** (a new email or mobile number): type your password, then **Yes, change**;
- **change your password**;
- **make a new recovery code** (the old one stops working);
- **confirm your email**: **Send me a test code** emails you a 6-digit code; type it back.

**Forgot your password?** On the sign-in screen, open **Forgot your password or your login?**:

- **Email me a code:** type your email or mobile number. A 6-digit code goes to **your login email** and works
  for 10 minutes (at most 3 codes in 30 minutes). Type it with a new password.
  The app sends it through the Gmail saved under **Email & imports** (section 4). On a new laptop without
  it, you can type your Gmail **app password** once to send the code; it is not saved.
- **Use my recovery code:** type the code you wrote down and a new password. You get a new recovery code.
- **Lost the recovery code too, and no email arrives?** Close the app, delete the file `app_lock.json` in
  `%APPDATA%\Stocks`, and open the app again. It opens with all your data and asks you to create a new login.

The login keeps others out of the app window, but it doesn't encrypt your files. Your Windows login
protects those, so use a Windows password and turn on **Device encryption** (Windows Settings → Privacy &
security).

**Updating from a version with a PIN:** the app asks for your PIN once more, then for your new login.
All your data stays.

**🌙 Night vision** in the sidebar sets the look: **Day** (white), **Night** (dark grey, easier on the eyes at
night) or **Auto** (Night from 7 pm to 7 am by the laptop's clock). The look changes at once, without
reloading: nothing you're typing or running is interrupted. On Auto it changes at 7 pm and 7 am, waiting
only while you're typing. The app opens in your chosen look next time too.

## 4. Your contract notes by email (optional)

Under **Settings → Email & imports**, save **your own** mailbox. For Gmail, use an **app password**:
Google Account → Security → 2-Step Verification → App passwords. New contract notes are then added by
themselves.

- Save your **PAN** there too: brokers lock contract notes with it. It stays encrypted on your laptop.
- **To change the mailbox or app password:** use **Change the mailbox or app password**.
  **Remove the mailbox** stops it. SIP reminder emails go to the same mailbox.
- You can also upload broker files on **Portfolio → 📥 Import contract notes and broker reports**.

## 5. Your own cloud backup (strongly advised)

Without a backup, a lost or formatted laptop means your portfolio is gone. Each person uses **their own**
Amazon Web Services (AWS) account; it costs a few rupees a month.

1. In the **AWS console**, go to **S3 → Create bucket**. Choose region *Asia Pacific (Mumbai) ap-south-1*, keep
   **Block all public access** on, and turn **Bucket versioning** on.
2. Go to **IAM → Users → Create user** (for example `stocks-backup`, with no console access). Add this inline
   policy, putting your bucket's name in place of `YOUR-BUCKET`:
   ```json
   {"Version": "2012-10-17", "Statement": [
     {"Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::YOUR-BUCKET",
      "Condition": {"StringLike": {"s3:prefix": ["stocks/*"]}}},
     {"Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::YOUR-BUCKET/stocks/*"}]}
   ```
3. Open the user → **Security credentials → Create access key** → *Application running outside AWS*.
4. In the app, go to **Settings → Backup & restore** and enter the two key values, the bucket name and the
   folder `stocks`, then click **Connect**.

From then on, the app backs up whenever your data changes, and every day at 9 PM even when it's closed.
The backup holds your portfolio, sales, SIPs, settings, saved research, the broker files you uploaded and
your login (your email and mobile, and a scrambled check of your password: never the password itself).
It doesn't hold your keys, your mailbox app password or your PAN.

- **To change the key:** create a new access key in IAM, then go to **Backup & restore → Change bucket or
  key → Use a new access key**. Then deactivate the old key in IAM.

## 6. Research engine key (optional)

Research reports and the deep review of picks need a research engine key, and they cost a little per run,
within the budget you set. **Ask R. Pravin how to get a key.** Everything else in the app works without one.

- Enter it under **Settings → Backup & restore → Research engine keys**.
- **To change it,** type the new key there; it replaces the old one. **Remove** takes it off the laptop.
  The key is never backed up.

## 7. Updates

When a new version is out, the sidebar shows **🆕 Version … is available**. Click **Install update**, then
**Yes**. The app backs up to your cloud (if connected), downloads and checks the new version, closes,
installs, and opens again by itself: about 5 minutes in all. While it installs, a small
**Intelligent Investor is updating** window shows the progress; please don't open the app until it has opened by
itself.
Your data stays.

## 8. Laptop lost or formatted

**On the new laptop:**

1. Install the app (step 1).
2. In AWS, create a **new access key** for your backup user (step 5.3).
3. On **Create your login**, click **Restore my data from my cloud backup first**. Connect with that key,
   pick the newest backup, and click **Yes, restore**.
4. **Sign in with the same email or mobile number and password** as before: your login came back with
   the backup. Forgot the password? Use your recovery code, or have a code emailed (section 3).
5. Enter your mailbox app password, PAN and research engine key again; they are never backed up.

Always restore into the newest version of the app (step 1 downloads it). An older version can open newer data
but doesn't know what was added since: for example, it treats a daily or weekly SIP as a monthly one and
doesn't show share or ETF SIPs.

**If the laptop was lost or stolen, also on the same day:**

- deactivate the old AWS access key (IAM → your backup user → Security credentials);
- delete the Gmail app password the app used;
- replace the research engine key.

## 9. A good place to start

Open **Shares → Graham long-term**. It checks every company the app has read against the rules of Benjamin Graham's book
*The Intelligent Investor*: is the company sound, and is the price fair? The same page grades the shares you own, compares
shares with safe money, and shows how many years of monthly saving reach ₹1 crore. Its last tab, **The method**, explains the
rules and has a free 4-page guide (PDF) that you can send to anyone: it names no shares.

On a new laptop the list is empty until the app has read some companies. Open a few shares on **Stock detail**, or press
**Update data → Update Nifty 500** on **Screener** (free; 30–60 minutes, and you can keep using the app).

**A word you don't know?** Open **Dictionary** in the top menu and type it: PE, ROCE, NAV, stop loss, bonus. It explains
more than 370 words about shares, ratios, valuation, charts, funds, SIPs, bonds, IPOs and tax in simple English, and works
without internet. A button opens the same word on Investopedia or in a web search.

---

*Designed & developed by R. Pravin · Property of CONZELT GROUP · © 2026 · All rights reserved*
