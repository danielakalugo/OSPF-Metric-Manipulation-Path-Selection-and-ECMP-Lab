# OSPF Metric Manipulation, Path Selection and ECMP

## Project Overview

This project explores advanced OSPF path selection and metric manipulation using a five-router topology in EVE-NG. The lab demonstrates how OSPF calculates the shortest path, how interface costs influence routing decisions, and how Equal-Cost Multi-Path (ECMP) allows multiple paths to be installed in the routing table.

The topology represents a connection between a headquarters network and a remote data centre, with alternative paths between the endpoints.

## Network Topology

The following five-router topology was implemented in EVE-NG to investigate OSPF metric manipulation, path selection and routing behaviour.

![OSPF Lab 5 Network Topology](<screenshots/ospf-lab5-topology.png.png>)

## Implementation and Verification

### 1. R1 – Initial Routing and Path Selection

The following screenshot captures the routing information and OSPF behaviour observed on R1 during the lab.

![R1 Initial Routing Evidence](<screenshots/LAB 5 R1 SCREENSHOT 1.png>)

### 2. R2 – Routing Table Analysis

The routing table on R2 provides evidence of the routes learned through OSPF and the router's path selection decisions.

![R2 Routing Table](<screenshots/R2 routing table.png>)

### 3. R3 – Alternative Path Verification

This screenshot captures the routing information observed on R3, providing additional evidence of OSPF operation across the alternative path.

![R3 Verification](<screenshots/R3 SCREENSHOT 1.png>)

### 4. R1 – Additional Routing Verification

Additional verification was performed on R1 to examine its routing behaviour and forwarding decisions.

![R1 Additional Verification](<screenshots/ROUTER 1 SCREENSHOT 2.png>)

### 5. R4 – OSPF Configuration and Routing Analysis

The following screenshots document the OSPF configuration and routing information observed on R4.

**R4 – Screenshot 1**

![R4 OSPF Verification 1](<screenshots/Router 4 screenshot 1.png>)

**R4 – Screenshot 2**

![R4 OSPF Verification 2](<screenshots/Router 4 screenshot 2.png>)

## Objectives

- Understand OSPF cost calculation and shortest-path selection.
- Examine how interface cost manipulation influences routing decisions.
- Configure and investigate Equal-Cost Multi-Path (ECMP).
- Modify OSPF reference bandwidth and observe its effect on interface costs.
- Analyse routing table entries and next-hop selection.
- Investigate directional path selection and asymmetric routing.

## Network Design

The lab consists of five routers connected through two alternative paths.

| Router | Role |
|---|---|
| R1 | Headquarters |
| R2 | First transit path |
| R3 | Alternative transit path |
| R4 | Convergence router |
| R5 | Remote Data Centre |

### IP Addressing Scheme

| Connection | Network |
|---|---|
| R1 – R2 | 10.0.12.0/30 |
| R1 – R3 | 10.0.13.0/30 |
| R2 – R4 | 10.0.24.0/30 |
| R3 – R4 | 10.0.34.0/30 |
| R4 – R5 | 10.0.45.0/30 |

## Technologies and Concepts

- EVE-NG Community Edition
- Cisco IOS
- OSPFv2
- OSPF Cost Manipulation
- Equal-Cost Multi-Path (ECMP)
- OSPF Reference Bandwidth
- Shortest Path First (SPF)
- Routing Table Analysis
- Asymmetric Routing

## Verification Commands

The following Cisco IOS commands were used to examine OSPF operation and routing decisions:

```cisco
show ip ospf interface
show ip route ospf
show ip route
show ip cef
show ip ospf rib
show ip ospf database
```

## Key Learning Outcomes

This lab provided practical experience in understanding how OSPF calculates and selects routing paths. It explored how interface costs and reference bandwidth influence route selection, alongside the operation of ECMP in networks with multiple equal-cost paths.

It also reinforced the importance of analysing forward and return traffic independently when manipulating routing metrics in multi-path network environments.

## Lab Environment

- **Platform:** EVE-NG Community Edition
- **Routing Protocol:** OSPFv2
- **OSPF Process:** 10
- **Area:** 0
- **Devices:** 5 Cisco routers

## Project Files

- EVE-NG exported lab archive.
- Network topology screenshot.
- Router configuration and routing verification screenshots.
- Project documentation.

---

**Author:** Daniel Akalugo  
**Project Category:** Network Engineering / Routing and Switching
