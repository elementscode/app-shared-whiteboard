![Shared Whiteboard: The list of boards for the signed-in person, each with a preview, its owner, its member count and when it was last edited.](.github/shared-whiteboard.png)

# Shared Whiteboard

An open source shared whiteboard for a team, with sticky notes, pen and shapes, named cursors and undo for each person. Use the shared whiteboard as it is, or ask an AI agent such as Claude Code for each change your team needs.

**[Run the shared whiteboard on your machine](https://elements.dev/apps/shared-whiteboard)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Boards.** Each person sees a list of the boards they made and the boards shared with them, with a preview of each board. A new board starts from a name typed into the list page.
- **Drawing tools.** Draw with the pen, place sticky notes, rectangles, arrows and text, and erase any of them. Each tool has a keyboard shortcut.
- **Colors and line widths.** Pick a color and a line width from the toolbar. Picking a color while a shape is selected changes the color of that shape.
- **Live cursors.** Each person on a board sees the other people's named cursors move, and sees a stroke appear while another person draws it.
- **Undo and redo.** Undo and redo step back through the changes the person made, and leave the changes of other people alone.
- **Share link.** The Share button copies a link to the board. Anyone with an account can open the link and join the board.

## Elements

You continue building the shared whiteboard with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This shared whiteboard is built with these parts of Elements:

- **Live tables.** The shapes on a board are a live table, so a shape one person adds or moves appears on the screens of the other people on the board.
- **Channels.** A channel carries the named cursors, the strokes in progress and the presence avatars between the people on a board.
- **Sign-in and sessions.** Accounts with a name, an email and a password, and a session that keeps the person signed in.
- **RPC functions.** The browser calls server functions directly, such as the functions that create a board and rename it.
- **Migrations.** SQL files define the tables and the sample boards, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
