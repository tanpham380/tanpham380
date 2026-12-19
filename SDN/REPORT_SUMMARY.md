# SDN Capstone Report Summary (`CP_Report_ver5.pdf`)

> Searchable Markdown summary extracted from the canonical 101-page capstone report [CP_Report_ver5.pdf](./Report/CP_Report_ver5.pdf) (personal contact details of team members and supervisor omitted).

## Project Metadata

| Field | Value |
| --- | --- |
| **Title** | Research SDN (Software-Defined Networking) and build test models |
| **Project Code / Group** | `FA23IA06` / `GFA23IA06` |
| **Institution** | FPT University — Ho Chi Minh City |
| **Timeline** | 04/09/2023 – 02/12/2023 |
| **Team Size** | 5 members (Final score: **8.4/10**) |

## Problem & Solution Overview

- **Problem:** Traditional monolithic switches couple control and forwarding planes, forcing manual per-device configuration for QoS and security across growing networks.
- **Solution:** Decouple control/management from data forwarding using **SDN principles** applied inside a virtualized data-center lab running **High Availability Kubernetes**, **Calico NetworkPolicy** automation (Python CLI tool), **HAProxy + Keepalived**, and **Prometheus + Alertmanager** monitoring.

## Report Structure (101 Pages)

1. **Introduction (p. 10–12):** Project scope, participants, growth of network traffic, monolithic device constraints, SDN approach.
2. **Project Management Plan (p. 13–20):** Solution process model, roles, tools, assignments, and meeting schedule.
3. **Risk Assessment (p. 21–29):** Asset classification, threats/vulnerabilities, impact/likelihood matrix, technical and non-technical controls.
4. **Risk Management Plan (p. 30–40):** Cost-benefit analysis (CBA), responsibilities, milestones, and Gantt chart.
5. **Development and Implementation Plan (p. 41–94):**
   - Theoretical basis: SDN planes, Kubernetes architecture, CNI, Kubernetes networking models.
   - Lab build: HAProxy, Keepalived, 6-node Kubernetes cluster, `kubectl`, `K9s`, `np-viewer`, Prometheus & Alertmanager.
   - Three live demonstrations (detailed below).
6. **Validating Documentation & Future Plan (p. 95–101):** Repeat risk assessment, qualitative/quantitative analysis, pros/cons, and future work.

## Lab Stack & Versions (Table 5.3.1)

| Component | Version |
| --- | --- |
| OS (cluster nodes) | Ubuntu `22.04` |
| Hypervisor / Lab | VMware ESXi `6.5.0` (Build `5310538`), PNetLab `4.2.10` |
| Firewall / VPN | pfSense `2.6.0`, OpenVPN `1.6.0.02712` |
| Container Orchestration | Kubernetes `1.28.x` |
| CNI Plugin | Calico `v3.26.0` |
| Load Balancer / HA | HAProxy `2.4.22`, Keepalived (`vrrp_script` checking `killall -0 haproxy`) |
| Cluster Tooling | K9s `0.27.04`, Krew, `np-viewer` |
| Monitoring & Alerting | Prometheus `2.47.2`, Alertmanager `0.26.0` (Telegram integration) |
| Load Testing | Apache Benchmark `2.4` |

## Cluster Addressing Table (Table 5.3.2)

| Node | Hostname / FQDN | IP |
| --- | --- | --- |
| Master 1 | `k8scontroler1.k8sdemo.com` | `192.168.50.2` |
| Master 2 | `k8scontroler2.k8sdemo.com` | `192.168.50.3` |
| Worker 1 | `node1k8s.k8sdemo.com` | `192.168.50.4` |
| Worker 2 | `node2k8s.k8sdemo.com` | `192.168.50.5` |
| Worker 3 | `node3k8s.k8sdemo.com` | `192.168.50.6` |
| Worker 4 | `node4k8s.k8sdemo.com` | `192.168.50.7` |
| HAProxy 1 | — | `192.168.51.1` |
| HAProxy 2 | — | `192.168.51.2` |
| Virtual IP (Keepalived) | — | `192.168.50.10` |

## Demonstrations (Section 5.3.3)

### Case 1: Isolate a Node in the Kubernetes Cluster (p. 67–70)
- Inspected 7 running pods on `node4k8s.k8sdemo.com` via `K9s`.
- Cordoned (`C` in K9s) `Node 4` and created 8 additional Nginx pods — confirmed none scheduled onto `Node 4`.
- Drained (`R` in K9s) `Node 4` — confirmed existing Nginx pod migrated to `Node 1` without manual downtime.

### Case 2: Enforce NetworkPolicy via Custom Python CLI Tool (p. 70–85)
- Built a menu-driven Python tool (`SDN/DevCode/`) supporting namespace/pod selection, direct `Execute`, YAML export, and viewing active policies.
- Tested environment isolation (dev vs. staging vs. production) across 4 policy patterns:
  - Deny all traffic to an application (`01_Deny_all_traffic_to_an_application.py`)
  - Limit traffic to an application (`02_Limit_traffic_to_an_application.py`)
  - Deny all non-whitelisted traffic to a namespace (`03_Deny_all_none_whitelisted_traffic_to_a_name_space.py`)
  - Deny all traffic from other namespaces (`04_Deny_all_traffic_from_other_namespaces.py`)
- Verified directional blocking (`app A` → `app B` dropped while `app B` → `app A` and `app C` → `app B` remained open).

### Case 3: Maintain System Availability (p. 85–94)
- Deployed `nginx-deployment` in namespace `demo3` (`requests`: `0.1` CPU / `64Mi`, `limits`: `0.5` CPU / `256Mi`, `readinessProbe` on HTTP `:80`) exposed via `NodePort` `30000`.
- Enabled Horizontal Pod Autoscaler (HPA) and simulated:
  1. **Node outage:** disconnected `Node 1` — Kubernetes detected failure after >3 checks and removed/rescheduled workloads after 5 minutes.
  2. **Traffic surge / DoS:** generated load with Apache Benchmark (`ab`) — triggered HPA scale-out and Prometheus High-CPU pod alert.
  3. **Ingress HA:** routed traffic through the Keepalived VIP + HAProxy backend status page.

## Limitations & Future Plan (Section 6.3–6.4)

- **Advantages:** Centralized resource management, flexible policy automation, integrated load balancing/security/monitoring.
- **Limitations:** Lab ran purely on virtualized infrastructure (no physical switches); the self-built CLI tool had a small set of policy templates and a basic terminal UI.
- **Future work:** Expand templates for enterprise networks and integrate with higher-speed / cloud network environments.
