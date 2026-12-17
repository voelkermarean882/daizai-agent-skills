# Xiaohongshu Card Redesign

## Change the layout first

- Treat a request for a different layout as a request to change composition, grid, hierarchy and reading path.

- Change the placement, size order and visual weight of the main title, the supporting text and the image on each card before you change any colour.

- Do not present a palette change as a redesign because a new colour on the same grid leaves the layout unchanged.

- Keep the DAIZAI footer on every card and keep the standing reference standard in mind when you judge premium feel.

- Put every structural change in the restructure script for that set and run it, because direct edits to index.html are washed away when fill.py regenerates the file.

- Set `flex:none` on every image block so the flex layout cannot crush an image when the card content grows tight.

## Check every card before you show it

- Check each card on its own for hierarchy, with the main title clearly dominant and the subtitle smaller and dimmer than the title.

- Give every card an image and balance the image heights across the set so no card reads as text only while another reads as image only.

- Measure each rendered card with `getBoundingClientRect` and fix any overflow, crushed image or text that runs past its band before you show the set.

- Read the rendered cards as a viewer and confirm the eye moves through a clear order on each card instead of landing on competing elements.

- Keep the card count and the project facts unchanged while you redesign, because a new layout must not invent numbers or drop a required point.

## Stop guessing after two misses

- Present one layout direction at a time and name the layout change you made in one plain sentence for each card.

- Stop producing a new variant after the second rejection in the same round and ask the user for a reference image or a reference direction instead of guessing a third variant.

- Do not repeat a rejected palette or a rejected grid in the next variant, because repeating a rejected direction wastes a round.

- Keep the best version the user called decent as the fallback and do not replace it with an untested variant without saying so.

- Wait for the user decision when a platform rejection or a dead link gates the line, because a redesign cannot clear a decision that belongs to the user.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask for a reference image after two misses instead of producing another guessed variant.

- Use the Guizang social card skill for production recipes and layout structures when you start a new set from scratch.

- Show the fallback version the user called decent alongside a new direction so the user can compare them directly.
