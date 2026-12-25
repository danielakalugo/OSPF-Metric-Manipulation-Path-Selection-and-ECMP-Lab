# OSPF Metric Manipulation, Path Selection and ECMP

## Project Overview

This project explores advanced OSPF path selection and metric manipulation using a five-router topology in EVE-NG. The lab demonstrates how OSPF calculates the shortest path, how interface costs influence routing decisions, and how Equal-Cost Multi-Path (ECMP) allows multiple paths to be installed in the routing table.

The topology represents a connection between a headquarters network and a remote data centre, with two alternative paths between the endpoints.

## Network Topology

The network consists of five routers connected in a diamond topology, providing two parallel paths between R1 (Headquarters) and R5 (Remote Data Centre).

![OSPF Lab 5 Topology](screenshots/ospf-lab5-topology.png.png)

## Objectives

- Understand OSPF cost calculation and shortest-path selection.
- Examine how interface cost manipulation influences routing decisions.
- Configure and investigate Equal-Cost Multi-Path (ECMP).
- Modify OSPF reference bandwidth and observe its effect on interface costs.
- Analyse routing table entries and next-hop selection.
- Investigate directional path selection and asymmetric routing.

## Network Design

| Router | Role |
|---|---|
| R1 | Headquarters |
| R2 | Primary/alternative transit path |
| R3 | Alternative/primary transit path |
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

Loopback interfaces were configured on the routers using their respective router IDs.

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

## Implementation and Testing

The lab explored different OSPF routing scenarios, including:

1. Default OSPF cost calculation and path selection.
2. Interface cost manipulation to influence preferred routing paths.
3. Equal-cost path configuration and ECMP behaviour.
4. Reference bandwidth adjustment to examine OSPF metric recalculation.
5. Directional route selection and the implications of asymmetric routing.

## Verification Commands

The following Cisco IOS commands were used to examine OSPF operation and routing decisions:

```cisco
show ip ospf neighbor
show ip ospf interface
show ip route ospf
show ip route
show ip cef
show ip ospf rib
show ip ospf database
```

These commands help verify neighbour relationships, interface metrics, installed routes, next-hop selection and OSPF routing information.

## Key Learning Outcomes

This lab provided practical experience in understanding how OSPF calculates and selects routing paths. It demonstrated how interface costs and reference bandwidth influence route selection, alongside the operation of ECMP in networks with multiple equal-cost paths.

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
- OSPF routing and verification screenshots.
- Project documentation.

---

**Author:** Daniel Akalugo  
**Project Category:** Network Engineering / Routing and Switching
