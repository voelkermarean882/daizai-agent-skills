# Platform Sync Preflight

## List the images and the paragraphs they illustrate

- Open the platform version markdown file that will be synced and list every image line with its line number.

- List every substantive paragraph in the same file and count them in order.

- Treat a line as a substantive paragraph only when it is body text.

- Exclude an image line from the substantive count.

- Exclude a caption line that starts with the caption marker from the substantive count.

- Exclude the signoff line from the substantive count.

- Exclude a blank line and a standalone address line from the substantive count.

- For each image write down the one substantive paragraph it illustrates and confirm the image line sits directly after that paragraph.

## Apply the fail rules

- Treat the draft as failed when an image has no substantive paragraph it illustrates.

- Treat the draft as failed when an image does not sit directly after the paragraph it illustrates.

- Treat the draft as failed when the draft has at least two images and every image sits inside a single third of the substantive paragraphs.

- Treat the draft as failed when two or more images sit after the final substantive paragraph.

- Treat the draft as passed only when every image sits directly after the paragraph it illustrates and the images are not piled after the final paragraph and, when the draft has at least two images, the images are not confined to one third.

- Do not pass a draft only because its image count is correct because a correct count does not prove a correct layout.

- Run this skill before every Zhihu, Toutiao and WeChat sync because the platform typesetting checklists count images only.

## Fix a failed layout and verify it before you sync

- Move each image to directly after the paragraph it illustrates instead of moving only the last image.

- Re-read the file after the move and list the image line numbers and the paragraph each image illustrates again.

- Do not sync a draft that still fails any rule.

- Open the synced draft in the platform editor and confirm that pictures appear between paragraphs in the same order as the source file.

- Stop and re-layout the source file when the editor shows every picture at the end even when the source file looked correct because the sync may have reordered the content.

- Publish only after the editor layout matches the source layout.

- Record the image positions and the rule results in the publishing record for that article so a later reviewer can see the check ran.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Run this check at draft time as well as at sync time so a misplaced image is caught while the writer still has the source open.

- Apply the same check to every platform version from one mother draft because a layout error in one version does not stay in that version.
