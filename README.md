# Weeny Cloud for Cursor

Build and host apps on your own persistent Linux server from Cursor. Weeny Cloud starts
free, with no credit card: seven days at 4GB when a trial place is available,
then 1GB free hosting. Free servers sleep when idle. Admission depends on capacity;
when a trial is unavailable Weeny Cloud can offer a free server, otherwise a waiting request.
Your AI provider's charges and limits apply separately.

This package connects directly to `https://weeny.cloud/mcp` using Streamable HTTP
and browser OAuth. You do not need an API key or a local MCP process.

## Install

Until a marketplace listing is approved, add the following to Cursor's MCP config:

```json
{
  "mcpServers": {
    "weeny": { "url": "https://weeny.cloud/mcp" }
  }
}
```

Complete browser sign-in and approve the connection when Cursor asks.
Use [Weeny Cloud’s connection guides](https://weeny.cloud/connect) for chat assistants.

## First app

Ask: "Use Weeny Cloud to build a habit tracker that saves my habits between visits.
Deploy it and give me the working HTTPS link. Ask before creating my server."

Weeny Cloud gives your agent a shell, app deployment, HTTPS, persistent storage, logs,
and rollback. A first server normally takes about two minutes to provision. Your
agent works in `/workspace/<app>` on the remote server. For a project already on
your laptop, [the Weeny Cloud CLI](https://weeny.cloud/use-with) also supports local
editing followed by deployment.

## Access and support

The shell can run arbitrary commands, including deleting data, on your server.
Only connect an assistant you trust to operate it. Review requested actions in
your client. Disconnect through the client's connector settings.

- [Documentation](https://weeny.cloud/docs)
- [Pricing](https://weeny.cloud/pricing)
- [Privacy policy](https://weeny.cloud/privacy)
- [Terms](https://weeny.cloud/terms)
- [Support](https://weeny.cloud/support)

## License

The standalone plugin is available under the [MIT License](LICENSE).
