# WCOMMERCE

An exercise in AWS infrastructure as code. [Pulumi](https://www.pulumi.com/) and
TypeScript describe the network, load balancers and containers for a small web
app and the private API behind it.

It is not a web store. The two .NET apps are small samples that give the
infrastructure something to run: `infra-api` returns a random weather forecast
as JSON, and `infra-web` calls it and returns the same JSON.

## State

- The TypeScript code passes its type check.
- There are no automated tests.
- The repository does not say whether the stack is running anywhere.

## Architecture

```mermaid
flowchart LR
    Internet -->|80| WebLB[Public load balancer + WAF]
    subgraph Private subnets
        WebLB -->|5000| Web[infra-web, 2 tasks]
        Web -->|80| ApiLB[Internal load balancer]
        ApiLB -->|5000| Api[infra-api, 2 tasks]
    end
```

- Both apps run as ECS Fargate tasks in private subnets, with no public IP.
- Only the web load balancer accepts traffic from the internet.
- `frontend-sg` allows port `80` from the internet, and port `5000` between the
  web load balancer and the web tasks.
- `backend-sg` allows port `80` from the web tasks, and port `5000` between the
  internal load balancer and the API tasks.

## Project layout

| Path | What it holds |
| --- | --- |
| `index.ts` | Pulumi entry point |
| `lib/` | Network, load balancers, ECS services and web firewall |
| `infra-web/`, `infra-api/` | The two .NET apps and their Dockerfiles |
| `docker-compose.yml` | Runs both apps on your machine |
| `Pulumi.yaml`, `Pulumi.*.yaml` | Pulumi project and stack settings |
| `buildspec.yml` | AWS CodeBuild steps that deploy the stack |

## Run the apps locally

You need Docker with Compose. No AWS account is needed.

```bash
docker compose up --build
```

- Web: <http://localhost:3000>
- API: <http://localhost:5000/WeatherForecast>

## Check the infrastructure code

You need Node.js 20 or newer, and npm.

```bash
npm ci
npx tsc --noEmit
```

The GitHub workflow runs these same two commands on pull requests into `main`,
or when started by hand. It does not preview or deploy the stack, and it needs
no AWS or Pulumi settings.

## Deploy

You need the Pulumi CLI, Docker, and AWS credentials in your environment. This
creates AWS resources that cost money.

```bash
npm ci
pulumi stack init dev
pulumi config set aws:region <aws-region>
pulumi preview
pulumi up
```

Remove everything again with `pulumi destroy`.

`buildspec.yml` runs `pulumi up` on the `dev` stack without a preview or a
question. Read it before you connect it to AWS CodeBuild.

## Known limits

- The apps use .NET 5, which no longer gets security updates.
- The web firewall is attached to the public load balancer but has no rules, so
  it blocks nothing.
- The public load balancer uses HTTP only.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md) and the
[code of conduct](CODE_OF_CONDUCT.md).

## Licence

[MIT](LICENSE)
