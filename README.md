# Small Office Network Design

## Goal
Design a basic AWS VPC network for a fictional small office, with separate subnets for office users and internal services.

## Architecture
- VPC: `10.20.0.0/16`
- `office-users-subnet`: `10.20.1.0/24`
- `internal-services-subnet`: `10.20.2.0/24`
- Both subnets are in the same Availability Zone.
- Each subnet has its own route table. Both route tables have the VPC-local route; no internet route was added.
- `office-users-sg`: no inbound rules.
- `internal-services-sg`: allows HTTPS (TCP 443) from `office-users-sg`.

## What I learned
A VPC contains subnets, and route tables determine where subnet traffic can go. Security groups filter traffic on resources they are attached to. Separate subnets alone do not block traffic between them.

## Lab limitations
I did not launch servers, so I did not test traffic. The security groups only filter traffic when attached to resources. No internet gateway or NAT gateway was created.
## Network diagram

```mermaid
flowchart LR
  subgraph VPC["portfolio-office-vpc · 10.20.0.0/16"]
    subgraph Users["office-users-subnet · 10.20.1.0/24"]
      UsersRT["office-users-routes"]
    end
    subgraph Services["internal-services-subnet · 10.20.2.0/24"]
      ServicesRT["internal-services-routes"]
    end
  end

  UsersSG["office-users-sg"]
  ServicesSG["internal-services-sg"]
  UsersSG -. "source allowed for HTTPS · TCP 443" .-> ServicesSG
```
