+++
# Example download: a template, not a real one. `draft = true` keeps it off the site;
# preview it with `zola serve --drafts`. To add a download, copy this file to
# content/downloads/<name>.md, fill it in, and delete the `draft` line.

title = "Example ISO"                        # required: card title
description = "What the file is and why someone would want it. Can be a few sentences long."   # required
weight = 1                                   # order on /downloads: lower numbers show first
draft = true

[extra]
# Everything below is optional. Leave a line out (or comment it) and that tag/button is hidden.

# "Download" button. A file you host: put it in static/files/ and use "/files/<name>",
# or (better for big files) any URL on your server or elsewhere.
download = "/files/example.iso"

# "Magnet" button: a magnet link for torrent clients.
magnet = "magnet:?xt=urn:btih:0000000000000000000000000000000000000000&dn=example.iso"

# "Source" button: where the file comes from (repo, upstream release page...).
source = "https://codeberg.org/alienqube/example"

# Size tag, shown next to the title. Free text.
size = "1.2 GiB"

# Short warning tag next to the size: a few words max.
warning = "Unofficial build"

# Longer warning, shown between the description and the buttons.
warning-details = "This build is not signed by upstream. Verify the sha256 against the source repo before flashing it to a device, and keep a backup of your current system."

# Checksum shown above the buttons, so people can verify the file (`sha256sum <file>`).
sha256 = "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
+++
