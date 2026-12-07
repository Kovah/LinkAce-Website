---
title: One-Click-Deploy to the Cloud
description: "One-click installation options for LinkAce on cloud providers"
weight: 30
---

Use [Deploystack](https://deploystack.io/) to install LinkAce on AWS, DigitalOcean, or Render. The Weeny Cloud link installs LinkAce directly on that provider.

| Cloud Provider | Deploy Button |
|----------------|---------------|
| AWS | [Click to Deploy](https://deploystack.io/deploy/kovah-linkace?provider=aws&language=cfn) |
| DigitalOcean | [Click to Deploy](https://deploystack.io/deploy/kovah-linkace?provider=do&language=dop) |
| Render | [Click to Deploy](https://deploystack.io/deploy/kovah-linkace?provider=rnd&language=rnd) |
| Weeny Cloud | [Click to Deploy](https://weeny.cloud/deploy/linkace) |


### Follow the post-installation steps

{{< alert type="warning" >}}
Please make sure to follow the [post-installation steps]({{< relref path="docs/v2/setup/post-setup.md" >}}) now to fully enable all features.
{{</ alert >}}

---

## Compatibility with other Tools

- **Watchtower**: Several users reported broken LinkAce installations after Watchtower ran updates. Please exclude LinkAce from Watchtower and only update manually to properly run all update steps.
