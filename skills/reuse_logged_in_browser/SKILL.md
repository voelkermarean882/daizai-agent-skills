# Reuse the Logged-in Browser Window

## Name the session before you start

- Name the browser session the task needs before you open anything, such as the device Chrome on the user PC, the cloud browser, the Simular box, or the phone browser.

- Write the session name and the account it must show in your own record before you act so a later reviewer can see which session you aimed at.

- Ask the user which session to use when the task does not name one and more than one session could hold the login.

- Treat a fresh window that shows a login page as a different session and never treat it as proof that the logged-in window lost its session.

## Reuse the window that holds the login

- Continue the existing browser window that already holds the login and reuse its tab when the work belongs to it.

- Start a new browser window or a new browser task only for unrelated work and never start one to do logged-in work that an open window already covers.

- Drive the already open main Chrome with desktop tools when the task needs an account logged in on the user PC.

- Do not start a browser automation that opens a fresh Chrome with no login for logged-in work because the fresh window has no session and the work will land in the wrong place or not at all.

- Stop and return to the named window when you notice a new window opened and report that the new window is not the session you meant to use.

## Verify the session before you act

- Check the window title, the page address, and the account name or avatar in the window before you type, paste, or send anything.

- Confirm the composer, editor, or account page you see belongs to the session you named and stop when it belongs to another session.

- Look for the exact text or draft in the composer of the named session before you say it is placed there.

- Say which session and window you used and what you saw there when you report the result.

- Say the item is not placed when you cannot see it in the named session and name the session where you actually saw it instead.

## Prove logged out before you ask the user to log in

- Treat one restricted page, one direct link that redirects to a scan or login page, or one failed deep link as a bad entry point and never as proof the account logged out.

- Verify login state through a second independent entry in the same named session, such as the site home, the creator or account platform, or the account profile page, and read the account name or avatar there.

- Continue the work from the entry that works and route around the restricted link when the second entry shows the expected account logged in.

- Ask the user to log in again, scan a code, or send a verification code only after the second entry in the named session also shows no logged in account, and say which entries you checked.

- Stop before you trigger a login, text code, or scan flow when a task lands in a different session than the one you named, because that session may simply never have held the login while the named session still does.

- Return to the named session and recheck there instead of enrolling the wrong session, and only start a login in another session when the user asked for that session to be logged in as a backup.

- Apply the same check in scheduled monitor rounds, where each round tends to re-enter through the same saved link, and record the working entry so later rounds stop retesting the restricted one.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Check the foreground window with the shared desktop safety gate before any mouse, keyboard, or paste action on the user PC.

- Re-read the destination in the same turn before you claim a post, message, or file was delivered.

- Use a script, an agent command, or an API for the task when one exists so no browser window is needed at all.
