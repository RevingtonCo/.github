<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./images/revington-logo-white.svg">
  <img src="./images/revington-logo.svg" alt="Revington" width="420">
</picture>
</p>

We turn ideas into products. We invent new things of our own, and we build for founders and companies who bring us an idea. Revington Corporations is a company registered in Sri Lanka. More about our products and our work is on [revington.co](https://revington.co).

## Our products

| Product | What it is | Can you use it today? |
| --- | --- | --- |
| [Ariel](https://ariel-official.com) | AI agents for coding and research | Partly, early access |
| [Sightline](https://github.com/ravindu-rev/sightline) | A live map of your code | Yes |
| [Ruralz](https://github.com/ravindu-rev/ruralz) | An API gateway | Yes |
| [tinker-pdf](https://github.com/ravindu-rev/tinker-pdf) | A PDF engine in Rust | Yes, from source |
| Suwora | A healthcare platform | No, in development |
| IslandLive | An event guide | No, in development |

Sightline, Ruralz and tinker-pdf are open source. Their code is in the GitHub account [ravindu-rev](https://github.com/ravindu-rev).

### Ariel

Ariel lets developers and teams hand a coding or research task to an AI agent. You accept a price with a cap before the planning, and again before the work. You get a pull request on your repository, or a written report.

**Start:** create an account on [ariel-official.com](https://ariel-official.com) and connect GitHub, GitLab, Bitbucket, Azure DevOps, Jira or ClickUp.

- **License:** a hosted service under [its own terms](https://ariel-official.com/terms/), not open source.
- **Not ready yet:** payments and live sessions, so you cannot run a task.

### Sightline

Sightline helps developers who are new to a code base or want to see what a change can break. It draws projects, endpoints and the steps behind each web request as a map in your browser. It reads C#, TypeScript and JavaScript, and your code stays on your machine.

**Start:** try the [live demo](https://sightline.revington.co), or run the [NuGet package](https://www.nuget.org/packages/Co.Revington.Sightline) in a folder with a `.sln` or `package.json`. It needs a .NET SDK that has `dnx`, plus Node.js for TypeScript and JavaScript.

```sh
dnx Co.Revington.Sightline
```

- **License:** MIT.
- **Not ready yet:** other languages.

### Ruralz

Ruralz is an API gateway for teams that host their own services and want its rules in files they can review. It checks who is calling, limits how often, routes each request, and can roll out a change from Git to a few gateways before the rest.

**Start:** unpack `ruralz` and `ruralzd` from the same [release](https://github.com/ravindu-rev/ruralz/releases) into a folder on your `PATH`. Write your rules in YAML, as in the [example shop](https://github.com/ravindu-rev/ruralz/tree/main/examples/shop-rest-bundle), and try them on Linux, macOS or WSL.

```sh
ruralz dev run ./your-rules
```

- **License:** Apache-2.0 for every part. There is no paid edition.
- **Not ready yet:** gRPC, GraphQL, WebSocket, HTTP/3 and the gateway for AI models. The configuration format can still change.

### tinker-pdf

tinker-pdf is a library for programs that handle documents, such as a viewer or an invoice system. It reads, draws, edits and writes PDF files, and opens EPUB books, XPS files and comic book archives. It is built to tell your program what it could not draw.

**Start:** install Rust, clone the repository and try a file of your own.

```sh
cargo run -p tinker-pdf --example open -- some-file.pdf
```

- **License:** MIT or Apache-2.0, your choice.
- **Not ready yet:** a release or a package. A file without its own fonts shows no text until you supply some or switch on the included ones.

### Suwora and IslandLive, in development

**Suwora** is a healthcare platform for patients, practitioners and healthcare facilities. It shares health records only by permission and consent.

**IslandLive** is an event guide for people who want to go out: what is on, where and when. It sells no tickets itself and sends you to the official seller.

Neither is open to use yet, and there is no opening date.

## Bring us an idea

We also build products for clients. Ideas we could take on, for example:

- **Web platforms and APIs:** an order page where each customer sees their own prices
- **AI agents and automation:** an agent that matches invoices with orders and hands the doubtful ones to a person
- **Developer tools:** a generator that turns your API description into libraries for your customers
- **Documents and file formats:** a converter for an old format that your programs no longer open

You get a price in writing first, then the work with its source code and tests. A web platform runs in hosting accounts that belong to you.

We say no to agents that decide alone who gets a job or a loan. We also say no when a ready-made product does what you need, and tell you which one.

## Where to write

- **An idea:** [hello@revington.co](mailto:hello@revington.co). Say who has the problem, what they do today and what the product should do. Leave secrets out of the first message.
- **A bug:** open an issue for [Sightline](https://github.com/ravindu-rev/sightline/issues), [Ruralz](https://github.com/ravindu-rev/ruralz/issues) or [tinker-pdf](https://github.com/ravindu-rev/tinker-pdf/issues).
- **A question:** use the [discussions](https://github.com/ravindu-rev/sightline/discussions) for Sightline, [support@ariel-official.com](mailto:support@ariel-official.com) for Ariel, and [hello@revington.co](mailto:hello@revington.co) for the rest.
- **A security problem:** please not in a public issue. For [Sightline](https://github.com/ravindu-rev/sightline/security), [Ruralz](https://github.com/ravindu-rev/ruralz/security) and [tinker-pdf](https://github.com/ravindu-rev/tinker-pdf/security), choose "Report a vulnerability" on the security page. For Ariel, write to [support@ariel-official.com](mailto:support@ariel-official.com).
