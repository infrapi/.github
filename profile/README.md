<p align="center">
  <a href="https://infrapi.io/">
    <img src="https://infrapi.io/infrapi.png" alt="InfraPI" width="96">
  </a>
</p>

<h1 align="center">InfraPI</h1>

<p align="center">
  <strong>Self-service infrastructure, as APIs.</strong><br>
  Open source · Apache 2.0 · Internal developer platform
</p>

<p align="center">
  <a href="https://infrapi.io/">Website</a> ·
  <a href="https://infrapi.io/products/">Products</a> ·
  <a href="https://infrapi.io/learn/">Learn</a>
</p>

---

InfraPI turns the infrastructure products you already run into governed,
multi-tenant REST APIs. One URL layout, one token, one RBAC model, an OpenAPI
contract enforced on every request — so a portal, a CLI or a pipeline creates
what it needs without a ticket.

```bash
$ mergen serve -config aws.yaml

$ curl -X POST localhost:8080/aws/v1/namespaces/acme/instance \
    -H 'Authorization: Bearer …' \
    -d '{"ami": "ami-0abc12de", "instance_type": "t3.micro"}'

201 Created
{ "id": "i-0f3c9a1e2b4d5e6f7", "instance_type": "t3.micro", "private_ip": "10.0.1.23", … }
```

## The problem

- **Tickets instead of APIs** — teams wait days for a host, a DNS record or a
  dashboard that a script could create in seconds.
- **One-off integrations** — every internal API in front of a product is a
  hand-written client of that product, to keep in step with each of its releases.
- **Tenancy bolted on** — who may create what, in which team's space, is
  re-invented in each tool, or left to shared admin credentials.

## Products

Each one stands alone. Together, they are a platform.

| | Product | | What it does |
|---|---|---|---|
| 🛡️ | **[Kayra](https://github.com/infrapi/kayra)** | `v0.18.0` preview | Identity, namespaces and RBAC for your platform. Who callers are, which tenant they act in, what they may do there, and which APIs each tenant is subscribed to. · [Docs](https://infrapi.io/products/kayra/) |
| 🔌 | **[Mergen](https://github.com/infrapi/mergen)** | `v0.1.1` early | Any OpenTofu or Terraform provider as a REST API. An OpenAPI contract generated from the provider's schemas, rules in one YAML file per provider, no code per resource. · [Docs](https://infrapi.io/products/mergen/) |
| 🤖 | **[Ülgen](https://github.com/infrapi/ulgen)** | `v0.9.2` early | One MCP endpoint for AI agents, authorized per tenant by Kayra. Several MCP servers behind it, every tool scoped to a tenant, every call checked against Kayra and made with the tenant's credential. · [Docs](https://infrapi.io/products/ulgen/) |
>>>>>>> 864ece9 (docs: tofu-api is Mergen)
| 🧱 | **[Kut](https://github.com/infrapi/kut)** | `v0.2.1` preview | The Go foundation of every InfraPI service. URL layout, auth, contract enforcement, RFC 9457 errors, metrics, tracing and Vault, shared by every service. · [Docs](https://infrapi.io/products/kut/) |
>>>>>>> b67606a (docs: lib is Kut)

## How it fits together

```
 Callers      Portal · CLI · CI/CD · Scripts · AI agents ──MCP──► Ülgen
                  │  bearer token · REST · OpenAPI · MCP   (one endpoint, checked per tenant by Kayra)
                  ▼
 APIs         Mergen ─┬─ Your services   ──►  Kayra
              (any      │  (built on Kut)       may this caller do this?
              provider) │                       identity · namespaces · RBAC · API catalog
                  │  provider plugin protocol · credentials per namespace from Vault
                  ▼
 Products     AWS · Grafana · …any provider

 Foundation   Kut — URL layout, auth, contracts, errors, metrics, tracing, Vault
```

Every API shares one surface:
`/apis/{group}/{version}/namespaces/{ns}/{resource}` — OpenAPI enforced,
RFC 9457 errors, Prometheus metrics and OpenTelemetry traces.

## From a Terraform provider to a governed API in three steps

**1. Describe** — pick the resource types of an OpenTofu provider to expose,
and the rules over them, in one YAML file.

```yaml
provider:
  source: hashicorp/aws
  version: 6.0.0
  config:
    region: ${AWS_REGION}
resources:
  aws_instance:
    attributes:
      instance_type:
        enum: [t3.micro, t3.small]
```

**2. Serve** — one binary for every provider. The OpenAPI contract is
generated from the provider's schemas at start.

```bash
systemctl enable --now mergen@aws
# contract at /-/openapi/aws/v1.json
# Swagger UI at /-/docs
```

**3. Call** — any caller gets a plain REST API, checked against the
contract, scoped to its namespace.

```bash
curl -X POST :8080/aws/v1/namespaces/acme/instance \
  -d '{"ami":"ami-0abc…", "instance_type":"t3.micro"}'
```

## Why InfraPI

- **Composable** — adopt one piece at a time: Mergen alone in front of one
  product, Kayra for tenancy and RBAC, ulgen for AI agents, Kut for your own services.
- **Contract-first** — every API serves its OpenAPI contract and rejects any
  request that does not match it, before a handler runs.
- **Multi-tenant by design** — namespaces are the tenants. With Mergen each
  one runs with its own credentials from Vault, so isolation comes from the
  credentials.
- **Plain to operate** — single Go binaries, systemd units, RPM and DEB
  packages, Prometheus metrics and OpenTelemetry traces. No cluster required.

## Get started

- 🎓 [Turn the AWS provider into an EC2 instance API](https://infrapi.io/learn/generate-an-api-contract/)
  — beginner, 15 min, no AWS account needed.
- 📚 Browse all [hands-on tutorials](https://infrapi.io/learn/)
  and the [product documentation](https://infrapi.io/products/).

## Contributing

Every InfraPI product is developed in the open under the Apache 2.0 license. Use it,
fork it, open an issue or send a pull request:
[Kayra](https://github.com/infrapi/kayra/issues) ·
[Mergen](https://github.com/infrapi/mergen/issues) ·
[ulgen](https://github.com/infrapi/ulgen/issues) ·
[Kut](https://github.com/infrapi/kut/issues) ·
[docs](https://github.com/infrapi/docs).
