<p align="center">
  <a href="https://magpiedb.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./logo-dark.svg">
      <img alt="Magpie" src="./logo-light.svg" height="38">
    </picture>
  </a>
</p>

<p align="center"><b>The open-source trace store for AI agents.</b></p>

<p align="center">
  <a href="https://docs.magpiedb.com/quickstart">Quickstart</a> ·
  <a href="https://docs.magpiedb.com">Docs</a> ·
  <a href="https://magpiedb.com">Website</a>
</p>

Magpie keeps every prompt, reply and tool call of your agents. One engine answers three kinds of questions:

- **Search**: find a word or a phrase in every prompt and reply.
- **Whole traces**: "a tool failed, and model X ran in another step of the same run".
- **Sums**: tokens, cost, errors and p95 time per model, user or hour.

Use it as a library inside your app (Rust, Node.js, Python), or run `magpie-server` and send it OpenTelemetry. AI agents can read the traces through MCP. A store is one folder of files, on disk or on S3.

Start with the [Quickstart](https://docs.magpiedb.com/quickstart). The code is in [magpiedb/magpie](https://github.com/magpiedb/magpie), under the Apache-2.0 license.
