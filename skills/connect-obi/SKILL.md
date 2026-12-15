---
name: connect-obi
description: Set up or reconnect Open Brain Institute access when onboarding the plugin, when the user asks to connect OBI, or when OBI tools require authentication. Use the current client's native connection and browser sign-in flow, then verify access with a read-only query.
license: Apache-2.0
---

# Connect Open Brain Institute

The plugin's scientific tools run on the existing OBI service. Authentication
belongs to the host's connection flow and does not require a local terminal.

1. Discover tools exposed by this plugin's OBI connection. Tool names may have
   a client-specific prefix. If `get-default-virtual-lab-and-project` is
   available, call it once without starting a sandbox or scientific computation.
   A successful response verifies access; a plugin listing alone does not.
2. If access requires authentication, use the host's supported Connect or
   Reconnect action for this plugin. Let the user complete OBI sign-in and
   consent in the browser. In ChatGPT, use the registered connection attached to
   Open Brain Institute. In Claude, use the existing `obi` connector.
   If no connection action is available to the agent, direct the user to the
   installed plugin's connection controls and wait for sign-in.
3. After sign-in, refresh tool discovery using the host's supported mechanism
   and repeat the read-only query. If this chat cannot refresh its tools, ask
   the user to start a new chat with the installed plugin. Distinguish sign-in
   completion from verified tool access.
4. If the installed ChatGPT plugin has skills but no registered OBI connection,
   report that the package is incomplete. Its developer must attach the real
   hosted connection. Do not tell every end user to register a separate server.
   If the provider rejects the redirect URI or client, report that exact
   sanitized error so the developer can repair the OAuth registration.

Do not launch a desktop CLI, recreate this skill's helper in a cloud container,
edit client settings, register a global MCP server, or copy credentials between
devices to authenticate. Do not read credential stores or put authorization
links, tokens, secrets, or cookies in responses, files, or scientific logbooks.

After verifying access, return to the user's task. Connection setup itself does
not start scientific compute or spend project credits.
