+++
# Example project: a template, not a real one. `draft = true` keeps it off the site;
# preview it with `zola serve --drafts`. To add a project, copy this file to
# content/projects/<name>.md, fill it in, and delete the `draft` line.

title = "Example Project"                    # required: card title
description = "A short description of the project."   # required: text under the title
weight = 1                                   # order on /projects: lower numbers show first
draft = true

[extra]
# Everything below is optional. Leave a line out (or comment it) and that part of the card is hidden.

# Logo/icon/banner shown left of the title. Put the image in static/img/; note the leading "/".
logo = "/img/profile.jpg"

# AI tag next to the title: "none" (No AI used), "assisted" (AI-assisted) or "vibecoded" (Vibecoded).
# Leave it out to hide the tag.
ai = "assisted"

# Buttons, always shown in this order: Repository, Website, Docs, then Community.
repo-url = "https://codeberg.org/alienqube/example"
website = "https://example.com"
docs = "https://example.com/docs"

# Icon on the Repository button: "codeberg", "forgejo" or "git" (the default if left out).
# Any file in static/icons/ works, without ".svg".
repo-icon = "forgejo"

# One "Community" button. Pick its icon to match the platform: `icon` = file in static/icons/
# without ".svg" (e.g. "discord", "xmpp"). `name` is read out by screen readers and shown on
# hover ("Community on Discord").
community = { name = "Discord", icon = "discord", url = "https://discord.gg/xxxx" }

# Repo statistics: stars, forks, open issues and open pull requests on the right of the card.
# Two ways to get them (use one). Anything missing shows "N/A": no repo linked, a failed
# fetch, a stat left out, or issues/pull requests turned off on the repo.
#
# 1. Fetched every time the site is built.
#    Codeberg, Forgejo or Gitea API URL: https://<host>/api/v1/repos/<user>/<repo>
# repo-api = "https://codeberg.org/api/v1/repos/forgejo/forgejo"
#
# 2. Typed in by hand (wins over repo-api if both are set).
# Numbers under 10,000 show in full (4821); bigger ones are shortened (12.5k, 125k, 1.2M),
# with the full number on hover.
# stats = { stars = 128734, forks = 12532, issues = 4821, pull-requests = 347 }
+++
