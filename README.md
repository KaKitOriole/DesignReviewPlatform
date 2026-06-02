# DesignReviewPlatform

A Design Review Platform used for tracking new design reviews.

UI is server-served HTML (every reviewer opens the same URL and edits the latest
state). Backend is Python (FastAPI + Jinja2), storage is SharePoint via Microsoft
Graph, authentication is Microsoft Entra (Azure AD), email via Microsoft Graph
`/sendMail`, and review summaries are generated with Azure OpenAI.

> Scaffolding is being added via an automated pull request.
