# Introduction

The platform send mail by SMTP. The MailMessage system allow to customize the mail for a given recipient.

**Important classes**: 
 - `MailType` : A type of mail to send
 - `MailMessage` : Store the message of a MailType for each locale. The message has parameters that the platform must replace.
 - `MailService` : Manage mails (configuration / building / sending)

# MailMessage

For each type of mail to send, the `MailMessage` class defines a message for each locale
For each MailMessage, the `MailMessageHTML` table must be filled with HTML message of each supported locale

The message can contains parameters that will be replaced when building the mail. Parameters are surrounded by {}.
**Exemple**: Hi {userName}, you account has been created !

```java
Map<MailParam, String> params = new HashMap<>();
params.put(MailParam.USERNAME, user.getNickname());
sendMail(MailType.FORGOTTEN_PASSWORD, user, requestLocale, params);

```