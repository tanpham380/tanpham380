### 📌 Tổng quan (Overview)

Thư mục này ghi lại các case thực tế về mạng (Network), ảo hóa (System/VMware) và DevOps mà tôi đã triển khai, debug và vận hành.

---

### 1. Hạ tầng Mạng (Network Infrastructure)

#### 1.1. Chuyển tiếp Dữ liệu Hỗn hợp Layer 3 & MPLS (MPLS & Hybrid Layer 3/MPLS Data Forwarding)

##### Use Case
Đảm bảo giao tiếp an toàn, cô lập và tốc độ cao giữa các Văn phòng Chi nhánh và switch Core/vCenter ở Trụ sở chính (HO) sử dụng hai tuyến đường truyền WAN dự phòng (Nhà cung cấp A và Nhà cung cấp B) với cấu trúc chuyển tiếp khác nhau.

##### Problem / Scenario & Solution
**Bài toán:** Các máy trạm tại văn phòng chi nhánh cần truy cập vào các Máy ảo (VM) trên cụm vCenter tại Trụ sở chính. Hệ thống phải đảm bảo tính dự phòng mạng và phân tách lưu lượng quản trị khỏi các subnet dữ liệu thông thường bằng cách sử dụng hai nhà cung cấp WAN với thiết kế mạng khác nhau.
**Giải pháp:** Thiết kế một cấu trúc chuyển tiếp hỗn hợp (hybrid forwarding topology) qua hai nhà cung cấp dịch vụ mạng (ISP). Nhà cung cấp A đóng vai trò là một đường truyền MPLS L2VPN tiêu chuẩn, mang các khung quản trị/DHCP dạng bridge về Core HO. Nhà cung cấp B triển khai một cấu trúc hỗn hợp: Định tuyến Layer 3 qua một subnet WAN (gateway `10.90.97.249`) để chuyển tiếp các subnet dữ liệu thông thường sử dụng định tuyến động (**RIP v2** hoặc static routes) để quảng bá các prefix của chi nhánh, kết hợp với một đường truyền MPLS L2VPN (next-hop `192.168.1.10`) để truyền tải các khung quản trị không được gắn tag (untagged). Các dịch vụ DHCP được lưu trữ động trên một VM chuyên dụng chạy trên **cụm ESXi 4-host** được quản lý bởi vCenter.

##### Sơ đồ Kiến trúc (Architecture Diagram)
```mermaid
graph TD
    %% Styling Definitions
    classDef hoCore fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef firewall fill:#ffebee,stroke:#c62828,stroke-width:2px;
    classDef servers fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px;
    classDef wanA fill:#fff9c4,stroke:#fbc02d,stroke-width:1px;
    classDef wanB fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px;
    classDef branch fill:#efebe9,stroke:#4e342e,stroke-width:1px;

    %% TRỤ SỞ CHÍNH (HO)
    subgraph HO ["Cụm Core Trụ sở chính (HO)"]
        FW["Firewall Sophos/FortiGate - LAN IP: 192.168.10.10"]:::firewall
        CoreHO["HO Core Switch 3650 (VLAN 2 & Cổng L3 Routed)"]:::hoCore
        Vcenter["vCenter / Cụm VM (Cụm ESXi 4-Host)"]:::servers
        DHCP_HO["DHCP Server VM (Chạy trên Cụm ESXi)"]:::servers
    end

    %% MẠNG ĐƯỜNG TRUYỀN WAN / ISP
    subgraph ISP_WAN ["Mạng Đường truyền WAN ISP"]
        subgraph ProvA_WAN ["Tuyến Provider A (L2 Thuần)"]
            ProvA_MPLS["MPLS L2VPN Provider A (Đường truyền L2 thuần)"]:::wanA
        end

        subgraph ProvB_WAN ["Tuyến Provider B (Hỗn hợp L2/L3)"]
            ProvB_L3["Mạng L3 Provider B (Gateway: 10.90.97.249)"]:::wanB
            ProvB_MPLS["Switch MPLS Provider B (Next-Hop: 192.168.1.10)"]:::wanB
        end
    end

    %% VĂN PHÒNG CHI NHÁNH
    subgraph Branches ["Các Văn phòng Chi nhánh"]
        subgraph Branch_ProviderB ["Văn phòng Chi nhánh (Dùng link Provider B)"]
            Branch_SW_B["Router/Switch Chi nhánh - IP: 172.18.46.1/32"]:::branch
            PC_B["PC Người dùng (VLAN 16) - Nhận IP Động từ DHCP"]:::branch
        end

        subgraph Branch_ProviderA ["Văn phòng Chi nhánh (Dùng link Provider A)"]
            Branch_SW_A["Switch Chi nhánh (L2VPN Tiêu chuẩn)"]:::branch
        end
    end

    %% KẾT NỐI VẬT LÝ VÀ LOGIC
    CoreHO -- "Tuyến mặc định (Default Route - 0.0.0.0/0)" --> FW
    FW -. Internet .-> Internet((Internet))
    CoreHO --- Vcenter
    CoreHO --- DHCP_HO

    %% Kết nối Provider A
    Branch_SW_A <--> ProvA_MPLS <--> CoreHO

    %% Kết nối Provider B
    %% GigabitEthernet1/0/42 (Layer 3 Routed)
    CoreHO == "Gi1/0/42 (no switchport) - IP: 10.90.97.250/30" ==> ProvB_L3
    ProvB_L3 == "Kết nối Định tuyến WAN (RIP v2 / Static Route)" ==> Branch_SW_B

    %% GigabitEthernet1/0/23 (VLAN 2 Access)
    CoreHO == "Gi1/0/23 (VLAN 2 Access) - Port 48" ==> ProvB_MPLS
    ProvB_MPLS == "Đường truyền MPLS L2VPN (Host IP: 172.18.46.1/32)" ==> Branch_SW_B

    PC_B --- Branch_SW_B

    %% Định dạng đường liên kết
    linkStyle 6,7 stroke:#4caf50,stroke-width:3px;
    linkStyle 8,9 stroke:#2196f3,stroke-width:3px;
```

##### Chi tiết Kỹ thuật (Technical Details)
| Thành phần | Công nghệ | Mô tả |
| :--- | :--- | :--- |
| **Tuyến chính (Provider A)** | **MPLS L2VPN Tunnel** | Đường truyền Layer 2 VPN thuần túy mang các frame quản lý và DHCP được bridge trực tiếp về HO Core. |
| **Tuyến phụ (Provider B)** | **Hỗn hợp WAN (L3 / L2VPN)** | Định tuyến Layer 3 cho subnet dữ liệu qua gateway `10.90.97.249` và đường truyền L2VPN qua next-hop `192.168.1.10`. |
| **Giao thức Định tuyến** | **RIP v2 & Định tuyến tĩnh** | Quảng bá và cập nhật động các subnet và prefix của chi nhánh về Core HO. |
| **Hạ tầng DHCP** | **DHCP VM chạy trên vCenter** | Cấp phát IP động cho chi nhánh từ máy ảo DHCP chạy trực tiếp trên cụm ESXi 4-host của HO. |
| **Switch Định tuyến Biên** | **Cisco Catalyst 3650** | Switch Layer 3 tại HO kết thúc các đường trunk WAN và điều phối chính sách định tuyến động. |

---

#### 1.2. Ngăn chặn Vòng lặp Layer 2: Giao thức Spanning Tree (STP) & Gộp liên kết LACP (L2 Loop Prevention: Spanning Tree Protocol & Link Aggregation LACP)

##### Use Case
Ngăn chặn bão broadcast (broadcast storm) và vòng lặp Layer 2 trong môi trường mạng doanh nghiệp chia nhiều VLAN, đồng thời đảm bảo tính dự phòng của liên kết vật lý và cân bằng tải lưu lượng.

##### Problem / Scenario & Solution
**Bài toán:** Trong mạng văn phòng chi nhánh, một máy trạm ở phòng tư vấn thuộc VLAN 150 nhận sai IP DHCP từ VLAN 204. Kết quả chẩn đoán phát hiện một switch trong Phòng IT (IT Room) thiếu cấu hình Spanning Tree Protocol (STP) và có một vòng lặp vật lý tự cắm nối giữa cổng thuộc VLAN 150 và cổng thuộc VLAN 204. Sự rò rỉ broadcast domain này làm gói tin DHCP Discover bị nhân bản liên tục giữa các VLAN, tạo ra tình trạng tranh chấp (race condition) và gói tin cấp IP của VLAN 204 phản hồi về trước.
**Giải pháp:** Triển khai **Rapid Spanning Tree Protocol (Rapid-PVST+)** trên toàn bộ hệ thống switch, cấu hình switch Core làm Root Bridge bằng cách điều chỉnh priority. Bật **BPDU Guard** và **PortFast** trên toàn bộ các cổng access kết nối thiết bị đầu cuối để khóa cổng ngay lập tức nếu nhận được BPDU lạ. Để tối ưu băng thông và dự phòng liên kết cho máy chủ, cấu hình **EtherChannel** sử dụng giao thức LACP ở chế độ Active, thuật toán cân bằng tải dựa trên địa chỉ IP nguồn/đích (`src-dst-ip hash`).

##### Sơ đồ Chuỗi Bão Broadcast (Broadcast Storm Sequence Diagram)
```mermaid
sequenceDiagram
    autonumber
    participant PC as PC (Phòng Tư vấn)
    participant SW_TRET as SW Tầng trệt (VLAN 150)
    participant SW_CORE as Switch Core Chi nhánh
    participant SW_L1 as SW Lầu 1 (VLAN 150, 204)
    participant SW_VT as SW Phòng IT (BỊ VÒNG LẶP)
    participant HO as Core HO (DHCP Server Appliance)

    Note over PC, HO: BƯỚC 1: DHCP DISCOVER RÒ RỈ (VLAN LEAKING) & TRỘN BROADCAST DOMAIN
    
    rect rgba(0, 150, 255, 0.1)
        PC->>SW_TRET: Gửi gói tin DHCP Discover (Broadcast)
        SW_TRET->>SW_CORE: Chuyển tiếp tới Switch Core (VLAN 150)
    end
    
    par Xử lý VLAN 150 Bình thường
        rect rgba(0, 150, 255, 0.1)
            SW_CORE->>HO: IP Helper 150 (Set giaddr=150.x): Yêu cầu IP subnet 150
        end
    and Rò rỉ qua Lầu 1 (Lỗi Vòng lặp)
        rect rgba(255, 100, 100, 0.1)
            SW_CORE->>SW_L1: Flood L2: Chuyển tiếp Broadcast tới SW Lầu 1 (VLAN 150)
            SW_L1->>SW_VT: Chuyển tiếp qua cổng Gi0/1 (VLAN 150)
            Note over SW_L1, SW_VT: ⚠️ LỖI TRỘN BROADCAST DOMAIN:<br/>SW Phòng IT thiếu STP, flood gói tin Broadcast<br/>vượt qua ranh giới VLAN!
            SW_VT->>SW_L1: Broadcast lặp ngược lại cổng Gi0/8 (VLAN 204)
            SW_L1->>SW_CORE: Gửi gói tin Broadcast ngược lên Core (VLAN 204)
            SW_CORE->>HO: IP Helper 204 (Set giaddr=204.y): Yêu cầu IP subnet 204
        end
    end

    Note over PC, HO: BƯỚC 2: PHẢN HỒI DHCP OFFER & TRANH CHẤP ĐƯỜNG TRUYỀN (RFC 2131)
    HO->>SW_CORE: Server phản hồi với IP đề xuất 150.x
    HO->>SW_CORE: Server phản hồi với IP đề xuất 204.y
    
    par Đường phản hồi chuẩn (IP 150)
        rect rgba(0, 150, 255, 0.1)
            SW_CORE->>SW_TRET: Gửi trực tiếp về SW Tầng trệt
            SW_TRET->>PC: PC nhận được IP đề xuất 150 (Đến sau do trễ xử lý gói tin)
        end
    and Đường phản hồi qua VÒNG LẶP (IP 204)
        rect rgba(255, 100, 100, 0.1)
            SW_CORE->>SW_L1: Chuyển tiếp IP đề xuất 204.y tới Lầu 1
            SW_L1->>SW_VT: Gửi tới SW Phòng IT (Gi0/8)
            SW_VT->>SW_L1: Lặp ngược về VLAN 150 (Gi0/1)
            SW_L1->>SW_CORE: Gửi ngược về Core (VLAN 150)
            SW_CORE->>SW_TRET: Core chuyển tiếp về SW Tầng trệt
            SW_TRET->>PC: PC nhận được IP đề xuất 204 (Đến trước!)
        end
    end

    Note over PC: Quy chuẩn DHCP (RFC 2131): "Gói nào đến trước, nhận trước"<br/>PC chấp nhận IP 204.y vì nó phản hồi về trước!

    Note over PC, HO: BƯỚC 3 & 4: REQUEST & ACK (Gói tin tiếp tục lặp)
    
    rect rgba(0, 150, 255, 0.1)
        PC->>SW_TRET: DHCP Request: "Chấp nhận IP 204.y" (Vẫn là Broadcast)
        SW_TRET->>SW_CORE: Chuyển tiếp tới Core (VLAN 150)
    end
    
    Note over SW_CORE, SW_VT: Core bỏ qua gói Request trên VLAN 150 (yêu cầu IP 204).<br/>Tuy nhiên, gói Request tiếp tục bị flood qua đường VÒNG LẶP!
    
    rect rgba(255, 100, 100, 0.1)
        SW_CORE->>SW_L1: Flood tới Lầu 1 (VLAN 150)
        SW_L1->>SW_VT: Gửi tới SW IT Room (Gi0/1)
        SW_VT->>SW_L1: Lặp ngược về VLAN 204 (Gi0/8)
        SW_L1->>SW_CORE: Gửi ngược lên Core qua VLAN 204
        
        SW_CORE->>HO: Core kiểm tra gói tin, khớp giaddr=204 -> Gửi Request tới Server
        HO->>SW_CORE: DHCP ACK (Xác nhận cấp phát)
        
        Note over SW_CORE, PC: Gói ACK lặp chính xác theo đường của gói Offer 204.y để về PC
        SW_CORE->>SW_L1: Chuyển tiếp tới Lầu 1 (VLAN 204)
        SW_L1->>SW_VT: Gửi qua SW IT Room
        SW_VT->>SW_L1: Lặp sang VLAN 150
        SW_L1->>SW_CORE: Gửi ngược về Core (VLAN 150)
        SW_CORE->>SW_TRET: Gửi về SW Tầng trệt
        SW_TRET->>PC: PC chính thức nhận cấu hình IP 204.y!
    end
    
    Note over PC, HO: 💡 KHUYẾN NGHỊ TỪ CISCO (GIẢI PHÁP TRIỆT ĐỂ):<br/>- Cấu hình Spanning-Tree BPDU Guard trên SW Lầu 1 (Khóa cổng lặp vật lý)<br/>- Cấu hình DHCP Snooping (Chỉ tin tưởng cổng Uplink, chặn DHCP giả mạo)
```

##### Chẩn đoán Rò rỉ DHCP & Lưu lượng Broadcast bằng tcpdump
Khi chẩn đoán tình trạng rò rỉ DHCP hoặc kiểm tra các vấn đề broadcast trên máy trạm client, máy admin hoặc máy chủ, bạn có thể sử dụng công cụ `tcpdump` trực tiếp trên interface mạng (ví dụ: `en6`) để bắt và phân tích các gói tin DHCP (sử dụng giao thức Bootstrap Protocol qua cổng UDP 67 và 68):

```bash
# 1. Bắt gói tin DHCP tiêu chuẩn: Hiển thị thông tin cơ bản của các yêu cầu/phản hồi DHCP trên interface en6
sudo tcpdump -i en6 -n port 67 or port 68

# 2. Bắt gói tin DHCP chi tiết (Verbose): Hiển thị chi tiết các trường tùy chọn bootp (như Transaction ID, Client IP, Server Name, Bootp Flags, giaddr)
sudo tcpdump -i en6 -n -v port 67 or port 68
```
Phương pháp này giúp kỹ sư kiểm tra trường `giaddr` (IP của gateway chuyển tiếp) để xác định gói tin DHCP Discover có bị rò rỉ và tràn qua các VLAN khác hay không (phát hiện việc gộp broadcast domain ngoài ý muốn), hoặc phát hiện các DHCP server giả mạo (rogue DHCP server) đang cùng phản hồi trong mạng.

##### L2 Loop Prevention: Spanning Tree Protocol (STP) & Link Aggregation (LACP)

###### Kiến thức Lý thuyết Cisco Spanning Tree Protocol (STP / CCNA Reference) — Tích hợp Toàn bộ

Mô hình mạng STP 3 switch (Core / Distribution / Access) là trung tâm — các khối lý thuyết xung quanh đóng vai trò bổ trợ, giải thích cách mô hình vận hành:
   
   ```mermaid
flowchart TD
    classDef root fill:#ffebee,stroke:#c62828,stroke-width:3px,color:#c62828;
    classDef child fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#000;
    classDef theory fill:#f8f9fa,stroke:#ced4da,stroke-width:2px,color:#212529;
    classDef highlight fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#e65100;
    classDef secure fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20;

    %% ================= MÔ HÌNH TRUNG TÂM =================
    subgraph TOPO ["🧩 MÔ HÌNH TAM GIÁC STP (TOPOLOGY TRUNG TÂM)"]
        direction TB
        ROOT["👑 Core Switch (Root Bridge)<br/>Bridge Priority = 24576<br/><i>(Tất cả cổng đều là DP)</i>"]:::root
        DIST["🏢 Distribution Switch<br/><i>Cost tới Root = 4</i>"]:::child
        ACC["🖥️ Access Switch<br/><i>Cost tới Root = 4</i><br/>BID kém Dist → Bị khóa cổng"]:::child

        ROOT <==>|"📤 DP (Forward) ────── 📥 RP (Root Port)"| DIST
        ROOT <==>|"📤 DP (Forward) ────── 📥 RP (Root Port)"| ACC
        DIST -.-x|"📤 DP (Forward) ────── 🚫 BP (Khóa để phá Loop)"| ACC
    end

    %% ================= LÝ THUYẾT NỀN TẢNG =================
    subgraph ELEC ["🏆 1. Bầu chọn Root Bridge"]
        direction TB
        R1["<b>BPDU</b> mang Bridge ID (BID) trao đổi mỗi 2s"]:::theory
        R2["<b>BID = Priority + MAC Address</b><br/>(Mặc định: 32768)"]:::theory
        R3["Switch có <b>BID thấp nhất</b> → Root Bridge"]:::highlight
        R1 ~~~ R2 ~~~ R3
    end

    subgraph ROLES ["📋 2. Bầu chọn Vai trò Cổng (Port Roles)"]
        direction TB
        ROLES_RP["📥 <b>Root Port (RP):</b> Cổng tốt nhất về Root.<br/><i>(Mỗi Non-Root Switch chỉ có 1 RP)</i>"]:::theory
        ROLES_DP["📤 <b>Designated Port (DP):</b> Cổng đại diện Segment.<br/><i>(Root Bridge có 100% cổng là DP)</i>"]:::theory
        ROLES_BP["🚫 <b>Blocked Port (BP):</b> Cổng bị khóa phá Loop.<br/><i>(Dự phòng: Mở lại khi đứt cáp chính)</i>"]:::highlight
        ROLES_RP ~~~ ROLES_DP ~~~ ROLES_BP
    end

    subgraph COST ["📊 3. Tính toán Path Cost (IEEE 802.1D / RSTP)"]
        direction TB
        C1["10 Mbps → Cost: 100 / 2,000,000"]:::theory
        C2["100 Mbps → Cost: 19 / 200,000"]:::theory
        C3["<b>1 Gbps → Cost: 4 / 20,000</b>"]:::highlight
        C4["10 Gbps → Cost: 2 / 2,000"]:::theory
        C1 ~~~ C2 ~~~ C3 ~~~ C4
    end

    %% ================= BẢO MẬT & TỐI ƯU =================
    subgraph SECURE ["🛡️ 4. STP Security & Bảo vệ Cổng"]
        direction TB
        E1["⚡ <b>PortFast:</b> Bỏ qua Listening/Learning → Forwarding ngay.<br/><i>(Chỉ dùng cho cổng nối PC/Server)</i>"]:::secure
        E2["🚫 <b>BPDU Guard:</b> Nhận BPDU lạ → Đưa cổng vào Err-Disable.<br/><i>(Tránh ai đó cắm Switch lạ vào mạng)</i>"]:::secure
        F1["👑 <b>Root Guard:</b> Cấu hình trên DP của Core.<br/><i>(Chống Switch lạ tự xưng làm Root Bridge)</i>"]:::secure
        F2["🔄 <b>Loop/UDLD Guard:</b> Tránh đứt cáp quang 1 chiều.<br/><i>(Chặn lỗi unidirectional link)</i>"]:::secure
        E1 ~~~ E2 ~~~ F1 ~~~ F2
    end

    subgraph ENTERPRISE ["🏢 5. Mô hình Doanh nghiệp (LACP & RSTP)"]
        direction TB
        ENT1["⚙️ <b>Rapid-PVST+ (802.1w):</b><br/>Chạy STP riêng cho từng VLAN. Hội tụ nhanh (1-5s)."]:::highlight
        ENT2["🔗 <b>EtherChannel / LACP:</b><br/>Gộp nhiều cáp vật lý thành 1 Port-Channel logic.<br/><i>STP coi đây là 1 liên kết → Không bị khóa nhầm cổng.</i>"]:::highlight
        ENT3["⚖️ <b>Traffic Engineering:</b><br/>VLAN 10 qua Link 1, VLAN 20 qua Link 2 (Cân bằng tải)."]:::highlight
        ENT1 ~~~ ENT2 ~~~ ENT3
    end

    %% ================= KẾT NỐI BỐ CỤC =================
    ELEC --> TOPO
    ROLES --> TOPO
    COST --> TOPO
    TOPO --> SECURE
    TOPO --> ENTERPRISE
   ```

##### Cấu hình Cisco Tham khảo

###### Edge Port Security (Cổng Access Biên)
```cisco
interface GigabitEthernet1/0/24
 description USER-PC-ACCESS
 switchport mode access
 switchport access vlan 150
 spanning-tree portfast
 spanning-tree bpduguard enable
 spanning-tree recovery cause bpduguard   ! Tự động khôi phục cổng err-disabled
 spanning-tree recovery interval 300      ! Khôi phục sau 5 phút (300 giây)
```

###### Trunk & Fiber Protection (Bảo vệ Đường Trunk & Cáp Quang)
```cisco
! --- Cấu hình trên Core Switch (Cổng hướng xuống) ---
interface GigabitEthernet1/0/1
 description TO-ACCESS-SWITCH-01
 switchport mode trunk
 spanning-tree guard root                  ! Bật Root Guard (Ngăn cướp ngôi Root)
 udld port aggressive                      ! Bật UDLD (Chống đứt cáp 1 chiều)

! --- Cấu hình trên Access Switch (Cổng hướng lên) ---
interface GigabitEthernet1/0/1
 description TO-CORE-SWITCH
 switchport mode trunk
 spanning-tree guard loop                  ! Bật Loop Guard (Chống Loop khi mất BPDU)
 udld port aggressive                      ! Bật UDLD (Chống đứt cáp 1 chiều)
```

##### Spanning Tree Diagnostics & Fiber Failover (Quy trình Debug CLI & Khôi phục sự cố)

Khi xảy ra Layer 2 Loop hoặc bão broadcast (Broadcast Storm), CPU của switch sẽ tăng vọt lên 99-100%, bảng MAC di chuyển liên tục (MAC Flapping) khiến mạng bị nghẽn hoàn toàn. Dưới đây là các công cụ và quy trình xử lý thực tế trên terminal của Cisco Switch:

###### 1. Giám sát Terminal và Log Hệ thống (Terminal Logging)
- **Terminal Monitor**: Khi kết nối qua SSH/Telnet, log hệ thống mặc định không hiển thị. Bắt buộc phải chạy lệnh sau để in log trực tiếp ra cửa sổ terminal hiện tại:
  ```bash
  Switch# terminal monitor
  ```
- **Tắt Monitor**: Để tắt in log trực tiếp:
  ```bash
  Switch# terminal no monitor
  ```
- **Logging Level**: Cấu hình mức độ log hiển thị chi tiết (debugging level) để thu thập thông tin:
  ```cisco
  Switch(config)# logging monitor debugging
  Switch(config)# logging console debugging
  ```
- **Xem Log Buffer**: Khi console/terminal bị đơ do nghẽn, kiểm tra bộ nhớ đệm log là cách an toàn nhất:
  ```bash
  Switch# show logging
  ```

###### 2. Công cụ Debug STP thời gian thực (Cảnh báo: Ảnh hưởng hiệu năng)
- > [!WARNING]
  > **CẢNH BÁO NGUY HIỂM CPU**: Chạy các lệnh `debug` trên Control Plane trong khi xảy ra Broadcast Storm có thể làm Switch bị quá tải hoàn toàn và treo thiết bị (Crash). Luôn chuẩn bị sẵn lệnh tắt debug khẩn cấp.
- **Theo dõi sự kiện STP**:
  ```bash
  Switch# debug spanning-tree events        ! Xem sự thay đổi trạng thái cổng (Blocking -> Forwarding) và Topology Change Notifications (TCN)
  ```
- **Theo dõi gói tin BPDU**:
  ```bash
  Switch# debug spanning-tree bpdu          ! Xem chi tiết nội dung BPDU gửi/nhận (Chỉ nên bật khi cần trace switch lạ gửi BPDU)
  ```
- **Dừng debug khẩn cấp (Undebug)**:
  Khi CPU switch tăng cao hoặc log tràn màn hình, chạy ngay lệnh sau để tắt toàn bộ tiến trình debug:
  ```bash
  Switch# undebug all                      ! Tắt tất cả debug đang chạy
  ! Hoặc lệnh viết tắt nhanh:
  Switch# un all
  ```
- **Kiểm tra các tiến trình debug đang chạy**:
  ```bash
  Switch# show debugging
  ```

###### 3. Kiểm tra trạng thái STP & EtherChannel qua các lệnh Show
- **Xem tổng quan STP**:
  ```bash
  Switch# show spanning-tree summary       ! Xem chế độ STP (PVST/MST), số lượng port ở trạng thái Forwarding/Blocking
  ```
- **Xem chi tiết STP của một VLAN**:
  ```bash
  Switch# show spanning-tree vlan 150      ! Xem Root Bridge ID, Bridge ID của switch hiện tại, Port Cost và Port Role
  ```
- **Xác định nguồn phát TCN (Topology Change)**:
  ```bash
  Switch# show spanning-tree detail | include ieee|occur|from|is
  ! Output sẽ chỉ ra cổng nào vừa up/down khiến STP phải tính toán lại cây
  ```
- **Kiểm tra trạng thái EtherChannel/LACP**:
  ```bash
  Switch# show etherchannel summary        ! Xem trạng thái Port-Channel (yêu cầu trạng thái 'U' - Up và 'P' - Bundled in Port-Channel)
  ```
- **Kiểm tra thông tin đối tác LACP**:
  ```bash
  Switch# show lacp neighbor               ! Xem thông tin LACP từ switch đối diện để đảm bảo cấu hình khớp (Active/Passive)
  ```
- **Kiểm tra trạng thái của từng cổng trong EtherChannel**:
  ```bash
  Switch# show etherchannel port           ! Xem chi tiết trạng thái của các cổng vật lý được gộp trong Port-Channel
  ```
- **Kiểm tra bảng địa chỉ MAC (MAC Address Table)**:
  ```bash
  Switch# show mac address-table           ! Xem bảng địa chỉ MAC tổng quát học được trên switch (gồm VLAN và port)
  Switch# show mac address-table address 001a.a1b2.c3d4  ! Tra cứu nhanh một địa chỉ MAC cụ thể đang nằm trên cổng nào
  ```
- **Kiểm tra cấu hình VLAN**:
  ```bash
  Switch# show vlan brief                  ! Xem danh sách các VLAN đang hoạt động và các cổng vật lý tương ứng
  ```
- **Kiểm tra thiết bị kết nối lân cận qua CDP & LLDP**:
  ```bash
  Switch# show cdp neighbors               ! Xem tóm tắt thông tin các thiết bị Cisco kết nối trực tiếp (switch, router)
  Switch# show cdp neighbors detail        ! Xem chi tiết thông tin lân cận (gồm cả địa chỉ IP quản trị của switch đối diện)
  ! Đối với các thiết bị hãng khác hoặc AP không dây (LLDP cần được bật toàn cục):
  Switch(config)# lldp run                 ! Kích hoạt giao thức LLDP trên toàn bộ switch
  Switch# show lldp neighbors              ! Xem chi tiết thiết bị lân cận không thuộc Cisco (như AP UniFi, server...)
  ```

---

#### 1.3. Dự phòng Gateway Đầu vào Layer 3 & Giám sát IP SLA WAN (L3 Ingress Gateway Redundancy & IP SLA WAN Tracking)

##### Use Case
Đảm bảo dự phòng liên kết WAN có tính sẵn sàng cao và tự động chuyển đổi tuyến đường động tại biên Layer 3 để ngăn ngừa mất kết nối (black-holing) khi cổng gateway ISP tiếp theo gặp sự cố.

##### Problem / Scenario & Solution
**Bài toán:** Định tuyến tĩnh cơ bản trên L3 Core Switch chỉ trỏ lưu lượng tới một gateway duy nhất. Nếu gateway này gặp sự cố hoặc mất kết nối WAN, cổng vật lý kết nối giữa switch và firewall vẫn giữ trạng thái `UP`, khiến tuyến tĩnh chính vẫn hoạt động trong bảng định tuyến và gây mất kết nối (black-holing). Hơn nữa, trong môi trường triển khai tường lửa dị thể (sử dụng 2 hãng khác nhau như FortiGate và Sophos), việc thiết lập cụm HA (Active-Passive) tiêu chuẩn là bất khả thi vì hai thiết bị khác hãng không thể đồng bộ phiên kết nối (session state) hay chạy chung giao thức heartbeat.
**Giải pháp:** Đặt hai firewall chạy độc lập trên các IP cổng LAN khác nhau: FortiGate (Chính) tại `192.168.10.1` và Sophos XG (Dự phòng) tại `192.168.10.2`.
1. **Dự phòng Gateway LAN (Switch Core):** Cấu hình **Cisco IP SLA Tracking** trên Switch Core để liên tục ping IP của Firewall Chính (`192.168.10.1`). Nếu Firewall Chính gặp sự cố vật lý hoặc lỗi phần mềm và ngừng phản hồi, Switch Core sẽ tự động rút tuyến tĩnh mặc định chính và chuyển hướng toàn bộ traffic sang Firewall Dự phòng (`192.168.10.2`, AD 10).
2. **Dự phòng Đường truyền WAN (Firewalls):** Thay vì giám sát thủ công trên Switch, mỗi firewall sẽ tự động chạy cơ chế **SD-WAN** (hoặc Link Monitor) để quản lý đa đường truyền ISP, thực hiện đo kiểm WAN SLA tới các DNS công cộng (như `8.8.8.8`) để tự động failover giữa đường WAN1 (chính) và WAN2 (dự phòng).

##### Dự phòng Gateway Đầu vào Layer 3 & SD-WAN WAN SLA
Switch Core L3 quản lý tính dự phòng ingress giữa hai thiết bị firewall khác hãng sử dụng Cisco IP SLA, trong khi từng firewall độc lập quản lý tính dự phòng egress hướng Internet thông qua tính năng SD-WAN SLA.

```cisco
! --- Cấu hình Cisco L3 Core Switch IP SLA & Routing cho 2 hãng Firewall ---
ip sla 1
 icmp-echo 192.168.10.1 source-interface GigabitEthernet1/0/1  ! Ping kiểm tra Firewall chính (FortiGate)
 threshold 250                                                ! Ngưỡng timeout (ms)
 timeout 1000                                                 ! Thời gian chờ phản hồi (ms)
 frequency 5                                                  ! Tần suất ping (giây)
exit
ip sla schedule 1 start-time now life forever

!
track 1 ip sla 1 reachability
 delay down 10 up 30                                         ! Chống dao động link: trễ down 10s, up 30s
exit

!
ip route 0.0.0.0 0.0.0.0 192.168.10.1 track 1                ! Tuyến chính đi qua FortiGate
ip route 0.0.0.0 0.0.0.0 192.168.10.2 10                     ! Tuyến dự phòng đi qua Sophos (AD 10)
```

```cisco
! --- Cấu hình SD-WAN Member & SLA Health Check trên FortiGate ---
config system sdwan
    config members
        edit 1
            set interface "wan1"
            set gateway 203.0.113.1                          ! Gateway ISP 1
        next
        edit 2
            set interface "wan2"
            set gateway 198.51.100.1                         ! Gateway ISP 2
        next
    end
    config health-check
        edit "DNS_SLA"
            set server "8.8.8.8"                             ! IP kiểm tra WAN SLA
            set members 1 2
            set proto ping
            set interval 5
            set failtime 3
            set recoverytime 5
        next
    end
end
```

##### L3 Ingress Redundancy & SLA Probe Topology
```mermaid
graph TD
    classDef sw fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef fw fill:#ffebee,stroke:#c62828,stroke-width:2px;
    classDef internet fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;

    %% Elements
    CoreSW["L3 Core Switch (Cisco 3650)"]:::sw
    
    FW_Primary["Firewall Chính (FortiGate)<br/>IP: 192.168.10.1"]:::fw
    FW_Backup["Firewall Dự phòng (Sophos XG)<br/>IP: 192.168.10.2"]:::fw
    
    Internet_ISP1((ISP 1: WAN Chính)):::internet
    Internet_ISP2((ISP 2: WAN Dự phòng)):::internet

    %% Core SLA Probe
    CoreSW -->|SLA 1: ICMP Echo tới IP 192.168.10.1| FW_Primary

    %% LAN Routing failover
    CoreSW == "Tuyến mặc định chính (Track 1) ==> IP: 192.168.10.1" ==> FW_Primary
    CoreSW -. "Tuyến mặc định phụ (AD 10) -> IP: 192.168.10.2" .-> FW_Backup

    %% Firewall Egress (SD-WAN SLA)
    FW_Primary -->|SD-WAN Member 1| Internet_ISP1
    FW_Primary -.->|SD-WAN Member 2| Internet_ISP2
    
    FW_Backup -->|SD-WAN Member 1| Internet_ISP1
    FW_Backup -.->|SD-WAN Member 2| Internet_ISP2

    %% Link styles
    style CoreSW fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
```

##### Chi tiết Kỹ thuật (Technical Details)
| Thành phần / Khái niệm | Công nghệ | Mô tả |
| :--- | :--- | :--- |
| **Dự phòng LAN-side Ingress** | **Cisco IP SLA Tracking** | Switch Core giám sát IP LAN của Firewall chính (`192.168.10.1`) và tự động chuyển hướng sang Firewall dự phòng (`192.168.10.2` AD 10) nếu mất kết nối. |
| **Dự phòng giữa 2 Hãng khác nhau** | **Tracked Static Routes** | Giải quyết vấn đề không thể chạy HA Cluster đồng bộ giữa FortiGate và Sophos bằng cách định tuyến động tại lớp Switch L3. |
| **Dự phòng WAN-side Egress** | **Firewall SD-WAN SLA** | Trên mỗi firewall, tính năng SD-WAN đo kiểm chất lượng link (ping tới `8.8.8.8`) để tự động điều phối traffic đi ra ngoài qua ISP 1 hoặc ISP 2. |

---

#### 1.4. Hạ tầng Mạng Không dây Doanh nghiệp Đa SSID (UniFi Deployment)

##### Use Case
Cung cấp quyền truy cập không dây bảo mật, mật độ cao và cô lập cho nhân viên và học viên/khách hàng trên các tầng văn phòng chi nhánh trong khi vẫn duy trì sự cô lập tuyệt đối đối với mặt phẳng quản trị (management plane).

##### Problem / Scenario & Solution
**Bài toán:** Thiết lập mạng không dây gồm nhiều điểm truy cập (AP) sử dụng các thiết bị **UAP AC LR** và **UniFi Network Controller** (chạy tại IP `192.168.1.252`) sao cho lưu lượng khách/học viên được cô lập hoàn toàn khỏi mạng nội bộ của nhân viên và giao diện quản trị của các AP.
**Giải pháp:** Cô lập lưu lượng quản trị AP vào **VLAN 8/9** (Mặt phẳng quản trị) và lưu lượng người dùng vào các VLAN riêng biệt (SSID `Nhanvien-WiFi` map với **VLAN 168**, và SSID `Hocvien-WiFi` / portal map với **VLAN 368**). Cấu hình các cổng access switch Cisco làm đường trunk với **Native VLAN 8/9** để phân phối các frame quản lý không tag đến AP để controller tự động nhận diện (zero-touch adoption) và cấp phát DHCP, đồng thời gắn tag (tagging) các VLAN 168 và 368 để đảm bảo an toàn và cô lập mạng.

##### Sơ đồ Kiến trúc (Architecture Diagram)
```mermaid
graph TD
    %% Styling Definitions
    classDef sw fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef controller fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px;
    classDef ap fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef client fill:#eceff1,stroke:#37474f,stroke-width:1px;

    %% TRỤ SỞ CHÍNH / TRUNG TÂM DỮ LIỆU
    subgraph HO_Core ["Core Mạng / Gateway Trụ sở"]
        CoreSwitch["Switch Core Layer 3 - DHCP Relay cho các VLAN 8, 9, 168, 368"]:::sw
        UniFiController["UniFi Network Controller - IP Quản trị: 192.168.1.252"]:::controller
    end

    %% SWITCH ACCESS
    subgraph Access_Layer ["Lớp Switch Access (Văn phòng Chi nhánh Cần Thơ)"]
        AccessSwitch["Switch Access Cisco - Cấu hình Native VLAN 8/9 trên các cổng AP"]:::sw
    end

    %% CÁC BỘ PHÁT SÓNG AP
    subgraph Wireless_APs ["Các Điểm Truy cập AP (UAP AC LR)"]
        AP_Tret["AP Tầng trệt - IP: 172.18.9.10 (VLAN 9)"]:::ap
        AP_L1["AP Lầu 1 - IP: 172.18.9.17 (VLAN 9)"]:::ap
        AP_L2["AP Lầu 2 - IP: 172.18.9.22 (VLAN 9)"]:::ap
    end

    %% WIRELESS CLIENTS & SSIDs
    subgraph Client_Segments ["Phân khúc Người dùng Không dây"]
        SSID_NhanVien["SSID: Nhanvien-WiFi (VLAN 168) - Bảo mật WPA-Personal"]
        SSID_HocVien["SSID: Hocvien-WiFi (VLAN 368) - Bảo mật WPA-Personal / Portal"]
        
        Staff_Device["Laptop / Điện thoại Nhân viên - Cấp IP động từ VLAN 168"]:::client
        Student_Device["Máy tính bảng / Điện thoại Học viên - Cấp IP động từ VLAN 368"]:::client
    end

    %% CONNECTIONS
    CoreSwitch <--> UniFiController
    CoreSwitch == "Đường Trunk (VLANs 8, 9, 168, 368)" ==> AccessSwitch

    %% Access Switch to APs - Trunk with Native VLAN
    AccessSwitch == "Switchport Mode Trunk, Native VLAN 8/9 (Quản lý không tag), Cho phép: 8, 9, 168, 368" ==> AP_Tret
    AccessSwitch == "Switchport Mode Trunk, Native VLAN 8/9 (Quản lý không tag), Cho phép: 8, 9, 168, 368" ==> AP_L1
    AccessSwitch == "Switchport Mode Trunk, Native VLAN 8/9 (Quản lý không tag), Cho phép: 8, 9, 168, 368" ==> AP_L2

    %% APs broadcast SSIDs
    AP_Tret -. Phát sóng SSID .-> SSID_NhanVien
    AP_L1 -. Phát sóng SSID .-> SSID_HocVien
    AP_L2 -. Phát sóng SSID .-> SSID_HocVien

    %% Clients connect to SSIDs
    SSID_NhanVien === Staff_Device
    SSID_HocVien === Student_Device

    %% Styling classes
    class AP_Tret,AP_L1,AP_L2 ap;
```

##### Chi tiết Kỹ thuật (Technical Details)
```cisco
! --- Cisco Switchport Configuration for UniFi APs ---
interface GigabitEthernet1/0/12
 description CONNECT-TO-UNIFI-AP-LR
 switchport trunk encapsulation dot1q
 switchport trunk native vlan 9      ! Management VLAN (APs nhận IP Quản trị không tag)
 switchport trunk allowed vlan 8,9,168,368
 switchport mode trunk
 spanning-tree portfast trunk       ! Kích hoạt PortFast giúp AP được nhận diện lập tức
```

---

#### 1.5. Biên Firewall Doanh nghiệp & Kỹ thuật NAT/PAT (FortiGate & Sophos Edge Firewall & NAT/PAT)

##### Use Case
Cho phép các thiết bị trong mạng nội bộ (LAN) truy cập Internet an toàn bằng cách ẩn địa chỉ IP nội bộ, đồng thời công khai các dịch vụ máy chủ nội bộ (Web, API, VoIP...) ra ngoài Internet thông qua cơ chế chuyển đổi địa chỉ NAT/PAT trên thiết bị tường lửa FortiGate và Sophos XG.

##### Problem / Scenario & Solution
**Bài toán:** Các máy tính và máy chủ trong mạng doanh nghiệp sử dụng dải IP tư nhân (RFC 1918) không thể định tuyến trên Internet. Khi gửi gói tin ra ngoài, chúng cần một cơ chế thay thế IP nguồn LAN thành IP công cộng (Public WAN IP). Ngược lại, doanh nghiệp sở hữu các máy chủ dịch vụ đặt trong vùng LAN (ví dụ: máy chủ Web chạy tại IP `192.168.10.50` cổng `TCP 8443`) cần được khách hàng từ ngoài Internet truy cập qua duy nhất một địa chỉ IP WAN công cộng của doanh nghiệp trên cổng bảo mật tiêu chuẩn (ví dụ: `TCP 443`) mà không làm lộ sơ đồ mạng LAN bên trong.
**Giải pháp:** Triển khai các chính sách chuyển đổi địa chỉ mạng (NAT) trên Firewall biên:
1. **Source NAT (SNAT / Masquerade) cho lưu lượng đi ra (Outbound):** Thay đổi địa chỉ IP nguồn private thành địa chỉ IP WAN public của firewall, sử dụng tính năng PAT (Port Address Translation) để nhiều thiết bị LAN dùng chung một IP public thông qua các port nguồn khác nhau.
2. **Destination NAT (DNAT / Port Forwarding) cho lưu lượng đi vào (Inbound):** Ánh xạ lưu lượng từ bên ngoài gửi tới IP WAN public của firewall trên cổng chỉ định, tự động chuyển hướng đến IP private và cổng dịch vụ của máy chủ nội bộ tương ứng.

##### Quy trình Hoạt động & Luồng Gói tin NAT (NAT Packet Flow)
Sơ đồ dưới đây mô tả sự thay đổi địa chỉ IP và Port của gói tin khi đi qua firewall biên:

```mermaid
sequenceDiagram
    autonumber
    participant LAN as Máy trạm LAN (192.168.10.15)
    participant FW as Firewall Biên (FortiGate / Sophos)
    participant WAN as Máy chủ Web ngoài (8.8.8.8)

    Note over LAN, WAN: LUỒNG ĐI RA: Source NAT (SNAT / Masquerade)
    LAN->>FW: Gói tin đi ra: Src=192.168.10.15:49152 -> Dst=8.8.8.8:8443
    Note over FW: Firewall thực hiện SNAT (Masquerade):<br/>Đổi IP nguồn thành IP WAN (203.0.113.50)<br/>& gán port nguồn PAT động (12345)
    FW->>WAN: Gói tin sau dịch: Src=203.0.113.50:12345 -> Dst=8.8.8.8:8443

    Note over LAN, WAN: LUỒNG ĐI VÀO: Destination NAT (DNAT / Port Forwarding / VIP)
    WAN->>FW: Yêu cầu từ ngoài: Src=8.8.8.8:54321 -> Dst=203.0.113.50:443
    Note over FW: Firewall thực hiện DNAT / Ánh xạ VIP:<br/>Đổi IP đích thành IP Máy chủ Web LAN (192.168.10.50)<br/>& đổi cổng đích từ TCP 443 sang TCP 8443
    FW->>LAN: Gói tin sau dịch: Src=8.8.8.8:54321 -> Dst=192.168.10.50:8443
```

##### Triển khai cụ thể trên Thiết bị

###### 1. Cấu hình trên Firewall FortiGate
FortiGate quản lý Destination NAT thông qua đối tượng **Virtual IP (VIP)** và tích hợp cấu hình Source NAT trực tiếp vào chính sách bảo mật (Firewall Policy).

- **Khái niệm Source NAT (SNAT / Masquerade) trên FortiGate:**
  * **Masquerade (Sử dụng IP của cổng ra - Outgoing Interface Address):** Bật NAT trực tiếp trong Firewall Policy và chọn `Use Outgoing Interface Address`. Đây là cơ chế PAT động mặc định của FortiGate, phù hợp cho IP WAN động (DHCP, PPPoE). Khi link bị flap và đổi IP WAN, FortiGate sẽ xóa sạch bảng conntrack của interface đó để ép client kết nối lại bằng IP mới.
  * **SNAT Tĩnh (Dynamic IP Pool):** Chọn cấu hình `Use Dynamic IP Pool` (với chế độ Overload hoặc One-to-One) và gán lưu lượng đi ra các pool IP tĩnh public được định nghĩa sẵn. Yêu cầu IP WAN tĩnh cố định. Tải CPU rất thấp vì thiết bị không cần kiểm tra lại IP cổng WAN cho mỗi gói tin. Khi rớt link tạm thời, FortiGate giữ lại cache bảng conntrack để chờ phục hồi.
- **Destination NAT (Inbound Port Forwarding qua VIP):**
  Tạo đối tượng VIP định nghĩa IP WAN public, IP LAN private và cổng dịch vụ tương ứng, sau đó gọi VIP này trong chính sách bảo mật cho phép luồng WAN -> LAN.

```cisco
! --- Cấu hình FortiGate CLI cho NAT ---

! 1. Tạo đối tượng Destination NAT (Virtual IP kèm Port Forwarding)
config firewall vip
    edit "VIP_Web_Server"
        set extip 203.0.113.50                  ! IP WAN Public của Firewall
        set extport 443                         ! Cổng dịch vụ công khai ra ngoài Internet
        set mappedip 192.168.10.50              ! IP Private của máy chủ nội bộ
        set mappedport 8443                     ! Cổng thực tế máy chủ đang lắng nghe
        set portforward enable                  ! Cho phép chuyển dịch port (PAT)
        set protocol tcp                        ! Giao thức TCP
    next
end

! 2. Áp dụng Destination NAT vào Firewall Policy đi vào (WAN -> LAN)
config firewall policy
    edit 10
        set name "Cho_Phep_Inbound_HTTPS"
        set srcintf "wan1"
        set dstintf "internal"
        set srcaddr "all"
        set dstaddr "VIP_Web_Server"            ! Trỏ tới đối tượng VIP vừa tạo
        set action accept
        set schedule "always"
        set service "HTTPS"                     ! Cho phép cổng dịch vụ HTTPS đi vào
    next
end

! 3. Cấu hình Firewall Policy đi ra với SNAT/Masquerade (LAN -> WAN)
config firewall policy
    edit 20
        set name "LAN_ra_Internet"
        set srcintf "internal"
        set dstintf "wan1"
        set srcaddr "all"
        set dstaddr "all"
        set action accept
        set schedule "always"
        set service "ALL"
        set nat enable                          ! Kích hoạt Source NAT (IP Masquerade)
    next
end
```

###### 2. Cấu hình trên Firewall Sophos XG
Sophos XG tách biệt hoàn toàn bảng chính sách bảo mật (Firewall Rules) và bảng chính sách dịch địa chỉ (NAT Rules).

- **Khái niệm Source NAT (SNAT / Masquerade) trên Sophos XG:**
  * **Masquerade (SNAT Động):** Cấu hình trong NAT Rule với `Translated Source (SNAT) = MASQ`. Sophos sẽ tự động sử dụng IP của interface WAN ra. Phù hợp nhất cho IP WAN động (PPPoE/DHCP). Khi cổng PPPoE rớt và nhận lại IP mới, Sophos lập tức xóa sạch bảng conntrack của interface đó.
  * **SNAT Tĩnh:** Cấu hình `Translated Source (SNAT) = [IP Host Object / IP Range / IP Pool]`. Ánh xạ dải mạng LAN ra các địa chỉ IP tĩnh public cụ thể được chỉ định trước. Tải CPU thấp và giữ lại bảng conntrack chờ phục hồi khi xảy ra link flap.
- **Destination NAT (Inbound DNAT Rule):**
  Tạo một NAT Rule ánh xạ địa chỉ đích ban đầu (IP WAN) sang địa chỉ đích đã dịch (IP Máy chủ Web), đồng thời cấu hình chuyển dịch port trong phần dịch vụ (Original Service sang Translated Service).

```cisco
! --- Cấu trúc Logic Cấu hình Sophos XG ---

! 1. NAT Rule cho lưu lượng đi ra (LAN -> WAN IP Masquerade)
NAT Rule: "SNAT_LAN_to_WAN"
  Original Source: "LAN_Subnet"                ! Xác định dải mạng nội bộ nguồn gửi gói tin đi (ví dụ: 192.168.10.0/24)
  Translated Source: "MASQ"                     ! Tự động dịch chuyển IP nguồn thành IP cổng WAN đang hoạt động (Masquerade)
  Original Destination: "Any"                   ! Áp dụng cho mọi lưu lượng đi ra ngoài Internet
  Translated Destination: "Original"            ! Giữ nguyên địa chỉ IP đích ban đầu (không NAT đích)
  Original Service: "Any"                       ! Áp dụng cho mọi giao thức/cổng dịch vụ (TCP/UDP/ICMP)
  Translated Service: "Original"                ! Giữ nguyên cổng đích ban đầu (không đổi port)
  Inbound Interface: "LAN"                      ! Chỉ áp dụng cho gói tin đi vào từ cổng LAN
  Outbound Interface: "WAN"                     ! Chỉ áp dụng cho gói tin đi ra cổng WAN hướng Internet

! 2. NAT Rule cho lưu lượng đi vào (DNAT Port Forwarding)
NAT Rule: "DNAT_WAN_to_HTTPS_Server"
  Original Source: "Any"
  Translated Source: "Original"
  Original Destination: "WAN_Port_IP"           ! IP Public cổng WAN (203.0.113.50)
  Translated Destination: "Web_Server_IP"       ! IP Private của máy chủ (192.168.10.50)
  Original Service: "HTTPS_443"                 ! Cổng công khai ban đầu
  Translated Service: "Custom_8443"              ! Cổng dịch vụ thực tế trong LAN
  Inbound Interface: "WAN"
  Outbound Interface: "LAN"

! 3. Firewall Rule kèm theo (Cho phép lưu lượng đi qua Firewall)
Firewall Rule: "Allow_HTTPS_to_Server"
  Source Zone: "WAN"
  Source Networks: "Any"
  Destination Zone: "LAN"
  Destination Networks: "Web_Server_IP"         ! Phải trỏ tới IP private đã dịch
  Services: "Custom_8443"                       ! Cổng dịch vụ được phép truy cập
  Action: "Accept"
```

##### Chi tiết Kỹ thuật (Technical Details)
| Loại dịch địa chỉ | Tên thường gọi | Chức năng chính | Thành phần cấu hình (FortiGate) | Thành phần cấu hình (Sophos) |
| :--- | :--- | :--- | :--- | :--- |
| **Source NAT** | **IP Masquerade / SNAT** | Dịch IP private nội bộ thành IP public để truy cập Internet. | Policy: `set nat enable` | NAT Rule: `Translated Src = MASQ` |
| **Destination NAT** | **Port Forwarding / DNAT** | Ánh xạ IP public và cổng dịch vụ vào IP private của máy chủ nội bộ. | Virtual IP Object (VIP) | NAT Rule: `Translated Dst = Server` |
| **Port Address Translation** | **PAT / Overload** | Dịch chuyển nhiều IP nội bộ sang một IP public duy nhất bằng cách thay đổi cổng nguồn. | Ánh xạ port động tự động | Ánh xạ port động tự động |

---

#### 1.6. Bất thường MAC/IP: Thiết bị "nhảy" giữa hai IP (Proxy ARP & Stale ARP Cache)

##### Use Case
Chẩn đoán và xử lý sự cố sai lệch Layer 2/Layer 3 khi cùng một địa chỉ MAC được ghi nhận phía sau hai địa chỉ IP khác nhau trên các switch khác nhau, khiến `traceroute` nhảy sang một hop bất thường.

##### Problem / Scenario & Solution
**Bài toán:** Một địa chỉ MAC `0050.5680.13d7` được ghi nhận phía sau hai IP khác nhau trên hai core switch:
- Trên `Core-SW-Secondary`, IP `192.168.1.223` ánh xạ tới MAC `0050.5680.13d7`.
- Trên `Core-SW-HO`, IP `192.168.1.123` ánh xạ tới **cùng** MAC `0050.5680.13d7`, trong khi `192.168.1.223` ở đó lại ánh xạ tới một MAC **khác** là `0050.5680.ebc9`.
- Khi chạy `traceroute 192.168.1.223` từ `Core-SW-Secondary`, gói tin lại nhảy sang hop `.123` thay vì `.223`.

**Giải pháp:** Xác định nguyên nhân gốc do hành vi phản hồi của thiết bị sở hữu MAC. Khi `Core-SW-Secondary` gửi gói probe tới MAC `0050.5680.13d7`, thiết bị thực sự giữ MAC đó đang cấu hình IP `192.168.1.123` trên card mạng (như quan sát được trên `Core-SW-HO`). Khi nhận gói ICMP có `TTL=1`, thiết bị trả về ICMP *Time Exceeded* bằng **IP nguồn thật `192.168.1.123`**, vì vậy `traceroute` hiển thị hop 1 là `.123`.

##### Sơ đồ Luồng Sự cố (Scenario Flow Diagram)
```mermaid
graph TD
    classDef switch fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef vm fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px;
    classDef action fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px;

    SW_SEC["Core-SW-Secondary<br/>(ARP cache: .223 → 0050.5680.13d7)"]:::switch
    SW_HO["Core-SW-HO<br/>(ARP cache: .123 → 0050.5680.13d7)<br/>(.223 → 0050.5680.ebc9)"]:::switch

    VM["VM Router/Firewall (VMware)<br/>MAC thật: 0050.5680.13d7<br/>IP cấu hình: 192.168.1.123<br/>Proxy ARP: ENABLED"]:::vm

    ARP1["Core-SW-Secondary gửi ARP request cho 192.168.1.223"]:::action
    Proxy["VM trả lời bằng Proxy ARP:<br/>trả về MAC của chính nó 0050.5680.13d7"]:::action
    Probe["Core-SW-Secondary gửi probe (ICMP TTL=1) tới MAC 0050.5680.13d7"]:::action
    TimeEx["VM trả lời ICMP Time Exceeded<br/>từ IP nguồn thật 192.168.1.123"]:::action

    SW_SEC -->|Entry ARP cũ / Proxy ARP| VM
    SW_HO -->|Entry ARP thật| VM
    SW_SEC -->|1| ARP1
    ARP1 -->|2| Proxy
    Proxy -->|Cache MAC 0050.5680.13d7| SW_SEC
    SW_SEC -->|3| Probe
    Probe -->|4 ICMP TTL=1| VM
    VM -->|"5 ICMP Time Exceeded (Src=.123)"| TimeEx
    TimeEx -. "traceroute hop 1 hiện .123" .-> SW_SEC
```

##### Các nguyên nhân thực tế có thể gặp
1. **Proxy ARP trên thiết bị `.123`:** Thiết bị tại `192.168.1.123` (thường là VM Router/Firewall trên VMware) đang bật **Proxy ARP**. Khi `Core-SW-Secondary` gửi ARP request cho `.223`, thiết bị `.123` trả lời bằng chính MAC `0050.5680.13d7`.
2. **Stale ARP cache trên `Core-SW-Secondary`:** Bảng ARP giữ entry cũ (`Age = 176 min`) và chưa cập nhật sang MAC mới `0050.5680.ebc9`.
3. **Trùng IP hoặc Alias IP:** Thiết bị mang MAC `0050.5680.13d7` được cấu hình nhiều secondary/virtual IP, gồm cả `.123` và `.223`.

##### Các bước xử lý & kiểm chứng
**Bước 1: Xóa ARP cache trên `Core-SW-Secondary` để học lại**
```text
clear ip arp 192.168.1.223
clear ip arp 192.168.1.123
```

**Bước 2: Ping lại từ `Core-SW-Secondary` và kiểm tra MAC**
```text
ping 192.168.1.223
show ip arp 192.168.1.223
```

##### Chi tiết Kỹ thuật (Technical Details)
| Triệu chứng | Hành vi ghi nhận | Nguyên nhân gốc khả dĩ |
| :--- | :--- | :--- |
| Một MAC đứng sau 2 IP | `0050.5680.13d7` xuất hiện cho cả `.223` (`Core-SW-Secondary`) và `.123` (`Core-SW-HO`) | Proxy ARP hoặc gán Alias/Secondary IP |
| Traceroute nhảy sang `.123` | ICMP Time Exceeded gửi từ `.123` | Thiết bị trả lời bằng IP nguồn thật đã cấu hình |
| Entry MAC cũ | ARP `Age = 176 min` chưa làm mới | Stale ARP cache; cần xóa thủ công |
| Xung đột IP | Một MAC phục vụ nhiều IP | Secondary/Virtual IP hoặc xung đột IP thực sự |

---

#### 1.7. Xử lý sự cố mất kết nối liên mạng (Inter-VLAN / Multi-Site) do Định tuyến bất đối xứng (Asymmetric Routing) trong hạ tầng Cisco Core – UniFi WiFi

##### Use Case
Khôi phục kết nối quản trị từ Core Switch trụ sở chính tới hệ thống UniFi AP (VLAN 9) tại chi nhánh trong hạ tầng Cisco Catalyst L2/L3 đa điểm mà không làm gián đoạn đồng loạt người dùng WiFi đang hoạt động.

##### Problem / Scenario & Solution
**Bài toán:** Từ `Core-SW-HO` (`192.168.1.x`) không thể ping tới dàn UniFi AP (`172.18.9.11`–`.23`) tại chi nhánh (`traceroute` dừng ở Hop 1 `192.168.1.10`), trong khi đứng trực tiếp trên `Core-SW-3750-HO` (`192.168.1.10`) lại ping thông `5/5`, và switch chi nhánh (`172.18.9.200`) nằm cùng VLAN 9 vẫn ping thông từ mọi VLAN. Kiểm tra ban đầu về cấu hình trunk, bảng MAC và ACL đều bình thường.

Dùng **Extended Ping (`source`)** để cô lập nguyên nhân: mọi IP nguồn **cùng subnet `172.18.9.0/24`** (`172.18.9.1`, `172.18.9.200`) đều ping thông, còn mọi IP **khác subnet** (`192.168.1.10`, `172.18.144.x`, `192.168.208.1`) đều rớt `0/5`. Kiểm tra DHCP Superscope (VLAN 8 & 9 trên `192.168.1.252`) phát hiện **tồn tại 2 Gateway trong cùng VLAN 9**:
- `172.18.9.1` — SVI trên `Core-SW-3750-HO` (định tuyến nội bộ).
- `172.18.9.254` — `Secondary-GW` (Default Gateway được cấp qua DHCP Option 003 cho dàn AP).

Điều này gây ra **Asymmetric Routing**: chiều đi từ `Core-SW-HO` qua `Core-SW-3750-HO` (`172.18.9.1`) đi thẳng L2 vào AP (bỏ qua `172.18.9.254`); chiều về AP đẩy gói Reply tới `172.18.9.254` và bị drop (Stateful Firewall drop do không có session chiều đi, hoặc thiếu Return Route).

**Giải pháp:** Thống nhất một điểm định tuyến đối xứng duy nhất cho VLAN 9 (chấp nhận cửa sổ ngắn khi AP nhận lại DHCP lease):
- **Option A:** Đổi DHCP Option 003 (Default Gateway) cho VLAN 9 về `172.18.9.1` để `Core-SW-3750-HO` làm Gateway thống nhất rồi route ra `Secondary-GW`.
- **Option B:** Giữ `172.18.9.254` làm Gateway duy nhất, gỡ SVI `172.18.9.1` trên `Core-SW-3750-HO` và định tuyến cả 2 chiều qua `Secondary-GW`.

Khi ép AP nhận lại IP/Gateway từ DHCP qua CLI (`shutdown` → chờ 10s → `no shutdown`), triển khai **cuốn chiếu từng port đơn lẻ**: test `Gi1/0/7` (AP `.13`) trước để kiểm chứng rồi mới thao tác tiếp trên `Gi1/0/5`, `Gi1/0/6`.

##### Sơ đồ Kiến trúc (Luồng lỗi Asymmetric Routing)
```mermaid
graph TD
    classDef edge fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    classDef firewall fill:#ffebee,stroke:#c62828,stroke-width:2px
    classDef service fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px
    classDef wan fill:#fff9c4,stroke:#fbc02d,stroke-width:1px
    classDef compute fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px
    classDef branch fill:#efebe9,stroke:#4e342e,stroke-width:1px

    subgraph HO["Trụ sở chính (HO) - L3 Core"]
        CORE_HO["Core-SW-HO (192.168.1.x)"]:::edge
        CORE_3750["Core-SW-3750-HO (Gi1/0/48: 192.168.1.10 / Vlan9: 172.18.9.1)"]:::edge
        DHCP["DHCP Server (192.168.1.252 - Superscope VLAN 8, 9)"]:::service
        SEC_GW["Secondary-GW (172.18.9.254 - DHCP Option 003)"]:::firewall
    end

    subgraph TRANSPORT["Trunk HO - Chi nhánh (RTT ~8-9 ms)"]
        TRUNK["Trunk allowed vlan 9, 144"]:::wan
    end

    subgraph BR["Chi nhánh (Branch Site)"]
        BR_SW["Branch-SW (Gi1/0/24 Uplink / Vlan9: 172.18.9.200 / Vlan144: 172.18.144.2)"]:::edge
        APS["UniFi APs - VLAN 9 (.11, .12, .13, .23)"]:::branch
        DROP["Reply bị DROP (Không có session chiều đi / thiếu Return Route)"]:::firewall
    end

    CORE_HO -->|1. Gói tin từ 192.168.1.x| CORE_3750
    CORE_3750 -->|2. Đi qua SVI 172.18.9.1| TRUNK
    TRUNK -->|3. L2 Trunk| BR_SW
    BR_SW -->|4. Gi1/0/5, Gi1/0/7, Po2 - Native VLAN 9| APS
    CORE_3750 -.->|ip helper-address| DHCP
    APS ==>|5. Reply qua DHCP GW 172.18.9.254| SEC_GW
    SEC_GW ==>|6. Drop do lệch đường về| DROP
```

##### So sánh Luồng Gói tin (Sequence)
```mermaid
sequenceDiagram
    autonumber
    participant HO as Core-SW-HO (192.168.1.x)
    participant C3750 as Core-SW-3750-HO (172.18.9.1)
    participant AP as UniFi AP (172.18.9.13)
    participant GW as Secondary-GW (172.18.9.254)

    Note over HO, GW: LUỒNG LỖI (Asymmetric Routing do 2 Gateway)
    HO->>C3750: ICMP Echo Request (dst 172.18.9.13)
    C3750->>AP: Chuyển thẳng L2 qua SVI 172.18.9.1 (bỏ qua Secondary-GW)
    AP->>GW: ICMP Echo Reply đẩy về DHCP Option 003 (172.18.9.254)
    GW--xHO: DROPPED (lệch stateful session / thiếu return route)

    Note over HO, GW: LUỒNG ĐÚNG (Option A - Thống nhất Gateway 172.18.9.1)
    HO->>C3750: ICMP Echo Request (dst 172.18.9.13)
    C3750->>AP: Chuyển tiếp qua 172.18.9.1
    AP-->>C3750: ICMP Echo Reply trả về đúng GW 172.18.9.1
    C3750-->>HO: ICMP Echo Reply thông suốt (Symmetric)
```

##### Dữ liệu kiểm chứng thực tế (Diagnostic Evidence)
| Nguồn test (Source) | Đích (Destination) | Kết quả | Ý nghĩa kỹ thuật |
| :--- | :--- | :--- | :--- |
| `Core-SW-HO` (`192.168.1.x`) | `172.18.9.13` (AP) | **FAIL (0/5)** | `traceroute` dừng tại Hop 1 (`192.168.1.10`) |
| `Core-SW-3750-HO` (default `172.18.9.1`) | `172.18.9.13` (AP) | **PASS (5/5)** | Cùng subnet VLAN 9 — trả lời L2 trực tiếp không cần Gateway |
| `Core-SW-3750-HO` (`src 192.168.1.10` / `vlan144` / `vlan208`) | `172.18.9.11`, `.13` (AP) | **FAIL (0/5)** | Khác subnet — AP đẩy Reply qua Gateway `172.18.9.254` bị rớt |
| `Core-SW-3750-HO` (`src 192.168.1.10` / `vlan144`) | `172.18.9.200` (`Branch-SW`) | **PASS (5/5)** | Chứng minh L2/L3 Switch & Trunk sạch, không ACL/VACL |
| `Branch-SW` (`src vlan 9` vs `src vlan 144`) | `172.18.9.13`, `.23` (AP) | **VLAN 9 PASS / VLAN 144 FAIL** | Khẳng định lỗi nằm ở chiều về (Gateway của dàn AP) |
| `Core-SW-3750-HO` / `Branch-SW` SSH | `172.18.9.13` (TCP 22) | **Aborted: error status 0** | SSH client trên Cisco IOS đời cũ lệch thuật toán KEX/Cipher với firmware UniFi mới |

##### Chi tiết Kỹ thuật (Technical Details)
| Thành phần | Cấu hình / Trạng thái | Ràng buộc / Lý do |
| :--- | :--- | :--- |
| **Core L3 Switch (`Core-SW-3750-HO`)** | Cisco Catalyst 3750 (`Vlan 9: 172.18.9.1/24`, `Vlan 144: 172.18.144.1/24`, `Vlan 208: 192.168.208.1/24`) | Có SVI bypass trong VLAN 9 trong khi vẫn forward DHCP bằng `ip helper-address 192.168.1.252` |
| **Branch Switch (`Branch-SW`)** | Uplink `Gi1/0/24` (trunk `9,144`), Default GW `172.18.145.254` | Cổng AP (`Gi1/0/5` `.11`, `Gi1/0/7` `.13`, `Po2` `.12`) cấu hình `native vlan 9` + `allowed vlan 9,144` |
| **DHCP Superscope** | `192.168.1.252` (VLAN 8 & 9) | Cấp Option 003 trỏ `172.18.9.254`, xung đột với SVI `172.18.9.1` |
| **Triển khai an toàn** | Bounce `Gi1/0/7` trước (`shutdown`, chờ 10s, `no shutdown`) | Kiểm chứng nhận lại IP/Gateway thành công trên 1 port trước khi áp dụng cho `Gi1/0/5`, `Gi1/0/6` |
| **Xử lý SSH Legacy** | Dùng Jump Host/VM hiện đại trong VLAN quản trị | Catalyst 3750/2960 chỉ hỗ trợ SHA1/CBC cũ nên bị UniFi AP từ chối |

##### Bài học kinh nghiệm rút ra (Key Takeaways)
- **Ping mặc định dễ gây hiểu nhầm:** Luôn dùng **Extended Ping (`source`)** để mô phỏng đúng IP nguồn khi debug sự cố liên mạng.
- **Tránh đặt 2 Gateway trong cùng một VLAN:** Rất dễ phát sinh Asymmetric Routing làm Stateful Firewall drop chiều về dù bảng route chiều đi đúng.
- **Phân biệt hành vi Proxy ARP giữa các hệ điều hành:** Cisco IOS L2 switch có thể trả lời ping khác subnet nhờ Proxy ARP (gây cảm giác VLAN 9 đang thông), trong khi thiết bị Linux/UniFi AP bắt buộc cần Default Gateway chính xác.
- **Tương thích SSH trên thiết bị Legacy:** Sử dụng Jump Host/PC/VM hiện đại cùng VLAN quản trị khi SSH sang UniFi AP/Linux đời mới thay vì SSH trực tiếp từ Catalyst đời cũ.

---

#### 1.8. Audit FortiGate-800D đa WAN: SD-WAN báo sai băng thông 1 Gbps, 2 PPPoE rớt và speedtest không license

Tiếp quản con `FortiGate-800D` chạy đơn (`v7.2.13 build1762`), gánh 6 member WAN (`wan1` 150M, `wan2` 500M, `port1` 150M và 3 đường PPPoE ở `port2`, `port3`, `port4`), định tuyến các subnet nội bộ về Core L3 (`192.168.10.20`). Thiết bị không có bản quyền FortiGuard (`Web-filter`, `Antispam`, `Virus Outbreak Prevention` đều `Disable`, DB AV/IPS kẹt từ 2015–2018).

##### Số liệu thực tế từ `diagnose`

```text
diagnose sys sdwan health-check
  wan2  (500M)  : alive | loss 0.0% | lat 23.75 ms | jitter 0.11 ms | bw-up 994605 / bw-dw 928815 kbps
  port1 (150M)  : alive | loss 2.0% | lat 27.32 ms | jitter 0.18 ms | bw-up 995837 / bw-dw 954670 kbps
  port3 (PPPoE) : alive | loss 0.0% | lat 31.36 ms | jitter 1.12 ms | bw-up 994078 / bw-dw 913869 kbps
  wan1  (150M)  : alive | loss 3.0% | lat 23.43 ms | jitter 0.32 ms | bw-up 991599 / bw-dw 932974 kbps
  port2 (PPPoE) : dead  | loss 100%
  port4 (PPPoE) : dead  | loss 100%

get system performance status
  CPU: 97% idle (2% softirq) | Mem: 28.9% used (8.18 GB total)
  Traffic: 344 Mbps avg / 523 Mbps peak | Sessions: ~20,128 avg / 22,476 peak
  NPU sessions: 0 avg / 0 max | nTurbo sessions: 0 avg / 0 max
```

3 điểm lỗi chính thấy ngay từ output:

| Vấn đề | Dấu hiệu | Ảnh hưởng |
| --- | --- | --- |
| SD-WAN báo ảo ~1 Gbps băng thông trống | `wan1`/`port1` (150M) và `wan2` (500M) đều hiện `bw-up/dw` ~914–996 Mbps vì link vật lý đàm phán `1000Mbps` và chưa khai báo `inbandwidth`/`outbandwidth` | SD-WAN không phân biệt được đường 150M với 500M; `ALL_Lan` đang chạy `round-robin` không weight |
| 2 đường PPPoE chết | `port2` và `port4` đều `status: down` (loss 100%); SD-WAN rule `5` (`priority-members 7` = `port4`) báo `Service disabled caused by no outgoing path` | Traffic ép qua `port4` không đi ra được; VIP bind vào `port2` chết theo |
| 0 session chạy NPU offload | Policy `11` (`LAN -> virtual-wan-link`) để `auto-asic-offload disable`; `NPU sessions: 0` dù traffic 344–523 Mbps | Toàn bộ session nhân viên chạy bằng CPU thay vì NP6 ASIC (CPU hiện vẫn rảnh 97%, nhưng bỏ phí ASIC) |

Các mục vệ sinh cấu hình khác cần dọn:
- `wan1` bật `https` trên WAN, `port6` (`role wan`) bật `http`/`https`/`ssh`, `LAN` bật `http`.
- Rule inbound để `service "ALL"`, `srcaddr "all"` đang mở thẳng TCP `3306` (database) và SSH `22222 -> 22` (lại bật `set nat enable`, làm server mất IP thật của client trong log).
- SD-WAN rule `3` và `4` trùng nhau hoàn toàn (cùng trỏ tới API đối tác và `whatismyipaddress.com`).
- Static route `192.168.10.0/24 via 192.168.10.20` bị route Connected của `LAN` (`192.168.10.10/24`) đè.

```mermaid
graph TD
    classDef edge fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    classDef firewall fill:#ffebee,stroke:#c62828,stroke-width:2px
    classDef wan fill:#fff9c4,stroke:#fbc02d,stroke-width:1px
    classDef service fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px

    CORE["Core L3 Switch (192.168.10.20)"]:::edge
    FGT["FortiGate-800D (v7.2.13, standalone, 0 NPU sessions)"]:::firewall

    subgraph ALIVE["WAN đang sống (4/6 - round-robin)"]
        W2["wan2 - 500M (0% loss)"]:::wan
        W1["wan1 - 150M (3% loss)"]:::wan
        P1["port1 - 150M (2% loss)"]:::wan
        P3["port3 - PPPoE (0% loss)"]:::wan
    end

    subgraph DEAD["WAN đang chết (2/6 - 100% loss)"]
        P2["port2 - PPPoE (down)"]:::firewall
        P4["port4 - PPPoE (down)"]:::firewall
    end

    IPERF["Server iperf3 tự dựng (TCP 5201)"]:::service

    CORE -->|1. LAN 192.168.10.10| FGT
    FGT -->|2. round-robin không weight| ALIVE
    FGT -.-x|3. Mất đường ra| DEAD
    FGT -.->|4. diagnose traffictest -c| IPERF
```

##### Speedtest động khi không có bản quyền FortiGuard

Nút **Speed Test** trên GUI (`execute speed-test`) phụ thuộc server/dịch vụ FortiGuard — không có license thì không chạy được tự động theo cloud của Fortinet.

2 cách chạy thực tế **không cần license**:

1. **Dùng `iperf3` tích hợp sẵn (`diagnose traffictest`)** — hiện hiếm có server `iperf3` công cộng cố định ngay tại Việt Nam; lựa chọn công cộng gần nhất là Singapore (`speedtest.sin1.sg.leaseweb.net` hoặc `sgp.proof.ovh.net`, port `5201–5210`, resolve ra IPv4 trước bằng `execute ping`), hoặc ổn định hơn là tự dựng 1 VPS Việt Nam chạy `iperf3 -s -p 5201`:
   ```text
   diagnose traffictest client-intf wan2
   diagnose traffictest server-intf wan2
   diagnose traffictest port 5201
   diagnose traffictest proto 0
   diagnose traffictest run -c <iperf3-server-ip>
   diagnose traffictest run -c <iperf3-server-ip> -R
   ```
   `diagnose traffictest` chạy bằng CPU control-plane (không offload NP6), nên dùng đo gói 150M–500M trên 800D thì được, nhưng không đại diện throughput tối đa của ASIC. Server `iperf3` công cộng chỉ nhận 1 client mỗi lần nên dễ báo bận.

2. **Đo thật từ VM/container sau firewall** — chạy `iperf3` hoặc `speedtest-cli` theo lịch trên 1 VM sau `LAN`, tạo SD-WAN rule ép từng IP/port đo ra riêng từng WAN member, rồi đẩy kết quả về Prometheus/Zabbix.

##### Khai báo băng thông thật và chia tải theo weight (FortiOS 7.2)

Sau khi đo được tốc độ thực tế, khai báo `inbandwidth`/`outbandwidth` (đơn vị kbps) trên từng interface WAN để `health-check` hết báo ảo `~1 Gbps`, rồi gán `weight` tương ứng theo tỷ lệ gói (`500M : 150M : 150M` → `10 : 3 : 3`; đo `port3` xong mới gán weight cho `port3`):

```text
config system interface
    edit "wan2"
        set inbandwidth 500000
        set outbandwidth 500000
    next
    edit "wan1"
        set inbandwidth 150000
        set outbandwidth 150000
    next
    edit "port1"
        set inbandwidth 150000
        set outbandwidth 150000
    next
end

config system sdwan
    set load-balance-mode weight-based
    config members
        edit 2
            set weight 10
        next
        edit 6
            set weight 3
        next
        edit 3
            set weight 3
        next
    end
end
```

Trên FortiOS 7.2, `set load-balance-mode weight-based` (cũng như `measured-volume-based` với `set volume-ratio`) áp dụng cho **implicit SD-WAN rule**. Rule bắt tất cả kiểu `ALL_Lan` (`mode load-balance`) sẽ đè lên bằng `hash-mode=round-robin` — muốn chia tải theo `weight` thì tắt/bỏ rule `ALL_Lan` bắt tất cả để traffic rơi vào implicit rule. Kiểm chứng lại bằng `diagnose sys sdwan member`.

---

### 2. Hạ tầng Hệ thống & Ảo hóa (System & Virtualization Infrastructure)

#### 2.1. Thiết kế Switch Phân phối ảo (vDS) & Lưu trữ vSAN Tập trung (Enterprise vDS & vSAN Clustered Storage)

##### Use Case
Thiết kế cấu trúc liên kết mạng ảo hóa và lưu trữ dự phòng, băng thông cao và độ trễ thấp để hỗ trợ cụm ESXi do vCenter quản lý, di chuyển máy ảo động (vMotion) và lưu trữ vSAN dạng cụm.

##### Problem / Scenario & Solution
**Bài toán:** Duy trì tính nhất quán của cấu hình virtual port group, hồ sơ bảo mật (security profiles) và gộp liên kết (LACP) trên cụm vCenter/vSAN 4 host (ngoài ra còn các host độc lập bên ngoài cụm, ví dụ chạy vGPU) trong khi vẫn cô lập lưu lượng nhạy cảm với độ trễ (vSAN) và lưu lượng migration (vMotion) khỏi các workload VM sản xuất.
**Giải pháp:** Cấu hình switch phân phối ảo trung tâm **vSphere Distributed Switch (vDS)** trên cụm ESXi 4 host để loại bỏ hiện tượng cấu hình sai lệch (drift). Triển khai switch ảo tiêu chuẩn **vSphere Standard Switch (vSS)** trên từng host riêng lẻ để cô lập các interface firewall biên (pfSense WAN/LAN). Thiết lập tính dự phòng đường truyền bằng cách sử dụng **gộp liên kết LACP (Active/Active)** qua các cổng vật lý 10G/25G SFP+ song song (`vmnic0` và `vmnic1`). Cấu hình VMkernel port chuyên dụng với **Jumbo Frames (MTU 9000)** cho lưu lượng lưu trữ vSAN (VLAN 30) và vMotion (VLAN 20) để tối đa hóa thông lượng và giảm thiểu tải CPU của host, đồng thời giữ VMkernel quản lý ESXi (Management) trên một VLAN riêng với MTU 1500.

##### Sơ đồ Kiến trúc (Architecture Diagram)
```mermaid
graph TD
    %% Styling Definitions
    classDef switch fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef host fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef vds fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px;
    classDef vss fill:#fff3e0,stroke:#ff9800,stroke-width:2px;
    classDef storage fill:#fff8e1,stroke:#ff8f00,stroke-width:2px;
    classDef vm fill:#eceff1,stroke:#37474f,stroke-width:1px;

    %% PHYSICAL SWITCHES
    subgraph Physical_Network ["Mạng Vật lý (Leaf-Spine)"]
        Switch_A["Switch Top-of-Rack A (Đường Trunk 10G/25G)"]:::switch
        Switch_B["Switch Top-of-Rack B (Đường Trunk 10G/25G)"]:::switch
    end

    %% vCENTER SERVER
    vCenter["vCenter Server (Quản lý Cụm Hoạt động)"]:::vds

    %% PHYSICAL ESXi HOSTS
    subgraph ESXi_Cluster ["Cụm Host ESXi"]
        subgraph ESXi_Node ["Một Instance Host ESXi"]
            %% Physical Uplinks
            vmnic0["Uplink Vật lý vmnic0 (10G SFP+)"]
            vmnic1["Uplink Vật lý vmnic1 (10G SFP+)"]
            vmnic2["Uplink Vật lý vmnic2 (1G Đồng)"]
            vmnic3["Uplink Vật lý vmnic3 (1G Đồng)"]
            
            %% vSphere Distributed Switch
            subgraph vDS_Switch ["vSphere Distributed Switch (vDS)"]
                direction TB
                Uplink_Group["Nhóm Uplink Phân phối (LACP Port Channel)"]
                
                %% vDS Port Groups
                pg_vsan["dvPortGroup-vSAN (VLAN Lưu trữ) - MTU 9000"]
                pg_vmotion["dvPortGroup-vMotion (VLAN Di chuyển VM) - MTU 9000"]
                pg_mgmt["dvPortGroup-Management (VLAN Quản trị) - MTU 1500"]
                pg_staff["dvPortGroup-Staff (VLAN Nhân viên) - MTU 1500"]
                pg_guest["dvPortGroup-Guest (VLAN Học viên/Khách) - MTU 1500"]
            end

            %% vSphere Standard Switch
            subgraph vSS_Switch ["vSphere Standard Switch (vSS)"]
                direction TB
                Standard_Uplink["Nhóm Uplink vSS (NIC Teaming)"]
                
                %% vSS Port Groups
                pg_pfsense_lan["PortGroup-Firewall_LAN (VLAN Mạng LAN)"]
                pg_pfsense_wan["PortGroup-Firewall_WAN (Không gắn tag)"]
            end
            
            %% VMkernel Adapters
            vmk0["vmk0 (IP Quản trị)"]
            vmk1["vmk1 (IP Lưu trữ vSAN)"]
            vmk2["vmk2 (IP Di chuyển vMotion)"]
        end
    end

    %% VIRTUAL MACHINES
    vCenter_VM["VM Thiết bị vCenter"]:::vm
    Firewall_VM["VM Firewall ảo (pfSense)"]:::vm
    Prod_VM["Các VM Sản xuất của Người dùng"]:::vm
    
    %% DATASTORES
    vSAN_DS[("Datastore dạng cụm vSAN Shared")]:::storage
    NFS_DS[("Kho Lưu trữ Backup Mạng (NFS)")]:::storage

    %% CONNECTIONS
    vCenter -. Quản lý .-> vDS_Switch
    vCenter -. Quản lý .-> vSS_Switch

    %% VM to Port Group mappings
    vCenter_VM --- pg_mgmt
    Prod_VM --- pg_staff
    Prod_VM --- pg_guest
    Firewall_VM --- pg_pfsense_lan
    Firewall_VM --- pg_pfsense_wan

    %% VMkernel to Port Groups
    vmk0 --- pg_mgmt
    vmk1 --- pg_vsan
    vmk2 --- pg_vmotion

    %% Storage connections
    vmk1 -. Lưu lượng Lưu trữ Độ trễ thấp .-> vSAN_DS
    vCenter_VM -. Network Backup .-> NFS_DS

    %% Port Groups to Uplinks
    pg_vsan ---> Uplink_Group
    pg_vmotion ---> Uplink_Group
    pg_mgmt ---> Uplink_Group
    pg_staff ---> Uplink_Group
    pg_guest ---> Uplink_Group

    pg_pfsense_lan ---> Standard_Uplink
    pg_pfsense_wan ---> Standard_Uplink

    %% Uplinks to Physical NICS
    Uplink_Group === vmnic0
    Uplink_Group === vmnic1
    Standard_Uplink === vmnic2
    Standard_Uplink === vmnic3

    %% Physical NICs to Physical Switches
    vmnic0 <== Trunk LACP ==> Switch_A
    vmnic1 <== Trunk LACP ==> Switch_B
    vmnic2 <== Đường Trunk ==> Switch_A
    vmnic3 <== Đường Trunk ==> Switch_B
```

##### Chi tiết Kỹ thuật (Technical Details)
| Thành phần | Công nghệ | Mô tả |
| :--- | :--- | :--- |
| **Nền tảng Hypervisor** | **VMware ESXi** | Phần mềm ảo hóa chạy trực tiếp trên máy chủ vật lý để phân phối tài nguyên tính toán ảo. |
| **Quản trị Tập trung** | **VMware vCenter Server** | Nền tảng quản lý tập trung điều phối tính năng HA, vMotion, cấu hình vDS và chính sách lưu trữ cho toàn cụm. |
| **Lưu trữ dạng cụm** | **VMware vSAN** | Giải pháp lưu trữ định nghĩa bằng phần mềm (SDS) gộp các ổ đĩa cục bộ của các host thành một datastore chia sẻ thống nhất. |
| **Mạng ảo hóa phân phối** | **vSphere Distributed Switch (vDS)** | Switch ảo phân phối tập trung đảm bảo tính nhất quán của port group, gộp LACP và gắn tag VLAN trên tất cả các host trong cụm. |
| **Switch ảo cục bộ** | **vSphere Standard Switch (vSS)** | Switch ảo cấp host cô lập các kết nối mạng của thiết bị mạng ảo cục bộ (ví dụ: firewall biên) khỏi mạng phân phối. |

---

#### 2.2. Hạ tầng Máy tính ảo (VDI) sử dụng vGPU & PCIe Passthrough (Virtualized Desktop Infrastructure (VDI) with vGPU & PCIe Passthrough)

##### Use Case
Cung cấp môi trường máy ảo đồ họa hiệu năng cao cho các lớp học online mà không cần trang bị các máy trạm vật lý đắt đỏ cho từng người dùng từ xa.

##### Problem / Scenario & Solution
**Bài toán:** Học viên các lớp học online cần máy tính ảo có khả năng chạy mượt các ứng dụng đồ họa nặng (như biên tập video, thiết kế, vẽ 3D) với độ trễ thấp. Việc gán cứng một card GPU vật lý cho duy nhất một VM là không khả thi và gây lãng phí tài nguyên nghiêm trọng.
**Giải pháp:** Triển khai hạ tầng máy tính ảo chuyên dụng **VMware Horizon** kết hợp công nghệ **NVIDIA vGPU**. Các card đồ họa vật lý (ví dụ: NVIDIA A5000 24GB lắp trên máy chủ Supermicro/Dell) được ảo hóa thông qua phần mềm quản lý **NVIDIA vGPU Manager** chạy trong nhân ESXi hypervisor, cho phép phân tách GPU vật lý thành các profile đồ họa ảo cụ thể (ví dụ: profile `A5000-8Q` hoặc `A5000-4Q`) và cấp phát động cho các máy ảo. Đối với các tác vụ yêu cầu sức mạnh tối đa, tính năng **PCIe Passthrough (DirectPath I/O)** sẽ ánh xạ trực tiếp GPU vật lý vào VM chỉ định. Các máy ảo chạy Zorin OS hoặc Windows 11 được clone tự động theo pool qua vCenter, giúp học viên từ xa kết nối an toàn qua Horizon Client sử dụng giao thức tối ưu Blast Extreme hoặc PCoIP.

##### Sơ đồ Kiến trúc (Architecture Diagram)
```mermaid
graph TD
    classDef client fill:#eceff1,stroke:#37474f,stroke-width:2px;
    classDef gateway fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    classDef mgmt fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px;
    classDef host fill:#e8eaf6,stroke:#3f51b5,stroke-width:2px;
    classDef gpu fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef vm fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;

    Students([Học viên từ xa]):::client
    HorizonClient["Horizon Client / Cổng Web"]:::client
    HorizonGateway["Cổng truy cập Horizon UAG"]:::gateway
    HorizonConn["Horizon Connection Server (Quản lý kết nối)"]:::mgmt
    vCenter["vCenter Server (Cấp phát Pool VM)"]:::mgmt

    subgraph ESXi_Hosts ["Các Hypervisor ESXi"]
        ESXi_Node["Server ESXi (Node tính toán)"]:::host
        vGPUMgr["Driver NVIDIA vGPU Manager"]:::host
        
        subgraph Physical_GPUs ["Nhóm GPU Vật lý"]
            GPU_A5000["GPU Vật lý NVIDIA A5000 (24GB)"]:::gpu
        end

        subgraph Desktop_VMs ["Pool Máy tính ảo VDI"]
            VM_ZorinPro["VM Zorin OS Pro<br/>vGPU: A5000-8Q (8GB)"]:::vm
            VM_ZorinCore["VM Zorin OS Core<br/>vGPU: A5000-4Q (4GB)"]:::vm
            VM_Win11["VM Windows 11<br/>Passthrough DirectPath I/O"]:::vm
        end
    end

    %% Connections
    Students --> HorizonClient
    HorizonClient -->|Giao thức Blast Extreme / PCoIP| HorizonGateway
    HorizonGateway --> HorizonConn
    HorizonConn -. Truy vấn Trạng thái VM .-> vCenter
    vCenter -. Triển khai / Quản lý Vòng đời VM .-> ESXi_Node

    %% Hardware mapping
    ESXi_Node --- Physical_GPUs
    Physical_GPUs --- vGPUMgr
    vGPUMgr -.->|Phân chia vGPU & Ánh xạ trực tiếp| Desktop_VMs
    HorizonGateway -->|Định tuyến Session| Desktop_VMs
```

##### Chi tiết Kỹ thuật (Technical Details)
| Thành phần | Công nghệ | Mô tả |
| :--- | :--- | :--- |
| **Quản lý kết nối** | **VMware Horizon Connection Server** | Quản lý các kết nối của client, xác thực người dùng và điều phối session đến các desktop còn trống. |
| **Cổng truy cập biên** | **Horizon UAG (Unified Access Gateway)** | Gateway biên bảo mật đóng vai trò proxy chuyển tiếp lưu lượng client vào mạng VDI nội bộ. |
| **Ảo hóa GPU** | **NVIDIA vGPU Manager (VIB)** | Driver chạy ở cấp kernel trên ESXi host để chia nhỏ tài nguyên RAM và core của GPU vật lý. |
| **Tăng tốc phần cứng** | **NVIDIA A5000 24GB GPUs** | Card đồ họa vật lý PCIe cung cấp tài nguyên phần cứng render và tính toán. |
| **Ánh xạ trực tiếp thiết bị**| **PCIe DirectPath I/O Passthrough** | Ánh xạ trực tiếp card GPU vật lý vào một máy ảo duy nhất, bỏ qua lớp ảo hóa của hypervisor để đạt hiệu năng tối đa. |
| **Máy tính ảo** | **Zorin OS & Windows 11** | Các template máy ảo đã được tối ưu hóa và cài đặt Horizon Agent để phân phối giao diện người dùng. |

---

#### 2.3. Tổng đài Doanh nghiệp & Call Center Dung lượng lớn (Enterprise VoIP & High-Capacity Call Center)

##### Use Case
Thiết kế, bảo mật và vận hành hạ tầng tổng đài điện thoại (Call Center) dung lượng lớn hỗ trợ nhiều tenant (chi nhánh doanh nghiệp, trường học) xử lý lượng lớn cuộc gọi đồng thời (inbound/outbound).

##### Problem / Scenario & Solution
**Bài toán:** Quản lý hệ thống tổng đài phục vụ hơn 180 điện thoại viên với lưu lượng cuộc gọi cao, đồng thời phải bảo vệ hệ thống VoIP khỏi các đợt scan SIP và brute-force phá hoại từ bên ngoài, ngăn ngừa mất gói tin gây gián đoạn âm thanh hoặc rớt cuộc gọi.
**Giải pháp:** Triển khai FreeSWITCH và FusionPBX trên hệ điều hành Debian Linux. Tăng cường bảo mật bằng cách cấu hình **Fail2ban** quét log sự kiện FreeSWITCH và tạo các luật chặn IP động thông qua tường lửa **iptables/nftables**, đồng thời phân tách lưu lượng SIP nhà mạng qua cơ chế định tuyến đa bảng (multi-table routing). Đồng bộ hóa chứng chỉ Let's Encrypt SSL/TLS cho cả hai profile **Internal** (cổng WebRTC/WSS `7443`) và **External** (cổng SIP-TLS `5081`) để loại bỏ hoàn toàn lỗi xác thực TLS. Viết các kịch bản **Lua** tích hợp trong XML dialplan để tự động thay đổi Caller ID gọi ra (campaign masking) và theo dõi thông số chất lượng cuộc gọi (QoS). Cung cấp kết nối API qua **Event Socket Layer (ESL)** để tích hợp với hệ thống CRM nội bộ giúp hiển thị thông tin khách hàng tức thời (screen-popup) khi có cuộc gọi đến.

##### Sơ đồ Kiến trúc (Architecture Diagram)
```mermaid
graph TD
    classDef pstn fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef gateway fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    classDef security fill:#ffcdd2,stroke:#c62828,stroke-width:2px;
    classDef pbx fill:#e8eaf6,stroke:#3f51b5,stroke-width:2px;
    classDef logic fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px;
    classDef db fill:#b2dfdb,stroke:#00796b,stroke-width:2px;
    classDef agents fill:#ffebee,stroke:#c62828,stroke-width:2px;

    Threats((Kẻ tấn công /<br/>Botnet scan SIP)):::pstn
    Customers((Khách hàng /<br/>Người dùng cuối)):::pstn

    subgraph Edge_Network ["Mạng Biên & SIP Trunk Nhà mạng"]
        ProviderA["Nhà mạng viễn thông A<br/>(SIP Trunk chính)"]:::gateway
        ProviderB["Nhà mạng viễn thông B<br/>(SIP Trunk dự phòng)"]:::gateway
    end

    subgraph OS_Security ["Bảo mật Hệ điều hành Debian & Lớp Mạng"]
        Firewall{"iptables / nftables<br/>+ Định tuyến Đa bảng"}:::security
        Fail2ban["Fail2ban Jails<br/>(Chặn IP tự động)"]:::security
        
        Threats -.->|Brute Force SIP / Cướp Cước| Firewall
        Fail2ban -->|Phân tích freeswitch.log<br/>Inject Luật Chặn IP| Firewall
        
        subgraph Core_Switch ["Lõi FreeSWITCH / FusionPBX"]
            ExtProfile["Profile External (SIP-TLS / Cổng Telco)<br/>Strict Provider ACL"]:::pbx
            IntProfile["Profile Internal (SIP / WebRTC Client)<br/>Endpoint & WebRTC ACL"]:::pbx
            UnifiedSSL(("Chứng chỉ Let's Encrypt<br/>SSL/TLS Đồng bộ")):::logic
            
            subgraph Routing_Engine ["Bộ định tuyến & Logic Core"]
                GlobalIVR["Tổng đài IVR Trung tâm<br/>(Dùng Biến Toàn cục)"]:::logic
                CustomDialplan["XML Dialplan & Kịch bản LUA<br/>(Xử lý CID động)"]:::logic
            end
            
            subgraph ACD_Queues ["Hàng đợi Call Center (180+ Agent)"]
                QueueLogic["Chiến lược Định tuyến<br/>(Gọi ít nhất, Round-Robin)"]:::pbx
            end
        end
        
        subgraph Observability ["Dữ liệu & Khả năng Giám sát"]
            CDR["Công cụ Phân tích CDR<br/>(QoS, MOS, Q.850)"]:::db
            Database[("PostgreSQL<br/>(Lưu Trạng thái & Cấu hình)")]:::db
            ESL["Event Socket Layer<br/>(Cổng: 8021)"]:::db
        end
    end

    subgraph Endpoint_Dev ["Thiết bị & Tích hợp CRM"]
        DevCRM["Ứng dụng CRM Nội bộ<br/>(Lắng nghe ESL để Popup cuộc gọi)"]:::agents
        WebRTC["Giao diện WebRTC trên Browser<br/>(Kết nối qua WSS)"]:::agents
        Softphone["Điện thoại SIP/TLS chuyên dụng<br/>(Mã hóa TLS)"]:::agents
    end

    %% Network Flow
    ProviderA <-->|SIP/RTP Hợp lệ| Firewall
    ProviderB <-->|SIP/RTP Hợp lệ| Firewall
    Firewall <--> ExtProfile
    
    %% Core Connections
    ExtProfile -.-> UnifiedSSL
    IntProfile -.-> UnifiedSSL
    ExtProfile <--> CustomDialplan
    CustomDialplan --> GlobalIVR
    GlobalIVR --> QueueLogic
    QueueLogic <--> IntProfile
    
    IntProfile <--> Softphone
    IntProfile <--> WebRTC
    
    %% Dev and Monitoring Flow
    Core_Switch -->|Ghi Thông số Cuộc gọi| CDR
    CDR --> Database
    Core_Switch <--> ESL
    ESL <-->|Trạng thái Agent theo thời gian thực| DevCRM
    Database <-->|Đồng bộ Dữ liệu Lịch sử| DevCRM
```

##### Chi tiết Kỹ thuật (Technical Details)
| Thành phần | Công nghệ | Mô tả |
| :--- | :--- | :--- |
| **Tổng đài lõi** | **FreeSWITCH / FusionPBX** | Tổng đài lõi xử lý báo hiệu SIP, WebRTC gateway, định tuyến thoại và hàng đợi cuộc gọi. |
| **Hệ điều hành** | **Debian Linux** | Hệ điều hành máy chủ bảo mật và ổn định cao, hỗ trợ định tuyến đa bảng để cô lập trunk telco. |
| **Bảo mật Biên** | **Fail2ban + iptables/nftables** | Luật tường lửa động tự động chặn các IP scan SIP trái phép. |
| **Bảo mật Truyền dẫn** | **SIP-TLS & WebRTC (WSS)** | Mã hóa tín hiệu thoại sử dụng chứng chỉ SSL Let's Encrypt đồng bộ. |
| **Tích hợp CRM** | **FreeSWITCH ESL (Event Socket)** | Cổng socket kết nối API thời gian thực để kích hoạt popup thông tin khách hàng trên CRM. |
| **Kịch bản Định tuyến** | **Lua (mod_lua)** | Chèn kịch bản xử lý cuộc gọi động và ẩn/đổi Caller ID gọi ra. |

```xml
<!-- Ví dụ: Dialplan Gọi ra Nâng cao chèn Script Lua -->
<extension name="ENTERPRISE-OUTBOUND-ROUTING" continue="false">
    <condition field="${user_exists}" expression="false"/>
    <condition field="destination_number" expression="^(\d{10,11})$">
        <!-- 1. Tích hợp CRM: Xuất mã UUID và Account Code -->
        <action application="set" data="sip_h_X-accountcode=${accountcode}"/>
        <action application="export" data="call_direction=outbound"/>
        <action application="export" data="sip_h_X-Call_UUID=${uuid}"/>
        
        <!-- 2. Chèn Script Lua: Đồng bộ thời gian trả lời cuộc gọi để CRM tính cước -->
        <action application="export" data="execute_on_answer=lua reset_answered_time.lua ${uuid}"/>
        
        <!-- 3. Chuẩn bị QoS & Map số Caller ID động -->
        <action application="set" data="rtp_jitter_buffer=true"/>
        <action application="unset" data="call_timeout"/>
        <action application="set" data="hangup_after_bridge=true"/>
        
        <!-- Chèn số Caller ID ẩn/động đại diện cho chiến dịch -->
        <action application="set" data="effective_caller_id_number=$${global_outbound_caller_id}"/>
        
        <!-- 4. Kết nối tới SIP Gateway của Nhà mạng -->
        <action application="bridge" data="sofia/gateway/provider-primary-gateway/$1"/>
    </condition>
</extension>
```

---

#### 2.4. Dịch vụ Thư mục Lai & Tự động hóa Đám mây Microsoft 365 (Hybrid Directory Services & Microsoft 365 Cloud Automation)

##### Use Case
Tự động hóa quản lý vòng đời tài khoản người dùng, đồng bộ hóa thư mục lai bảo mật và kiểm toán tuân thủ đồng nhất giữa Active Directory On-Premise và đám mây Microsoft 365.

##### Problem / Scenario & Solution
**Bài toán:** Việc cấp phát tài khoản thủ công cho hàng trăm nhân viên và giảng viên mới trên cả Active Directory nội bộ và Microsoft 365 diễn ra rất chậm, dễ bị trùng tên, sai lệch thuộc tính và tạo tài khoản rác trên cloud. Ngoài ra cần map mã chấm công (máy Mitaco), gửi thông tin tài khoản qua SMS/Email và thực hiện kiểm toán lịch sử chat/email tuân thủ an toàn thông tin.
**Giải pháp:** Phát triển bộ công cụ tự động hóa viết bằng Python. Engine sẽ phân tích dữ liệu nhân sự đầu vào, chuẩn hóa định dạng username (tên + chữ lót viết tắt, xử lý trùng tên bằng cách ghép mã nhân viên như `trinhdtn2813`), và tạo tài khoản LDAP trong các OU chính xác (ví dụ: `OU=GIANGVIEN`, `OU=USER_NHANVIEN_HNAAU`). Nó tự động kết xuất file CSV cho hệ thống máy chấm công Mitaco, gửi email thông tin tài khoản tự động cho quản lý và kích hoạt lệnh chạy Azure AD Connect Delta Sync trên server đồng bộ thông qua **WinRM (Remote PowerShell)**. Engine cấp phát và gán bản quyền cloud trực tiếp thông qua Microsoft Graph API, đồng bộ danh sách thành viên vào các nhóm Microsoft Teams và Exchange Online distribution groups, xử lý xung đột đồng bộ danh tính bằng kỹ thuật **Hard-Matching** (ánh xạ lại thuộc tính cloud `onPremisesImmutableId` khớp với Base64 `objectGUID` cục bộ). Xây dựng công cụ kiểm toán `ediscovery.py` để quét hộp thư/Teams và `user-check.py` để quét dung lượng OneDrive.

##### Sơ đồ Kiến trúc (Architecture Diagram)
```mermaid
graph TD
    classDef engine fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef ldap fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef cloud fill:#fffde7,stroke:#f57f17,stroke-width:2px;
    classDef script fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px;
    classDef output fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;

    HR_Data([Dữ liệu Nhân sự Mới / CSV]):::output

    subgraph Provisioning_Core ["Bộ Công cụ Tự động hóa Python (On-Prem)"]
        Engine["Engine Quản lý Vòng đời Tài khoản<br/>(app_nhanvien / app_giangvien)"]:::engine
        LDAP_Util["LDAP/AD Manager<br/>(ldaputil.py)"]:::script
        Graph_Util["Client API Microsoft Graph<br/>(graphutil.py)"]:::script
    end

    subgraph OnPrem_Directory ["Active Directory Domain Controller Nội bộ"]
        AD_Core["Windows Server AD DS"]:::ldap
        OU_NhanVien["OU=USER_NHANVIEN_HNAAU"]:::ldap
        OU_GiangVien["OU=GIANGVIEN"]:::ldap
    end

    subgraph Local_Systems ["Các Hệ thống Nội bộ & Thông báo"]
        Mitaco["CSV Chấm công máy Mitaco"]:::output
        Notification["Email thông báo (Thông tin VDI & Tài khoản)"]:::output
    end

    subgraph M365_Cloud ["Đám mây Microsoft 365 / Entra ID"]
        Entra_ID["Danh mục Entra ID (Azure AD)"]:::cloud
        Teams_Group["Nhóm Microsoft Teams (e.g., Group Chung)"]:::cloud
        Exchange["Exchange Online (Nhóm Phân phối Thư)"]:::cloud
    end

    HardMatch["Công cụ Hard-Matching Danh tính<br/>(merge_local_cloud.py)"]:::engine
    eDiscovery["Công cụ Kiểm toán eDiscovery<br/>(ediscovery.py)"]:::engine

    %% Flows
    HR_Data --> Engine
    Engine --> LDAP_Util
    LDAP_Util -->|Tạo User & Gán Nhóm| AD_Core
    AD_Core --> OU_NhanVien
    AD_Core --> OU_GiangVien

    Engine -->|Kết xuất| Mitaco
    Engine -->|Tự động Gửi| Notification

    Engine -->|Đồng bộ WinRM Remote PowerShell Delta Sync| AD_Sync_Server["Server Đồng bộ Azure AD Connect"]
    AD_Sync_Server -->|Đồng bộ Danh tính| Entra_ID

    Engine --> Graph_Util
    Graph_Util -->|Cấp phát / Gán Bản quyền qua Graph API| Entra_ID
    Entra_ID --> Teams_Group
    Entra_ID --> Exchange

    HardMatch -->|Ánh xạ lại Immutable ID| Entra_ID
    eDiscovery -->|Quét Email & Tin nhắn Chat| Entra_ID
```

##### Chi tiết Kỹ thuật (Technical Details)
| Thành phần | Công nghệ / Kịch bản | Mô tả |
| :--- | :--- | :--- |
| **Cấp phát AD** | **`python-ldap`** | Thiết lập liên kết bảo mật LDAPS để tạo tài khoản trong các OU lồng nhau với mật khẩu mã hóa UTF-16LE. |
| **Cấp phát Cloud** | **`Office365-REST-Python-Client`** | Tích hợp API Microsoft Graph sử dụng luồng xác thực Client Credentials cấp ứng dụng. |
| **Đồng bộ AD Sync** | **`pywinrm` (WinRM NTLM)** | Thực thi từ xa lệnh `Start-ADSyncSyncCycle -PolicyType Delta` trên máy chủ đồng bộ AD Connect. |
| **Hard-Matching Danh tính**| **`merge_local_cloud.py`** | Ánh xạ lại `onPremisesImmutableId` trên cloud khớp với `objectGUID` của AD nội bộ để xử lý lỗi trùng/xung đột tài khoản. |
| **Kiểm toán Tuân thủ** | **`ediscovery.py`** | Tìm kiếm OData trên các hộp thư, Teams và chat để xuất báo cáo CSV phục vụ kiểm toán bảo mật. |
| **Phân tích OneDrive** | **`user-check.py`** | Quét dung lượng đĩa và phân tích cây thư mục để cô lập các tệp dung lượng quá khổ trên OneDrive của người dùng. |

##### Mã nguồn các tập lệnh tự động hóa (Automation Scripts)

###### 1. Tập lệnh Hard-Matching Danh tính (`merge_local_cloud.py`)
Tập lệnh này xử lý lỗi xung đột/đồng bộ tài khoản AD-Cloud bằng cách chuyển đổi thuộc tính nhị phân `objectGUID` của người dùng Active Directory nội bộ sang chuỗi Base64, sau đó ánh xạ thuộc tính này vào `onPremisesImmutableId` của Entra ID thông qua API Microsoft Graph.

```python
import base64
import requests

def convert_guid_to_immutable_id(object_guid_hex: str) -> str:
    """Chuyển đổi chuỗi Hex objectGUID của Active Directory sang định dạng chuỗi Base64."""
    clean_hex = object_guid_hex.replace("-", "").replace(" ", "")
    guid_bytes = bytes.fromhex(clean_hex)
    return base64.b64encode(guid_bytes).decode("utf-8")

def update_cloud_immutable_id(access_token: str, user_upn: str, immutable_id: str):
    """Cập nhật thuộc tính onPremisesImmutableId của tài khoản trên Microsoft Entra ID."""
    url = f"https://graph.microsoft.com/v1.0/users/{user_upn}"
    headers = {
        "Authorization": f"Bearer {access_token}",
        "Content-Type": "application/json"
    }
    payload = {
        "onPremisesImmutableId": immutable_id
    }
    response = requests.patch(url, headers=headers, json=payload)
    if response.status_code == 204:
        print(f"[THÀNH CÔNG] Đồng bộ {user_upn} -> Immutable ID: {immutable_id}")
    else:
        print(f"[LỖI] Không thể cập nhật {user_upn}. Code: {response.status_code}, Phản hồi: {response.text}")
```

###### 2. Tập lệnh Kiểm toán Tuân thủ (`ediscovery.py`)
Tập lệnh CLI sử dụng các truy vấn OData của Microsoft Graph API để quét hộp thư và tin nhắn Teams của người dùng theo từ khóa chỉ định, phục vụ công tác kiểm toán tuân thủ bảo mật và xuất báo cáo ra file CSV.

```python
import csv
import requests

def scan_user_mailbox(access_token: str, user_upn: str, search_keyword: str, output_path: str):
    """Quét hộp thư người dùng bằng OData $search và xuất các kết quả khớp ra file CSV."""
    url = f"https://graph.microsoft.com/v1.0/users/{user_upn}/messages"
    headers = {
        "Authorization": f"Bearer {access_token}",
        "Content-Type": "application/json"
    }
    params = {
        "$search": f'"{search_keyword}"',
        "$select": "subject,sender,receivedDateTime,hasAttachments,webLink"
    }
    response = requests.get(url, headers=headers, params=params)
    if response.status_code == 200:
        messages = response.json().get("value", [])
        with open(output_path, mode="w", newline="", encoding="utf-8") as csv_file:
            writer = csv.writer(csv_file)
            writer.writerow(["Tiêu đề", "Người gửi", "Ngày nhận", "Có tệp đính kèm", "Liên kết Web"])
            for msg in messages:
                sender_email = msg.get("sender", {}).get("emailAddress", {}).get("address", "Không rõ")
                writer.writerow([
                    msg.get("subject"),
                    sender_email,
                    msg.get("receivedDateTime"),
                    msg.get("hasAttachments"),
                    msg.get("webLink")
                ])
        print(f"[THÀNH CÔNG] Đã hoàn thành quét kiểm toán. Kết quả xuất ra: {output_path}")
    else:
        print(f"[LỖI] Quét thất bại. Code: {response.status_code}, Phản hồi: {response.text}")
```

###### 3. Tập lệnh Phân tích Dung lượng & Định vị Tệp lớn OneDrive (`user-check.py`)
Tập lệnh này kiểm tra tình trạng sử dụng dung lượng lưu trữ OneDrive của người dùng và lọc ra các tệp lớn vượt ngưỡng cấu hình, giúp quản trị viên cô lập các tệp dung lượng quá khổ.

```python
import requests

def analyze_onedrive_storage(access_token: str, user_upn: str, size_threshold_mb: int = 100):
    """Kiểm tra hạn mức OneDrive của người dùng và liệt kê các tệp lớn hơn ngưỡng chỉ định."""
    url = f"https://graph.microsoft.com/v1.0/users/{user_upn}/drive"
    headers = {"Authorization": f"Bearer {access_token}"}
    
    # Lấy thông tin hạn mức ổ đĩa
    drive_resp = requests.get(url, headers=headers)
    if drive_resp.status_code != 200:
        print(f"[LỖI] Không thể lấy thông tin hạn mức. Code: {drive_resp.status_code}")
        return
        
    quota = drive_resp.json().get("quota", {})
    total_gb = quota.get("total", 0) / (1024**3)
    used_gb = quota.get("used", 0) / (1024**3)
    print(f"User: {user_upn} | Tổng dung lượng: {total_gb:.2f} GB | Đã dùng: {used_gb:.2f} GB ({quota.get('used', 0)/(quota.get('total', 1))*100:.1f}%)")

    # Tìm kiếm các tệp lớn
    threshold_bytes = size_threshold_mb * 1024 * 1024
    search_url = f"{url}/root/search(q='')"
    params = {
        "$filter": f"size gt {threshold_bytes}",
        "$select": "name,size,webUrl"
    }
    search_resp = requests.get(search_url, headers=headers, params=params)
    if search_resp.status_code == 200:
        large_files = search_resp.json().get("value", [])
        print(f"Các tệp lớn tìm thấy (> {size_threshold_mb} MB):")
        for item in large_files:
            file_mb = item.get("size", 0) / (1024**2)
            print(f" - {item.get('name')} ({file_mb:.2f} MB) -> {item.get('webUrl')}")
    else:
        print(f"[LỖI] Truy vấn tệp lớn thất bại. Code: {search_resp.status_code}, Phản hồi: {search_resp.text}")

---

#### 2.5. vSAN Hybrid vẫn kẹt layout 32-bit với ổ ~32 TB

Trên cụm vCenter / vSAN 4 host, tính tổng ổ phải ra khoảng 32 TB (`30,467,072 MB` ESXi thấy), nhưng vSAN chỉ nhận dung lượng theo cấu hình cũ. Tôi nâng ESXi lên `7.0.3 build-20328353` và lên `diskFormatVersion: 15` rồi vẫn không nhận đủ.

##### Output thực tế kiểm tra bằng `vdq`

```text
[root@esxi-host-01:~] vmware -vl
VMware ESXi 7.0.3 build-20328353
VMware ESXi 7.0 Update 3

[root@esxi-host-01:~] vdq -q
# Ổ boot ESXi:    51200 MB    | 512e | Ineligible (Has partitions) — bình thường
# Cache SSD:      1830784 MB  | 512n | IsSSD: 1 | IsCapacityFlash: 0 | In-use for VSAN
# Ổ capacity:     30467072 MB | 512e | IsSSD: 0 | IsCapacityFlash: 0 | In-use for VSAN

[root@esxi-host-01:~] vdq -s -d naa.<capacity-disk>
{
   "numMappedDisks":    1,
   "SSD:1":             0,
   "isAllFlash:1":      0,
   "diskFormatVersion": 15,
   "diskgroupLayout":   "32 bit",
   "clusterUUID":       "00000000-0000-0000-0000-000000000000"
}
```

##### Mô hình vSAN thực tế đang chạy (đối chiếu tài liệu Broadcom)

Nhìn output trên thì cụm này đang chạy **vSAN OSA Hybrid** (`isAllFlash: 0`), không phải All-Flash:

| Mục | Thực tế trên host | Theo tài liệu Broadcom / Dell |
| --- | --- | --- |
| Cấu trúc disk group | 1 cache SSD (`1,830,784 MB`, `512n`) + 1 ổ capacity (`30,467,072 MB`, `512e`) | vSAN OSA tối đa 5 disk group/host, mỗi group tối đa 7 ổ capacity; vSAN 7.0 hỗ trợ ổ vật lý tối đa 32 TB |
| Vai trò tầng cache | 1 ổ flash (`IsSSD: 1`) | Hybrid chia cache **70% read cache / 30% write buffer**; khuyến nghị ≥ **10%** dung lượng VM thực dùng (chưa tính FTT replica). Tỷ lệ thô ở đây là `1.83 / 30.47 ≈ 6.0%`, nên cần để ý nếu dữ liệu thực dùng vượt khoảng ~18 TB |
| Layout metadata | `diskFormatVersion: 15`, `diskgroupLayout: "32 bit"` | Với layout `32-bit`, ổ **≥ 16 TB** (tắt dedup/compression) hoặc **≥ 4 TB** (bật) sẽ dính cảnh báo Skyline Health và không nhận đủ dung lượng ([Dell KB 000439239](https://www.dell.com/support/kbdoc/en-us/000439239/vsan-convert-disk-group-layout-to-64-bit-for-16tb-plus-drives-to-enable-full-capacity)) |
| `clusterUUID` | `00000000-0000-0000-0000-000000000000` | Cần kiểm chứng thêm bằng `esxcli vsan cluster get`, không kết luận vội host bị tách cluster chỉ từ `vdq -s` |

##### Vì sao upgrade xong vẫn là `32 bit`

Nâng ESXi (`7.0.3`) và nâng `diskFormatVersion` (`15`) **chỉ nâng version tại chỗ, không đổi layout `32 bit` sang `64 bit`**. Muốn nhận đủ dung lượng ổ ≥ 16 TB thì bắt buộc phải xóa và tạo lại disk group trên **vSAN 7.0 Update 2 trở lên** (`7.0.3` đã đủ điều kiện).

```mermaid
graph TD
    classDef compute fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px
    classDef service fill:#f3e5f5,stroke:#8e24aa,stroke-width:2px
    classDef firewall fill:#ffebee,stroke:#c62828,stroke-width:2px
    classDef edge fill:#e1f5fe,stroke:#0288d1,stroke-width:2px

    subgraph NOW["Disk Group Hybrid hiện tại (32-bit)"]
        CACHE["Cache SSD - 1,830,784 MB (512n, 70%R/30%W)"]:::service
        CAP["Ổ Capacity - 30,467,072 MB (512e)"]:::firewall
        DG32["diskFormatVersion 15 / 32-bit layout"]:::firewall
        CACHE --> DG32
        CAP --> DG32
    end

    subgraph FIX["Đổi sang 64-bit (Dell KB 000439239)"]
        S1["1. Evacuate Data"]:::edge
        S2["2. Xóa Disk Group 32-bit"]:::edge
        S3["3. Tạo lại (tự thành 64-bit trên 7.0 U2+)"]:::edge
        S1 --> S2 --> S3
    end

    DG32 -->|Upgrade tại chỗ vẫn 32-bit| S1
    S3 --> DG64["64-bit layout - nhận đủ ổ ≥ 16 TB"]:::compute
```

##### Quy trình xử lý theo Dell KB 000439239 & tài liệu Broadcom

1. Kiểm tra membership cluster và layout hiện tại:
   ```bash
   esxcli vsan cluster get
   esxcli vsan storage list | grep -i "Layout"
   ```
2. Trong vSphere Client: **Cluster → Configure → vSAN → Disk Management**, chọn disk group `32-bit` rồi **Evacuate Data** (đợi chạy xong; kiểm tra trước dung lượng trống của các host còn lại).
3. Xóa disk group `32-bit` cũ để bỏ metadata cũ.
4. Bấm **Add Disk Group**, ghép lại cache SSD `1,830,784 MB` với ổ capacity `30,467,072 MB`. Trên vSAN 7.0 U2+, group mới tự động nhận `64-bit`.
5. Nếu cần thì chạy `esxcli vsan storage rebalance start`, kiểm tra **vSAN → Health**, xác nhận `Layout: 64-bit` và xem lại tổng dung lượng ở **Cluster → Monitor → vSAN → Capacity**.

##### Tài liệu tham chiếu
- [Dell KB 000439239 — Convert vSAN disk group layout to 64-bit for 16TB+ drives](https://www.dell.com/support/kbdoc/en-us/000439239/vsan-convert-disk-group-layout-to-64-bit-for-16tb-plus-drives-to-enable-full-capacity)
- Broadcom TechDocs — *vSAN 7.0 Planning and Deployment* (giới hạn hybrid: tối đa 5 disk group/host, 7 ổ capacity/group, cache 70/30 read/write, khuyến nghị ≥ 10% dung lượng thực dùng, tối đa 32 TB/ổ vật lý)

---

### 3. Hạ tầng DevOps & Tự động hóa (DevOps & Automation Infrastructure)

#### 3.1. Vòng đời Ứng dụng Doanh nghiệp & Pipeline CI/CD (Enterprise Application Lifecycle & CI/CD Pipelines)

##### Use Case
Quản lý vòng đời phát triển, tự động hóa và đóng gói phát hành các ứng dụng doanh nghiệp với các tiêu chuẩn bảo mật và nền tảng nghiêm ngặt.

##### Problem / Scenario & Solution
**Bài toán:** Đảm bảo việc build, ký và phát hành các ứng dụng đa nền tảng một cách an toàn, lặp lại và tự động mà không để lộ các tệp Keystore bảo mật hoặc phải build thủ công từ máy lập trình viên.
**Giải pháp:** Thiết kế và vận hành **pipeline GitLab CI/CD** nhiều giai đoạn chạy trên các GitLab Runner tự quản (self-hosted). Pipeline tự động lấy mã khóa bảo mật, build các gói phát hành Android App Bundle (AAB) sử dụng **Flutter**, chạy test tự động, tải các build artifact lên **GitLab Package Registry**, và triển khai trực tiếp đến các kênh test nội bộ (internal) và sản xuất (production) của **Google Play Console** thông qua **Fastlane**.

##### Sơ đồ Kiến trúc (Architecture Diagram)
```mermaid
graph TD
    classDef stage fill:#f5f5f5,stroke:#9e9e9e,stroke-width:2px,stroke-dasharray: 5 5;
    classDef job fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef artifact fill:#ffebee,stroke:#c62828,stroke-width:1px;
    classDef external fill:#fffde7,stroke:#f57f17,stroke-width:1px;

    subgraph Stage_CreateKey ["Giai đoạn 1: createkey"]
        Job_CreateKey["Job: createkey<br/>(Alpine OS)"]:::job
    end

    subgraph Stage_Build ["Giai đoạn 2: build"]
        Job_Build["Job: build<br/>(Flutter SDK)"]:::job
    end

    subgraph Stage_Publish ["Giai đoạn 3: publish"]
        Job_PublishPkg["Job: publish_packages<br/>(Curl Image)"]:::job
        Job_DeployPlayStore["Job: deploy_to_chplay<br/>(Fastlane Image)"]:::job
        Job_CreateRelease["Job: release<br/>(Release-cli)"]:::job
    end

    %% External Systems & Storage
    GitLabRegistry[("Đăng ký Gói GitLab")]:::external
    GooglePlay[("Google Play Console<br/>(Nội bộ / Sản xuất)")]:::external

    %% Artifacts & Files
    SecureFiles["Artifact File Bảo mật<br/>(.secure_files/)"]:::artifact
    AppBundle["Artifact Gói Ứng dụng<br/>(app-release.aab)"]:::artifact

    %% Execution Flow
    Job_CreateKey -->|1. Xuất khóa bảo mật| SecureFiles
    SecureFiles -->|2. Lấy khóa bảo mật| Job_Build
    
    Job_Build -->|3. Biên dịch Flutter release| AppBundle
    
    AppBundle -->|4. Lấy gói bundle| Job_PublishPkg
    AppBundle -->|4. Lấy gói bundle| Job_DeployPlayStore
    
    Job_PublishPkg -->|5. Upload AAB qua Curl| GitLabRegistry
    Job_DeployPlayStore -->|5. Đẩy AAB qua Fastlane| GooglePlay
    
    Job_PublishPkg -->|6. Kích hoạt khi thành công| Job_CreateRelease
    Job_DeployPlayStore -->|6. Kích hoạt khi thành công| Job_CreateRelease
    
    Job_CreateRelease -->|7. Liên kết gói AAB từ Package Registry vào Release| GitLabRegistry
    
    class Stage_CreateKey,Stage_Build,Stage_Publish stage;
```

##### Chi tiết Kỹ thuật (Technical Details)
```yaml
variables:
  FLUTTERVER: 3.19.5

stages:
  - createkey
  - build
  - publish

createkey:
  stage: createkey
  image: "alpine:latest"
  before_script:
    - echo "Install bash and curl"
    - apk add --no-cache bash curl
  variables:
    GIT_STRATEGY: clone
  script:
    - chmod +x ./scripts/download-secure
    - bash ./scripts/download-secure
  tags:
    - flutter-runner
  only:
    - tags
  artifacts:
    expire_in: 1 hour
    paths:
      - .secure_files/

build:
  stage: build
  image: "instrumentisto/flutter:${FLUTTERVER}"
  needs:
    - createkey
  variables:
    GIT_STRATEGY: clone
  before_script:
    - flutter pub global activate rps
    - export PATH="$PATH":"$HOME/.pub-cache/bin"
  script:
    - rps reset
    - rps generate all
    - cp .secure_files/* ./android/app/
    - echo "storeFile=./upload-keystore.jks" >> android/key.properties
    - echo "storePassword=${passwordKeyandStore}" >> android/key.properties
    - echo "keyPassword=${passwordKeyandStore}" >> android/key.properties
    - echo "keyAlias=${keyAlias}" >> android/key.properties
    - "APP_VERSION=$(grep -o 'version: [0-9]\\+\\.[0-9]\\+\\.[0-9]\\+' pubspec.yaml | awk '{print $2}')"
    - BUILD_NUMBER=$(TZ=UTC date -d "$CI_JOB_STARTED_AT" "+%Y%m%d%M")
    - flutter build appbundle --build-name=${APP_VERSION} --build-number=${BUILD_NUMBER} --release
  artifacts:
    expire_in: 1 hour
    paths:
      - build/app/outputs/bundle/release/app-release.aab
  dependencies:
    - createkey
  tags:
    - flutter-runner
  only:
    - tags

publish_packages:
  stage: publish
  needs: 
    - build
  image: curlimages/curl:latest
  dependencies: 
    - build
  script:
      - cp -r build/app/outputs/bundle/release ./
      - 'curl --header "JOB-TOKEN: $CI_JOB_TOKEN" --upload-file ./release/app-release.aab "${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/packages/generic/drift-survivors/${CI_COMMIT_TAG}/app-release.aab"'
  only:
    - tags
  tags:
    - flutter-runner

deploy_to_chplay:
  stage: publish
  image: cijumbo/fastlane:2.220.0
  variables:
    GIT_STRATEGY: clone
  dependencies:
    - build
  needs: 
    - build
  before_script:
    - cp -r build/app/outputs/bundle/release ./
    - apt install -y curl bash
    - chmod +x ./scripts/download-secure
    - bash ./scripts/download-secure
    - cp ./.secure_files/google_play_service_account.json ./google_play_api_key.json  
    - bundle update fastlane
  script: 
    - "APP_VERSION=$(grep -o 'version: [0-9]\\+\\.[0-9]\\+\\.[0-9]\\+' pubspec.yaml | awk '{print $2}')"
    - bundle exec fastlane supply --track internal --aab  ./release/app-release.aab --json_key ./google_play_api_key.json --package_name ${Packages_name}
    - bundle exec fastlane supply --track internal --track_promote_to production --changes_not_sent_for_review false  --json_key ./google_play_api_key.json  --package_name ${Packages_name}
  after_script:
    - rm ./google_play_api_key.json
  tags:
    - flutter-runner
  only:
    - tags

release:
  stage: publish
  needs: 
    - publish_packages
    - deploy_to_chplay
  image: registry.gitlab.com/gitlab-org/release-cli:latest
  before_script:
    - apk add git
  script:
    - echo "Creating release $CI_COMMIT_TAG..."
  release:
    tag_name: $CI_COMMIT_TAG
    description: |
      Changes:
      $(git log $(git describe --abbrev=0 --tags --exclude=$CI_COMMIT_TAG).$CI_COMMIT_TAG --oneline --no-decorate --reverse | sed "s/^[^ ]* /- /g")
    assets:
      links:
        - name: AAB
          url: ${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/packages/generic/drift-survivors/${CI_COMMIT_TAG}/app-release.aab
          link_type: package
  only:
    - tags
  tags:
    - flutter-runner
```

---

#### 3.2. Cấp phát Container theo yêu cầu & Định tuyến Biên Traefik (On-Demand Container Provisioning & Traefik Edge Ingress)

##### Use Case
Mở rộng các container instance chạy dịch vụ/worker độc lập theo yêu cầu (on-demand), đồng thời tự động hóa định tuyến Layer 7, ánh xạ subdomain và tự động cấp phát chứng chỉ bảo mật SSL/TLS cho các ứng dụng multi-tenant.

##### Problem / Scenario & Solution
**Bài toán:** Mở rộng các không gian làm việc ảo của người dùng cấp phát động, trong đó mỗi session yêu cầu một container Docker độc lập. Việc cập nhật động các thay đổi vào một file docker-compose duy nhất có dung lượng lớn gây ra độ trễ tải lại rất cao (khoảng 15-30 giây).
**Giải pháp:** Phát triển một hệ thống điều phối micro-orchestration sử dụng Python Flask API, Redis và API Portainer. Khi người dùng yêu cầu một session mới, API sẽ triển khai một **Micro-Stack** riêng biệt (một file docker-compose độc lập cho từng user) thông qua các endpoint API của Portainer, giúp giảm thời gian triển khai xuống chỉ còn **1-2 giây**. Cấu hình **Traefik** làm proxy ngược ở biên (edge reverse proxy), tự động nhận diện các nhãn (labels) của container mới qua Docker provider, tự động map subdomain và gửi yêu cầu cấp chứng chỉ SSL đến Let's Encrypt.

##### Sơ đồ Kiến trúc (Architecture Diagram)
```mermaid
graph TD
    classDef client fill:#eceff1,stroke:#37474f,stroke-width:2px;
    classDef server fill:#e3f2fd,stroke:#1565c0,stroke-width:2px;
    classDef cache fill:#ffebee,stroke:#c62828,stroke-width:2px;
    classDef docker fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef proxy fill:#efebe9,stroke:#4e342e,stroke-width:2px;
    classDef ext fill:#fffde7,stroke:#f57f17,stroke-width:2px;

    User([Trình duyệt Người dùng]):::client
    API[Cổng API / Flask]:::server
    Redis[(Redis Cache / Lưu trữ Session)]:::cache
    Portainer[Máy chủ Portainer]:::docker
    DockerEngine[Docker Engine]:::docker
    WorkerContainer[Container Worker Cô lập]:::docker
    Traefik[Proxy Biên Traefik]:::proxy
    LetsEncrypt[Let's Encrypt CA]:::ext
    AuthProvider[Cổng Xác thực Ngoài / Gateway Từ xa]:::ext

    %% Flow 1: Authentication
    User -->|1. Yêu cầu Session Đăng nhập| API
    API -->|2. Cache trạng thái Session & thông tin Agent| Redis
    API -->|3. Thiết lập kết nối & lấy ngữ cảnh xác thực| AuthProvider
    User -->|4. Gửi request kiểm tra trạng thái| API
    User -->|5. Xác thực / Xác nhận ngoại băng| AuthProvider
    API -->|6. Lấy thông tin tài khoản đã xác thực| AuthProvider
    
    %% Flow 2: Provisioning
    User -->|7. Gửi Yêu cầu Cấp phát| API
    API -->|8. Triển khai Micro-Stack độc lập| Portainer
    Portainer -->|9. Tạo Stack Docker Compose riêng| DockerEngine
    DockerEngine -->|10. Khởi động Container Dynamic Worker| WorkerContainer
    
    %% Flow 3: Routing & SSL
    Traefik -.->|11. Giám sát sự kiện Docker Socket| DockerEngine
    Traefik -.->|12. Tự động nhận diện luật định tuyến qua label & mạng ngoài chia sẻ| WorkerContainer
    Traefik -->|13. Thực hiện ACME challenge & lấy chứng chỉ SSL| LetsEncrypt
    User -->|14. Truy cập worker cô lập qua Subdomain HTTPS| Traefik
    Traefik -->|15. Proxy ngược lưu lượng mạng| WorkerContainer
```

##### Chi tiết Kỹ thuật (Technical Details)
| Thành phần | Công nghệ | Mô tả |
| :--- | :--- | :--- |
| **API Gateway & Logic** | **Python Flask (asyncio, PyYAML)** | Xử lý quản lý session động, phân tích cấu hình Docker Compose và tích hợp với API điều phối. |
| **Lưu trữ trạng thái & Cache**| **Redis** | Lưu cache session token, khóa thực thi và các trạng thái xác minh tạm thời để tránh xung đột request. |
| **Client Điều phối** | **Portainer API** | Cấp phát lập trình các **Micro-Stacks** (file compose độc lập) qua API Portainer (`POST /api/stacks/create/standalone/string`), giải quyết độ trễ cập nhật của compose nguyên khối (~15-30s giảm xuống dưới một giây). |
| **Proxy ngược ở biên** | **Traefik (Docker Provider)** | Đăng ký động đường dẫn định tuyến, ràng buộc subdomain, tự động giải quyết SSL challenge qua Let's Encrypt (HTTP/DNS challenge) và quản lý lưu lượng client. |
| **Môi trường Worker** | **Docker Container** | Một instance không gian làm việc cô lập chạy các microservice theo yêu cầu cho từng người dùng đã xác thực. |

```yaml
networks:
  custom_network:
    name: app_cloud_system_custom_network
    external: true

services:
  account-${phone_number}:
    image: enterprise/app-service:latest
    networks:
      - custom_network
    labels:
      - "traefik.enable=true"
      - "traefik.http.services.service-${service_id}.loadbalancer.server.port=5001"
      - "traefik.http.routers.service-${service_id}-https.rule=Host(`service-${service_id}.domain.com`)"
      - "traefik.http.routers.service-${service_id}-https.entrypoints=websecure"
      - "traefik.http.routers.service-${service_id}-https.tls=true"
      - "traefik.http.routers.service-${service_id}-https.tls.certresolver=letsencrypt"
```
