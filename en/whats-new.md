Editor changes by version, newest first. After an update the editor
shows the section of its new version once, in the "What's new" window.

> [!TIP]
> Turn the window off with "Don't show again" or in
> "Settings → General → What's new after updates". The same switch
> turns it back on.

## 1.7.3

The bundled packet checker `a7dbojs` is updated to 1.9.0.

- **Rename a class with one command.** `a7dbojs rename-class --in . --old-name Group --new-name Item`
  renames the class's file pair and every reference to it in the packet, keeping the class and
  member ids. Either every file is written or none.
- **Renaming a type in the editor** no longer confuses descendants: their `.dbo` used to keep
  the old base, and the next check took the rename for a change of base.
- **`.dbo` gets more on save.** It records the base class (`extra.baseClass`), and the source
  file name (`sourceFile`) always follows the `.js`. The first save of a packet whose `.dbo` were
  written by an older version shows these edits as changes; that is expected.
- **Stricter checks.** Server reserved words are refused as names; a `.dbo` broken by a manual
  git merge is not read until fixed; changing `extends` checks the descendants.

## 1.7.2

- **Two new themes.** Fathom is dark: deep petrol with a copper accent. Vellum
  is light: milky paper and ink blue. Pick a theme in "Settings → Theme", which
  now checks the current one, on the "Settings → Settings… → Appearance" tab, or
  in the command palette (`Ctrl+K`). Code highlighting in the editor follows the
  chosen theme.
- **Instant blame.** The line with the caret shows, in grey at its end, who
  changed it last, when and in which commit. The note appears as soon as the
  caret reaches the line and hides while you type. Hover it for details, click
  it for a commit card with the full message and a "Show changes" button. The author also
  shows on the right of the status bar. Turn it off in the "View" menu or in
  "Settings → Settings… → Editor".
- **Blame whole file.** A column with the author of every line beside the line
  numbers, for when you need the whole file. Toggle it for the current file in
  "View → Blame Whole File".
- **Deleting lines no longer lags.** Delete at the end of a long line used to
  stall noticeably, especially with the file open in two panes.

## 1.7.1

- **A clear message when a token is missing.** If repositories moved to another
  server and you have no access to it, the editor names the server and offers an
  "Open Git settings" button. The message stays until the problem is solved. A
  wrong token gets its own message.
- **Switching right after you enter a token.** Once you save a token in the
  settings, the editor retries moving the repositories to their new address, with
  no restart. Update their contents with "Pull all changes".
- **An honest pull summary.** If some repositories were pulled from their old
  address, the log says how many.

## 1.7.0

- **GitLab alongside GitHub.** The editor works with several git servers at
  once. Set a token per server in "Settings → Git → Server tokens"; it works
  in both SSH and HTTPS modes.
- **Moved repositories.** When the configuration manifest gives a packet an
  address on another server with the same repository name, the editor
  re-points the clone's `origin` when the configuration opens and on bulk
  pull. It switches only if the new address answers; otherwise the clone
  stays on the old server and the log shows a warning. Other projects and
  forks are left alone.
- **WD widget blocks.** `a7dbojs` accepts nested widgets for the v26 server,
  such as `body: Circle { radius: this.size / 2; }`. Packets without blocks
  are unaffected: their `.dbo` does not change.
- **Type review.**
  - Removing a member no longer fails with "member not found".
  - Decisions are applied by uid and as a whole: on an error the files go
    back to their original state.
  - Unanswered members stop the changes from being applied.
  - A field moved to the parent keeps its uid.
  - Changing `extends` also checks descendants, and a descendant's issue is
    shown once, on its own file.
- **Renaming a type.** Every reference in all packets of the configuration
  is updated, along with `.dbo` and `packet.yaml`. Open documents are saved
  first.

- **Clones are safe.** A packet folder with commits but no `packet.yaml` is
  no longer deleted and downloaded again. The editor leaves it as is and
  reports an error.

## 1.6.0

- **Descendants are pushed to the A7/19 server.** The A7/19 server does
  not update descendants when their base type changes. Now a push to
  the A7/19 server sends the type together with all its descendants
  from every packet of the configuration, parents first. Pushing a type
  sends the type and its descendants in one request. When a packet is
  pushed, descendants from other packets follow as separate rows in
  the push status window.
- Ancestors are not added. Descendants are not sent to the v26 server:
  it rebuilds them itself.
- The switch is "Settings → General → Push → Push descendants with a
  type". It is on by default.

> [!WARNING]
> Moving a field between a parent and a descendant loses that field's
> values on the A7/19 server. If a descendant has no uid (no `.dbo`),
> the push fails and the message names that type.

- **"What's new" window.** After an update the editor shows once what
  changed in the new version. The text comes from this help article,
  so without a network the window appears on the next start. The full
  change history is under "Help → What's New".
