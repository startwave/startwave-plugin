# Startwave

Startwave finds people and companies, writes emails, runs email campaigns and works the replies. This plugin brings
it into your chat:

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

Your tool uses Startwave as you: anything you can do in Startwave, it can do, except add to your balance, make keys
or change who has access. Disconnect it any time in Startwave, under Settings, then Connected tools.

## What it runs and sends

The plugin runs nothing on your computer: it is the skill's text and the address of Startwave's server. Your tool
talks only to `https://api.startwave.io`, over HTTPS, as you, and sends what each request needs. Startwave keeps your
workspace's data as the privacy policy says: https://startwave.io/privacy.html. Terms:
https://startwave.io/terms.html.

Steps for every tool: https://startwave.io/products/tools. Help: https://startwave.io/support.html or
support@startwave.io.
