# SDN Flowcharts (Mermaid)

Converted from the original Visual Paradigm PDFs (`Demo_HA_ver2.pdf` and `Demo_Ping_ver2.pdf`) so they render natively on GitHub and stay diff-friendly.

## 1. High Availability Request Flow (`Demo_HA_ver2`)

```mermaid
graph TD
    classDef edge fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    classDef firewall fill:#ffebee,stroke:#c62828,stroke-width:2px
    classDef service fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px
    classDef compute fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px

    CLIENT(["Client sends request"]):::edge
    CHECK_CONN{"Check connection"}:::firewall
    VIP_PRI["Virtual IP (VIP) & HAProxy"]:::edge
    VIP_BKP["VIP & HAProxy backup"]:::edge
    CHECK_ST["Check status"]:::service
    K8S["k8s Clusters"]:::compute
    NODEPORT["NodePort service"]:::service
    KPROXY["kube-proxy"]:::service
    FIND_POD{"Find pod"}:::firewall
    FIND_OTHER{"Find another pod"}:::firewall
    TIMEOUT["Time out 5 minutes"]:::firewall
    CREATE_POD["Create new pod running the application"]:::compute
    POD_IP["IP of pod running the application"]:::service
    POD(["Pod"]):::compute

    CLIENT --> CHECK_CONN
    CHECK_CONN -->|Yes| VIP_PRI
    CHECK_CONN -->|No| VIP_BKP
    VIP_PRI --> CHECK_ST
    VIP_BKP --> CHECK_ST
    CHECK_ST --> K8S
    K8S --> NODEPORT
    NODEPORT --> KPROXY
    KPROXY --> FIND_POD
    FIND_POD -->|Yes| POD_IP
    FIND_POD -->|No| FIND_OTHER
    FIND_OTHER -->|Yes| POD_IP
    FIND_OTHER -->|No| TIMEOUT
    TIMEOUT --> CREATE_POD
    CREATE_POD --> POD_IP
    POD_IP --> POD
```

## 2. Pod-to-Pod Ping & NetworkPolicy Flow (`Demo_Ping_ver2`)

```mermaid
graph TD
    classDef edge fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    classDef firewall fill:#ffebee,stroke:#c62828,stroke-width:2px
    classDef service fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px
    classDef wan fill:#fff9c4,stroke:#fbc02d,stroke-width:1px
    classDef compute fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px

    PODA(["Pod A"]):::compute
    PING["Ping Pod B"]:::service
    MODE{"DNS or IP"}:::firewall
    RESOLVER{"DNS resolver of Pod A"}:::service
    COREDNS{"CoreDNS"}:::service
    DNSSRV{"DNS Server"}:::service
    NOTFOUND(["Destination not found"]):::firewall
    DSTIP["Destination IP"]:::edge
    VBRIDGE_A["Virtual Bridge (Source)"]:::edge
    EGRESS{"Check egress policy"}:::firewall
    TIMEOUT_EG(["Request time out"]):::firewall
    KPROXY_A["kube-proxy (Source)"]:::service
    NET["Network / Internet"]:::wan
    KPROXY_B["kube-proxy (Destination)"]:::service
    VBRIDGE_B["Virtual Bridge (Destination)"]:::edge
    INGRESS{"Check ingress policy"}:::firewall
    TIMEOUT_IN(["Request time out"]):::firewall
    PODB(["Pod B"]):::compute

    PODA --> PING
    PING --> MODE
    MODE -->|IP| DSTIP
    MODE -->|DNS| RESOLVER
    RESOLVER -->|Yes| DSTIP
    RESOLVER -->|No| COREDNS
    COREDNS -->|Yes| DSTIP
    COREDNS -->|No| DNSSRV
    DNSSRV -->|Yes| DSTIP
    DNSSRV -->|No| NOTFOUND
    DSTIP --> VBRIDGE_A
    VBRIDGE_A --> EGRESS
    EGRESS -->|No| TIMEOUT_EG
    EGRESS -->|Yes| KPROXY_A
    KPROXY_A --> NET
    NET --> KPROXY_B
    KPROXY_B --> VBRIDGE_B
    VBRIDGE_B --> INGRESS
    INGRESS -->|No| TIMEOUT_IN
    INGRESS -->|Yes| PODB
```
