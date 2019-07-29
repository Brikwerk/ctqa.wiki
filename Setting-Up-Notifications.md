## Table of Contents
+ [Introduction](#introduction)
+ [Setting Up Email-based Reporting](#email_reporting)
  + [Adding an Email Account to Send Reports/Notifications](#adding_email)
  + [Adding Report/Notification Email Recipients](#adding_recipients)
+ [Custom Notifications](#custom_notifications)
  + [Adding Paths to CTQA Hooks](#adding_paths)
  + [Information Emitted by Each Hook](#hook_info)
    + [Daily Hook](#daily_hook)
    + [Weekly Hook](#weekly_hook)
    + [Warning Hook](#warning_hook)
    + [Failure Hook](#failure_hook)

## Introduction <a name="introduction"></a>

CTQA is currently capable of emitting events through two methods:

1. As an email through an Exchange or SMTP account
2. As a Base64 JSON string

The first method involves the simplest setup (registering an existing email account of your choice). The second method enables custom notification systems (Eg: texting reports).

If you're interested in building a custom notification system for CTQA, a good starting point would be the following project: [ctqa-hooks-notifier](https://github.com/Brikwerk/ctqa-hooks-notifier). 

For more information on setting up custom notifications within CTQA, check out the Custom Notifications section on this page.

## Setting Up Email-based Reporting <a name="email_reporting"></a>

---

**DISCLAIMER:** To allow for automated audits and email-based reporting, CTQA stores the sending email account's password in a file within its installation directory. This file *is* encrypted, however, the encryption key is closeby. If you wish to add email-based notifications, please **do not** store your CTQA installation in a public spot.

If the above password policy isn't acceptable, please evaluate the Custom Notifications section.

---

### Adding an Email Account to Send Reports/Notifications <a name="adding_email"></a>

1. Open up the main CTQA GUI and click the notifications button located in the top right corner.

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/1de8dMl.png" alt="CTQA Notifications Button"></a>
</p>

2. A new window should open up with multiple labelled sections. Click the plus button on the section labelled "Email Sender Settings". The window should look similar to what is pictured below.

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/Qg7aLWj.png" alt="CTQA Notifications Button"></a>
</p>

3. Within the Email Sender Settings section, enter the details for the email account you wish to use. Detailed below are what the contents of each entry box should typically be:

    - **Email:** Should contain the email address you wish to use. Eg: test@test.com
    - **Password:** The password for the email account should be entered here.
    - **Email Server Type:** Please choose the type of email account you will be using. SMTP and Exchange accounts are currently supported.

    If you're using an Exchange email account, the next couple settings don't have to be filled in. SMTP accounts must fill in these settings.

    - **Email Server:** The address of the mail server for the email account. Eg: mail.google.com
    - **Email Server Port:** The port for the mail server. Must be a number. Eg: 587

4. After filling in the email account's credentials, it's recommended you test the connection by clicking the "Test Connection to Email" button. If all is successful, a success message will pop up. If the connection was unsuccessful, read the error message and double-check you entered the correct email settings.

    Click the "Save Settings" button and the "Close" button when you're done setting up the account.

### Adding Report/Notification Email Recipients <a name="adding_recipients"></a>

1. Open up the main CTQA GUI and click the notifications button located in the top right corner.

2. The CTQA Notifications Settings window should open up with multiple labelled sections. Click the "+" button beside the settings label "Email Recipients". The panel pictured below should expand.

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/0hsZSaN.png" alt="CTQA Notifications Recipients Panel"></a>
</p>

3. Each section within the email recipients panel can be filled in with the emails of people who would like to recieve the corresponding notifications and events. Here's what each section sends:

    **Daily Reports:** If any reports are generated from the daily CTQA run, they are sent to the recipients on this list.

    **Weekly Reports:** On the Monday of every week, CTQA compiles all reports generated and sends it off to the recipients on this list. The weekly reports can have a separate date range from the daily ones. This can allow for easy submission checks for all submitting machines.

    **Warnings:** If CTQA predicts a drift in the future for a machine, a warning is sent to all recipients on this list.

    **Failures:** If CTQA records a point out-of-bounds, a warning is sent to all recipients on this list.

    **Please Note: Multiple emails must have semicolons between them. An example follows:**

    ```
    email1@test.com; email2@test.com; email3@test.com
    ```

4. After you've input all relevant recipients, click the "Save Settings" button located in the lower left area of the window. CTQA can now be closed.

## Custom Notifications <a name="custom_notifications"></a>

CTQA enables custom notifications through usage of four hooks (daily, weekly, warning, and failure hooks). Each hook takes in a list of paths. Upon an event or notification, the activated hook executes each path, passing a raw version of the notification or event as an argument. The raw version of the notification or event takes the form of a base64 JSON string.

### Adding Paths to CTQA Hooks <a name="adding_paths"></a>

1. Open up the main CTQA GUI and click the notifications button located in the top right corner.

2. The CTQA Notifications Settings window should open up with multiple labelled sections. Click the "+" button beside the settings label "Hook Settings". The panel pictured below should expand.

<p align="center">
  <a href="" rel="noopener">
 <img src="https://i.imgur.com/vNLvhk2.png" alt="CTQA Notifications Hooks Panel"></a>
</p>

3. Each section within the hook settings panel can be filled in with paths to executables. Each hook emits the same type of information as the above email recipient notifications and events. 

    Paths are separated by a semicolon. Eg:

    ```
    C:\\Path\\to\\Executable.exe; D:\\Second\\Path\\To\\Executable.exe
    ```

### Information Emitted by Each Hook <a name="hook_info"></a>

### **Daily Hook** <a name="daily_hook"></a>

---

What's in the notification:
- A list of paths to the changed daily reports

An example of what an execution would look like:
```
C:\\Path\\To\\Executable.exe "WyIuL3Rlc3QvZ3JhcGgucG5nIl0=" daily
```

Base64 JSON Decoded:
```
["./test/graph.png"]
```

### **Weekly Hook** <a name="weekly_hook"></a>

---

What's in the notification:
- A list of paths to all the reports generated by CTQA

An example of what an execution would look like:
```
C:\\Path\\To\\Executable.exe "WyIuL3Rlc3QvZ3JhcGgucG5nIl0=" weekly
```

Base64 JSON Decoded:
```
["./test/graph.png"]
```

### **Warning Hook** <a name="warning_hook"></a>

---

What's in the event:
- What type of event it is (warning or failure)
- How many days ahead CTQA looked to generated this prediction
- The region of interest value
- The corresponding machine's report location

An example of what an execution would look like:
```
C:\\Path\\To\\Executable.exe "eyJ0eXBlIjogIndhcm5pbmciLCAiZm9yZWNhc3REYXlzIjogNjAsICJyb2lWYWx1ZSI6IDQuODQ0NjE2Mjk5ODAwNjkxLCAicmVwb3J0TG9jYXRpb24iOiAiLi90ZXN0L2dyYXBoLnBuZyJ9" warning
```

Base64 JSON Decoded:
```
{
  "type": "warning",
  "forecastDays": 60,
  "roiValue": 4.844616299800691,
  "reportLocation": "./test/graph.png"
}
```

### **Failure Hook** <a name="failure_hook"></a>

---

What's in the event:
- What type of event it is (warning or failure)
- The region of interest value
- The corresponding machine's report location

An example of what an execution would look like:
```
C:\\Path\\To\\Executable.exe "eyJ0eXBlIjogImZhaWx1cmUiLCAicm9pVmFsdWUiOiA0Ljg0NDYxNjI5OTgwMDY5MSwgInJlcG9ydExvY2F0aW9uIjogIi4vdGVzdC9ncmFwaC5wbmcifQ==" failure
```

Base64 JSON Decoded:
```
{
  "type": "failure",
  "roiValue": 4.844616299800691,
  "reportLocation": "./test/graph.png"
}
```

## Other Resources: <a name="other_resources"></a>

- [The CTQA Hook Notifer Example Project](https://github.com/Brikwerk/ctqa-hooks-notifier)