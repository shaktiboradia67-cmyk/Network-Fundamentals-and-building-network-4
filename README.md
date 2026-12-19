# Network-Fundamentals-and-building-network-4
# Q1.<p>Build a Packet Tracer file named 'kirana_subnets.pkt' for a fictional kirana chain, Sai Kirana Mart, with one 2960 switch named SW-KIRANA and eight PCs named HO-PC1, HO-PC2, B1-PC1, B1-PC2, B2-PC1, B2-PC2, B3-PC1 and B3-PC2, connected to Fa0/1 to Fa0/8 in that order. Hint: Rename devices on the Config tab so the names appear in your proof. Constraint: Leave the switch at its default configuration.</p>
Ans.> # 🏪 Sai Kirana Mart – Network Topology

## 🎯 Objective
To create a basic network topology for a fictional kirana chain named **Sai Kirana Mart** using Cisco Packet Tracer. The network consists of one Cisco 2960 switch and eight PCs connected through FastEthernet ports.

## 🛠️ Procedure

### 🔹 Step 1: Add Network Devices
Open Cisco Packet Tracer.

Add the following devices:

- 1 × Cisco 2960 Switch
- 8 × PCs

### 🔹 Step 2: Rename the Switch

1. Click the switch.
2. Open the Config tab.
3. Rename the switch to:

```text
SW-KIRANA
```

### 🔹 Step 3: Rename the PCs

Rename all eight PCs using the Config tab.

| Original Device | New Device Name |
|---|---|
| PC0 | HO-PC1 |
| PC1 | HO-PC2 |
| PC2 | B1-PC1 |
| PC3 | B1-PC2 |
| PC4 | B2-PC1 |
| PC5 | B2-PC2 |
| PC6 | B3-PC1 |
| PC7 | B3-PC2 |

### 🔹 Step 4: Connect Devices

Use Copper Straight-Through cables to connect all PCs to the switch.

| PC Name | Switch Port |
|---|---|
| HO-PC1 | Fa0/1 |
| HO-PC2 | Fa0/2 |
| B1-PC1 | Fa0/3 |
| B1-PC2 | Fa0/4 |
| B2-PC1 | Fa0/5 |
| B2-PC2 | Fa0/6 |
| B3-PC1 | Fa0/7 |
| B3-PC2 | Fa0/8 |

### 🔹 Step 5: Verify Network Topology

Check the following:

- All eight PCs are connected to SW-KIRANA.
- Each PC is connected to its assigned FastEthernet port.
- Device names are displayed correctly.
- Switch configuration remains at its default settings.
- No VLAN or IP configuration changes are made.

### 🔹 Step 6: Save the Packet Tracer File

Select **File → Save As** and save the project as:

```text
kirana_subnets.pkt
```

## 📊 Expected Network Devices

| Device Type | Quantity |
|---|---:|
| Cisco 2960 Switch | 1 |
| PCs | 8 |
| Copper Straight-Through Cables | 8 |
| Total Devices | 9 |

## 🏁 Conclusion

Successfully designed the basic network topology for Sai Kirana Mart using Cisco Packet Tracer. Connected eight PCs to a Cisco 2960 switch using FastEthernet ports Fa0/1 through Fa0/8. Renamed all devices according to the given requirements and retained the switch's default configuration.

## 📂 Submission

**File Name:** `kirana_subnets.pkt`

**Switch Name:** `SW-KIRANA`

**Total PCs:** 8

**Connection Type:** Copper Straight-Through
# Q2.<p>Divide 192.168.50.0/24 into four equal subnets for the head office and branches 1, 2 and 3, in that order. Give PC1 of each site the first usable host and PC2 the last usable host of its subnet, set the mask in IP Configuration and leave the gateway blank. Hint: Block size = 256 minus the last mask octet, and the last address of each block is its broadcast address, which cannot be assigned.</p>
Ans.> # 🌐 Task: Divide 192.168.50.0/24 into Four Equal Subnets

## 🎯 Objective
To divide the network `192.168.50.0/24` into four equal subnets and assign the first usable IP address to PC1 and the last usable IP address to PC2 at each site.

## 🧮 Subnet Calculation

- Given Network: `192.168.50.0/24`
- Required Subnets: 4
- New Prefix: `/26`
- Subnet Mask: `255.255.255.192`
- Block Size: `256 - 192 = 64`
- Usable Hosts per Subnet: `62`

## 📊 Subnet Details

| Site | Network Address | First Usable IP | Last Usable IP | Broadcast Address |
|---|---|---|---|---|
| Head Office | 192.168.50.0/26 | 192.168.50.1 | 192.168.50.62 | 192.168.50.63 |
| Branch 1 | 192.168.50.64/26 | 192.168.50.65 | 192.168.50.126 | 192.168.50.127 |
| Branch 2 | 192.168.50.128/26 | 192.168.50.129 | 192.168.50.190 | 192.168.50.191 |
| Branch 3 | 192.168.50.192/26 | 192.168.50.193 | 192.168.50.254 | 192.168.50.255 |

## 🖥️ PC IP Address Configuration

| PC Name | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| HO-PC1 | 192.168.50.1 | 255.255.255.192 | Blank |
| HO-PC2 | 192.168.50.62 | 255.255.255.192 | Blank |
| B1-PC1 | 192.168.50.65 | 255.255.255.192 | Blank |
| B1-PC2 | 192.168.50.126 | 255.255.255.192 | Blank |
| B2-PC1 | 192.168.50.129 | 255.255.255.192 | Blank |
| B2-PC2 | 192.168.50.190 | 255.255.255.192 | Blank |
| B3-PC1 | 192.168.50.193 | 255.255.255.192 | Blank |
| B3-PC2 | 192.168.50.254 | 255.255.255.192 | Blank |

## 🛠️ Procedure

1. Open each PC in Cisco Packet Tracer.
2. Go to **Desktop → IP Configuration**.
3. Select **Static**.
4. Enter the assigned IP address.
5. Enter the subnet mask `255.255.255.192`.
6. Leave the Default Gateway field blank.
7. Repeat these steps for all eight PCs.
8. Save the Packet Tracer project.

## 🏁 Expected Result

- The `/24` network is divided into four equal `/26` subnets.
- Each site receives one subnet.
- PC1 receives the first usable IP address.
- PC2 receives the last usable IP address.
- All PCs have the correct subnet mask.
- Default Gateway fields are left blank.
- Network and broadcast addresses are not assigned to PCs.

## 📂 Submission

Save the completed Packet Tracer file as:

`kirana_subnets.pkt`

## ✅ Conclusion

The network `192.168.50.0/24` was successfully divided into four equal subnets. All eight PCs were assigned the required IP addresses and subnet mask, with their Default Gateway fields left blank.
# Q3.<p>Finish by saving the file and proving each subnet works and stays separate: each PC must ping the other PC of its own site, and HO-PC1 must fail to ping B1-PC1, B2-PC1 and B3-PC1. Paste a subnet table (network, mask, first host, last host, broadcast) and all ping results from the PC command prompts into 'kirana_subnet_proof.txt' and submit both files. Constraint: Do not add a router; the failed pings are your evidence of separation.</p>
Ans.> # 🌐 Sai Kirana Mart – Subnet Connectivity Proof

## 🎯 Objective
To verify that all four subnets work internally and remain separate without using a router.

## 📊 Subnet Table

| Site | Network Address | Subnet Mask | First Host | Last Host | Broadcast Address |
|---|---|---|---|---|---|
| Head Office | 192.168.50.0/26 | 255.255.255.192 | 192.168.50.1 | 192.168.50.62 | 192.168.50.63 |
| Branch 1 | 192.168.50.64/26 | 255.255.255.192 | 192.168.50.65 | 192.168.50.126 | 192.168.50.127 |
| Branch 2 | 192.168.50.128/26 | 255.255.255.192 | 192.168.50.129 | 192.168.50.190 | 192.168.50.191 |
| Branch 3 | 192.168.50.192/26 | 255.255.255.192 | 192.168.50.193 | 192.168.50.254 | 192.168.50.255 |

## 🖥️ Part 1: Same-Subnet Ping Tests

Run these commands in the respective PC command prompts.

**1. Head Office – HO-PC1**
```text
ping 192.168.50.62
```
Expected: Successful ping to HO-PC2.

**2. Head Office – HO-PC2**
```text
ping 192.168.50.1
```
Expected: Successful ping to HO-PC1.

**3. Branch 1 – B1-PC1**
```text
ping 192.168.50.126
```
Expected: Successful ping to B1-PC2.

**4. Branch 1 – B1-PC2**
```text
ping 192.168.50.65
```
Expected: Successful ping to B1-PC1.

**5. Branch 2 – B2-PC1**
```text
ping 192.168.50.190
```
Expected: Successful ping to B2-PC2.

**6. Branch 2 – B2-PC2**
```text
ping 192.168.50.129
```
Expected: Successful ping to B2-PC1.

**7. Branch 3 – B3-PC1**
```text
ping 192.168.50.254
```
Expected: Successful ping to B3-PC2.

**8. Branch 3 – B3-PC2**
```text
ping 192.168.50.193
```
Expected: Successful ping to B3-PC1.

## 🚫 Part 2: Inter-Subnet Ping Tests

Run the following commands from **HO-PC1**.

**1. Ping Branch 1**
```text
ping 192.168.50.65
```
Expected: Ping failure.

**2. Ping Branch 2**
```text
ping 192.168.50.129
```
Expected: Ping failure.

**3. Ping Branch 3**
```text
ping 192.168.50.193
```
Expected: Ping failure.

## 📋 Part 3: Actual Ping Results

Paste the actual command prompt outputs below after running all tests.

### Same-Subnet Ping Results
- HO-PC1 to HO-PC2: [Paste actual output]
- HO-PC2 to HO-PC1: [Paste actual output]
- B1-PC1 to B1-PC2: [Paste actual output]
- B1-PC2 to B1-PC1: [Paste actual output]
- B2-PC1 to B2-PC2: [Paste actual output]
- B2-PC2 to B2-PC1: [Paste actual output]
- B3-PC1 to B3-PC2: [Paste actual output]
- B3-PC2 to B3-PC1: [Paste actual output]

### Inter-Subnet Ping Results
- HO-PC1 to B1-PC1: [Paste actual output]
- HO-PC1 to B2-PC1: [Paste actual output]
- HO-PC1 to B3-PC1: [Paste actual output]

## 🏁 Conclusion

All PCs are configured with their assigned subnet IP addresses and subnet mask. The same-subnet ping tests verify communication between PCs at each site. The inter-subnet ping tests from HO-PC1 are expected to fail because no router is configured to forward traffic between the four subnets.

The network remains separated into four subnets without adding a router.

## 📂 Submission Files

1. `kirana_subnets.pkt` – Completed Cisco Packet Tracer project.
2. `kirana_subnet_proof.txt` – Subnet table and actual ping command prompt results.
