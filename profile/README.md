# Homelab GitOps Architecture

## 1. Executive Summary

This architecture minimizes "ClickOps" by separating concerns into two distinct layers:

1. **Infrastructure Layer (Infra-as-Code):** Managed by **OpenTofu**. Defines the "pipes" (DNS, Networking, Security Policies, and the Application Platform itself). Changes here are infrequent.

2. **Application Layer (GitOps):** Managed by **Coolify**. Defines the "workloads" (Docker Compose stacks). Changes here are frequent and triggered automatically by git commits.

> [!TIP]
> The "Secret Sauce" of this design is the **Dual Wildcard Strategy**. We configure broad DNS rules in OpenTofu once, allowing you to spin up internal or external apps instantly via Coolify without revisiting your infrastructure code.

## 2. Architecture Diagram

```mermaid
graph TD
    subgraph "Public Internet"
        UserExt["External User"]
        UserInt["Internal User (LAN)"]
        CF["Cloudflare Edge"]
    end

    subgraph "Infrastructure Layer (OpenTofu)"
        TF_State["OpenTofu State"]
        DNS["Cloudflare DNS"]
        ZeroTrust["Cloudflare Access Policy"]
        TunnelConfig["Cloudflare Tunnel Config"]
    end

    subgraph "Your Homelab Server"
        subgraph "Ingress Layer"
            Tunnel["cloudflared (Tunnel)"]
            LocalPort["Host Port 80/443"]
        end
        
        subgraph "Coolify Platform"
            Traefik["Traefik Proxy"]
            
            subgraph "External App (*.huskytown.net)"
                AppExt["Container (e.g. Blog)"]
            end
            
            subgraph "Internal App (*.nhudak3.dev)"
                AppInt["Container (e.g. Dashboard)"]
            end
        end
    end

    %% External Flow (Tunnel)
    UserExt -->|HTTPS| CF
    CF -->|Tunnel| Tunnel
    Tunnel -->|Ingress *.huskytown.net| Traefik
    Traefik -->|Routing| AppExt

    %% Internal Flow (Direct/LAN)
    UserInt -->|DNS: *.nhudak3.dev -> LAN IP| LocalPort
    LocalPort -->|Direct| Traefik
    Traefik -->|Routing| AppInt

    %% Management Flows
    TF_State -->|Provision| DNS & ZeroTrust & TunnelConfig
```

## 3. Domain Strategy: IaC vs. Manual

This section explicitly answers how domain configuration is handled.

| Feature | Managed By | Description |
| :--- | :--- | :--- |
| **Wildcard DNS** | **IaC (OpenTofu)** | You define `*.huskytown.net` (Tunnel) and `*.nhudak3.dev` (LAN IP) **once**. |
| **Tunnel Ingress** | **IaC (OpenTofu)** | You configure the Tunnel to catch-all `*.huskytown.net` and send it to Coolify. |
| **Specific App URLs** | **Manual (Coolify)** | When deploying "Immich", you simply type `photos.huskytown.net` in the Coolify UI. |
| **SSL Certificates** | **Auto (Coolify/CF)** | Cloudflare handles External SSL. Coolify/Traefik handles Internal SSL. |

> [!IMPORTANT]
> **Why this approach?**
> If you managed *specific* domains in IaC (e.g., `resource "cloudflare_record" "immich"`), you would have to run `tofu apply` every time you wanted to test a new docker container. By using **Wildcards** in IaC, the infrastructure is "set and forget," and Coolify handles the specifics dynamically.

## 4. Implementation Details

### A. External Apps (`*.huskytown.net`)

These apps use the Cloudflare Tunnel. Traffic flows from the internet -> Cloudflare -> Tunnel -> Coolify Traefik.

**OpenTofu Configuration:**

```hcl
# 1. Point Wildcard DNS to the Tunnel
resource "cloudflare_record" "external_wildcard" {
  zone_id = var.zone_id_huskytown
  name    = "*.huskytown.net" 
  value   = cloudflare_zero_trust_tunnel_cloudflared.homelab.id
  type    = "CNAME"
  proxied = true
}

# 2. Configure Tunnel to route EVERYTHING to Coolify
resource "cloudflare_zero_trust_tunnel_cloudflared_config" "homelab_config" {
  tunnel_id = cloudflare_zero_trust_tunnel_cloudflared.homelab.id
  config {
    # The Catch-All for External Apps
    ingress_rule {
      hostname = "*.huskytown.net"
      service  = "http://host.docker.internal:80" # Sends traffic to Coolify's Traefik
    }
    ingress_rule {
      service = "http_status:404"
    }
  }
}
```

### B. Internal Apps (`*.nhudak3.dev`)

These apps are accessed directly over your LAN. Traffic flows from your Laptop -> LAN -> Server IP -> Coolify Traefik.

**OpenTofu Configuration:**

```hcl
# Point Wildcard DNS to your Server's LAN IP
resource "cloudflare_record" "internal_wildcard" {
  zone_id = var.zone_id_nhudak3
  name    = "*.nhudak3.dev"
  value   = "192.168.1.50" # Your Homelab Server LAN IP
  type    = "A"
  proxied = false # Important: Direct connection, no Cloudflare Proxy
}
```

> [!NOTE]
> **Internal SSL:** Since `*.nhudak3.dev` points to a private IP, Coolify (Traefik) cannot use HTTP-01 validation for Let's Encrypt. You must configure Coolify with **DNS-01 validation** (providing Cloudflare API keys to Coolify) so it can generate valid SSL certs for your internal domains.

## 5. Workflow Walkthrough

### Scenario: Deploying "Nextcloud" (Internal)

1. **OpenTofu:** Do nothing. (The `*.nhudak3.dev` wildcard already exists).

2. **Code:** Push `docker-compose.yml` to GitHub.

3. **Coolify:**

   * Create Project.

   * Set Domain: `nextcloud.nhudak3.dev`.

   * Deploy.

4. **Result:** Accessible only on your LAN (or VPN) via `https://nextcloud.nhudak3.dev`.

### Scenario: Deploying "Portfolio" (External)

1. **OpenTofu:** Do nothing. (The `*.huskytown.net` wildcard already exists).

2. **Code:** Push `docker-compose.yml` to GitHub.

3. **Coolify:**

   * Create Project.

   * Set Domain: `portfolio.huskytown.net`.

   * Deploy.

4. **Result:** Accessible publically via `https://portfolio.huskytown.net`.

## 6. Directory Structure Recommendation

```text
├── infrastructure/          # OpenTofu
│   ├── main.tf
│   ├── external_dns.tf      # *.huskytown.net config
│   ├── internal_dns.tf      # *.nhudak3.dev config
│   └── tunnels.tf           # Cloudflare Tunnel Ingress
│
├── apps/                    # Docker Compose files
│   ├── portfolio/           # Deploys to portfolio.huskytown.net
│   └── dashboard/           # Deploys to dash.nhudak3.dev
```
