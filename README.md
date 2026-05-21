# AWS Architecture Diagrams

Generate validated AWS architecture diagrams as draw.io XML using [Kiro CLI](https://kiro.dev) and the [deploy-on-aws](https://github.com/awslabs/agent-plugins/tree/main/plugins/deploy-on-aws) agent plugin.

## Quick Start

```bash
git clone https://github.com/rmnobarra/diagrams.git
cd diagrams
```

### Prerequisites

| Requirement | Install |
|-------------|---------|
| [Kiro CLI](https://kiro.dev) | See kiro.dev |
| Python 3.9+ | `sudo apt install python3` |
| `defusedxml` | `pip3 install defusedxml>=0.7.1` |
| [uv](https://docs.astral.sh/uv/) | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| [draw.io desktop](https://www.drawio.com/) | Optional — for PNG/SVG/PDF export |

### Run

```bash
kiro
```

Switch to the diagram agent:

```
/agent swap aws-diagrams
```

Then describe what you need:

```
Generate an architecture diagram for a serverless REST API
Create a diagram for a 3-tier VPC web app
Create a sketch-mode diagram of my IoT pipeline
analyze
```

Use `analyze` to scan your codebase and auto-generate a diagram from detected infrastructure (CloudFormation, CDK, Terraform).

## Output

Diagrams are saved to `./docs/<name>.drawio` and automatically validated. After generation you'll get:

- File path and validation status
- A draw.io preview URL (opens in browser)

Open `.drawio` files locally with [draw.io desktop](https://www.drawio.com/) or import them at [app.diagrams.net](https://app.diagrams.net).

## Diagram Types

- VPC/Network layouts
- Serverless (API Gateway, Lambda, DynamoDB)
- Multi-Region with replication
- CI/CD Pipelines
- Data Flow/Analytics
- Container (ECS/EKS)
- Hybrid (on-premises + AWS)

## Options

| Option | How to activate |
|--------|-----------------|
| Sketch mode | Say "sketch" or "hand-drawn" |
| No legend | Say "no legend" |
| Export | Say "png", "svg", or "pdf" (requires draw.io desktop) |
| Dark mode | Enabled by default |

## MCP Servers

These are configured in `.kiro/settings/mcp.json` and start automatically:

| Server | Purpose |
|--------|---------|
| `awslabs.aws-documentation-mcp-server` | AWS documentation search |
| `awsiac` | AWS IaC best practices and patterns |
| `awsknowledge` | Architecture guidance and service recommendations |
| `awspricing` | Real-time AWS pricing for cost estimation |

## Project Structure

```
.
├── README.md
├── LICENSE
├── .gitignore
├── docs/                                 # Generated diagrams go here
└── .kiro/
    ├── agents/aws-diagrams.json          # Agent configuration
    ├── plugins/deploy-on-aws/
    │   ├── skills/aws-architecture-diagram/  # Diagram generation skill + references
    │   ├── skills/deploy/                    # Infrastructure deployment skill
    │   └── scripts/                          # Validation and post-processing
    └── settings/mcp.json                 # MCP server configuration
```

## License

Apache-2.0 — see [LICENSE](LICENSE).

The `deploy-on-aws` plugin is from [awslabs/agent-plugins](https://github.com/awslabs/agent-plugins) (Apache-2.0).
