# Lab 01 - Inter-VLAN Routing (Router-on-a-Stick)

Simulasi segmentasi jaringan kantor sederhana menggunakan Cisco Packet Tracer. Di lab ini, jaringan dibagi menjadi dua VLAN untuk memisahkan divisi IT dan Finance, lalu dihubungkan kembali melalui satu port router menggunakan metode *Router-on-a-Stick*.

## Topologi
![Topologi Jaringan](topology-diagram.png)

## Pembagian IP & VLAN

| Perangkat | Port Switch | VLAN | IP Address | Subnet Mask | Gateway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| PC0 (IT-1) | Fa0/1 | VLAN 10 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 (IT-2) | Fa0/2 | VLAN 10 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 (FIN-1) | Fa0/3 | VLAN 20 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 (FIN-2) | Fa0/4 | VLAN 20 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| Router0 | Fa0/5 - Gig0/0 | Trunk (10, 20) | .10.1 & .20.1 | 255.255.255.0 | - |

## Poin Konfigurasi
* **Switch0:** Membuat VLAN 10 (IT) dan VLAN 20 (Finance), mengatur port `Fa0/1-4` sebagai mode *access*, dan mengaktifkan mode *trunk* pada port `Fa0/5` ke arah router.
* **Router0:** Mengaktifkan interface `Gig0/0` dan membuat sub-interface `Gig0/0.10` serta `Gig0/0.20` dengan enkapsulasi `dot1Q` sebagai gateway masing-masing VLAN.

## File Terlampir
* `topology.pkt` — File simulasi Packet Tracer
* `switch0-config.txt` — Hasil `show running-config` pada Switch0
* `router0-config.txt` — Hasil `show running-config` pada Router0

## Hasil Pengujian
Tes `ping` dari PC0 (VLAN 10) ke PC1 (sesama VLAN 10), gateway `192.168.10.1`, dan PC2 (VLAN 20) berjalan normal:

![Hasil Ping](ping-verification.png)
