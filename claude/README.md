# Debbido

Find gaps in your timesheet, correct hours and follow your expenses from Claude.
Connect with your active Debbido account and review the workspace and permissions
on the Debbido sign-in screen. Your organization may need to enable the connector.

Try asking:

- “Which days last week are missing hours?”
- “Show me how to bring Tuesday up to eight hours on the Atlas project.”
- “Which of my expenses have been returned for correction?”
- “Vilka projekt kan jag rapportera tid på idag?”

Time and expenses are personal. Administrators with project permissions can
also search clients and people, create projects and add tasks or members.
A clear request to add time to an empty day can save immediately. Review
proposed corrections before saving. Saving a draft and submitting it for
approval are separate actions. Attach originals in Debbido if Claude cannot
transfer the file. Expense approval and payments stay outside this plugin.

## Data and access

The reporting skill calls Debbido's remote MCP tools at
https://app.debbido.com/mcp. Depending on your request, Claude sends dates,
project and employee details, hours, notes, expense details or original receipt
files. Results can include workspace records, personal time, expense history
and receipt analysis. Reading a receipt uses Debbido's receipt AI.
The plugin has no local scripts or background jobs. Revoke access in
Debbido under Settings → Connections.

[Support](https://debbido.com/support/) · [Privacy](https://debbido.com/privacy/) · [Terms](https://debbido.com/terms/)
