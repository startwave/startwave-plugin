# Startwave

Find B2B leads and turn them into email campaigns. Review drafts, track replies and see which prospects are
interested. This plugin brings Startwave's sales prospecting, B2B lead generation, email outreach, campaign management
and reply tracking into your chat:

- **Startwave's server** (`https://api.startwave.io/mcp`): your tool signs in to Startwave in your browser, with no key
  to paste, and then works as you, with your permissions.
- **The Startwave skill**: how to use Startwave well. It starts from where your workspace stands, reads the exact
  steps for each job, shows you what will happen and what it costs, and checks with you before anything launches,
  sends or spends money.

## Install

Claude Code:

```sh
claude plugin install startwave --marketplace https://startwave.io/plugin/marketplace.json
```

Then run `/mcp`, pick the Startwave server and choose Authenticate; your browser opens to sign in.

Claude (web and desktop) and Cowork: download https://startwave.io/plugin/startwave.zip, then open Customize,
Plugins, Add, Upload plugin, and choose the file.

## Use

Ask in your own words, for example: "Set up Startwave for my business. Propose who to email and write the first
emails. Check with me before anything launches, sends or costs money." Run `/startwave:startwave` to load the skill
yourself.

Your tool uses Startwave as you: anything you can do in Startwave, it can do, except add funds, save cards or change
automatic top-up (those stay in the Startwave app), make keys or change who has access. Disconnect it any time in
Startwave, under Settings, then Connected tools.

## What it runs and sends

The plugin runs nothing on your computer: it is the skill's text and the address of Startwave's server. Your tool
talks only to `https://api.startwave.io`, over HTTPS, as you, and sends what each request needs. Startwave keeps your
workspace's data as the privacy policy says: https://startwave.io/privacy.html. Terms:
https://startwave.io/terms.html.

## The people in Startwave's data, and opt-outs

- **Where the data comes from:** Startwave's business data holds professional information about people in their
  working roles (name, job title, employer, work email, work phone, professional profile and work location). It comes
  only from publicly available sources on the open web, which Startwave collects and hosts itself (no data bought or
  licensed from other companies), and email addresses are checked before they are offered.
- **Why Startwave may hold it (legal basis):** it is used only so businesses can find and contact people about their
  work (business-to-business outreach). Startwave relies on its and its customers' legitimate interests in
  business-to-business communication (for people in the EU and UK, Article 6(1)(f) of the GDPR), and anyone can
  object at any time. Startwave is registered as a data broker in California.
- **How a listed person gets removed:** removing a public page and removing the data are two different requests.
  Anyone can remove their public page at https://startwave.io/remove. To see, correct or delete what Startwave holds
  about them, and have Startwave stop offering it, they write to joe@startwave.io. Startwave keeps a minimal record of
  the request so they are not added back.
- **How opt-outs are honoured:** every campaign email names the sender's business and ends with a line saying how to
  opt out: reply "stop", "unsubscribe" or "remove me". Each opt-out is recorded automatically on the sending
  workspace's suppression list, which only grows: an opted-out address is never emailed again by that workspace, even
  if it is imported again. Bounces and complaints are recorded so that undeliverable or unwanted addresses are not
  contacted again. A person can also write to joe@startwave.io to opt out or to ask which workspace contacted them.

Full details: https://startwave.io/privacy.html (sections "People in Startwave's business data" and "People who
receive Startwave email").

Steps for every tool: https://startwave.io/products/tools. Help: https://startwave.io/support.html or
support@startwave.io.
