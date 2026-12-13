# GratitudeOps

![GratitudeOps banner](docs/screenshots/GratitudeOps-GitHub-Banner.png)

**Remember who showed up for you, and make it easier to show up for someone else.**

*Community is infrastructure.* A project by Aqueelah Emanuel, founder of **AQ’S CORNER LLC**.

## Why I built it

After I lost my job, people showed up for me and my business in different ways. Some made introductions or shared their time. Others put their reputation on the line for me or spoke up when I wasn’t in the room. I built GratitudeOps to remember what people did and think about how I might return that support when I’m able.

## See how it works

Imagine a former colleague introduces you to a prospective client. In GratitudeOps, you can add that person by name or alias, then log the introduction as a support event. Later, you can look back at what they did and decide for yourself whether there’s someone you could introduce them to.

![Terminal menu with options to add and view people and support events](docs/screenshots/sample_menu.png)

GratitudeOps records people and support events. It doesn’t send messages, sync contacts, or track follow-ups for you.

## Run it locally

You’ll need Python 3 and a terminal. No additional Python packages are required. Download this repository or clone it, then run:

```bash
git clone https://github.com/CybersecurityMom/gratitudeops.git
cd gratitudeops
python3 gratitudeops.py
```

Choose **Add a person**, then **Add a support event**. To try it without opening your usual database, you can use a separate file (macOS or Linux):

```bash
GRATITUDEOPS_DB=gratitudeops_demo.db python3 gratitudeops.py
```

Try it with fictional entries first.

## Your data stays on your computer

The app runs offline and saves entries in a local SQLite file called `gratitudeops_local.db` by default. It does not encrypt the file by default. Use aliases when you can, skip contact details you don’t need, and don’t upload or share the database file. The repository’s `.gitignore` helps keep `.db` files out of commits, but it isn’t a substitute for checking what you share.

Read the [responsible-use notes](RESPONSIBLE_USE.md) before storing real information. You can fork the public code; keep the attribution and leave your personal database out of the fork.
