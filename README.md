# Senior P2P Architect — Technical Exercise

Welcome. This exercise is part of the interview process for the Senior P2P Architect role.

Time budget: target 4–6 hours of focused work.

Table of Contents
- The Brief
- What You Will Build
- Functional Requirements
- Constraints & Ground Rules
- Deliverables
- Candidate Sections to Fill In

## 1. The Brief

Design and implement a decentralized module registry using the Pear Stack:

* [pear-runtime](https://github.com/holepunchto/pear-runtime) - P2P OTA Updates Module
* [pear](https://github.com/holepunchto/pear) - Command Line Interface (CLI) for P2P Deployments
* [bare](https://github.com/holepunchto/bare) - Embeddable JavaScript Runtime
* [bare*](https://github.com/holepunchto/?q=bare&type=all&language=&sort=) module ecosystem - Native Capabilities
* [hyper*|auto*](https://github.com/orgs/holepunchto/repositories?q=hyper+OR+auto&type=all) module ecosystem - P2P Capabilities 

It must be in the form of a standalone binary and update P2P, see [hello-pear-bare](https://github.com/holepunchto/hello-pear-bare).

The registry must 

* be implemented with the Pear Stack
* allow publishers to publish module metadata
* consumers to discover module versions
* have no central point, no authoritative server
* use SemVer

Every peer must be able to:

* publish modules
* replicate module metadata
* answer registry queries

Peers may:

* join and leave at any time
* remain offline for long periods
* reconnect after missing updates
* encounter conflicting or malicious data

## 2. What You Will Build

Implement a minimal registry peer.

The implementation scope is intentionally narrow.

Everything beyond is intentionally unspecified and should be addressed in the architecture discussion.

Capabilities:

* Publish
* Resolve
* Replicate
* Persist

All failure modes must be addressed and handled.

## 3. Functional Requirements
### 3.0 Interface

Expose a minimal interface for:

* publish
* resolve

### 3.1 Publish Module Metadata

A peer must be able to publish module metadata.

At minimum:

```json
{
  "name": "package-name",
  "version": "1.0.0"
}
```

Additional fields are optional.

### 3.2 Resolve Module Metadata

A peer must be able to resolve package metadata:

```
{name, version}
```

### 3.3 Durability

Registry state must survive systemic outages, ie it must survive all peers going offline.

It must survive user access/data loss. Outline recovery stategies.

## 4. Constraints & Ground Rules

The purpose of this exercise is architectural reasoning.

Keep the implementation intentionally small.

AI assistance is permitted but you are responsible for any mistakes, noise or de facto decisions/assumptions AI makes.

All submitted design decisions must be defensible during discussion.

## 5. Deliverables

* peer-to-peer registry system proof-of-concept with end-to-end user capability per requirements
* detailed thorough completion of this READMEs TODOs 

## 6. Candidate Sections to Fill In

Replace every <TODO ...> placeholder. 

**For each section discuss the implementation as-is and then describe next steps and long term evolution.**

### 6.0 Development

<TODO — describe how to run the project, development workflow, testing workflow, running local peers>

### 6.1 Architecture Overview

<TODO — describe the overall architecture and rationale>

### 6.2 Registry Ownership Model

<TODO — who owns package names? >

### 6.3 Data Model

<TODO — describe structure, layout, schemas, flow, metadata, indexing..>

### 6.4 Replication

<TODO — describe the topology and trade-offs>

### 6.5 Conflict Resolution

<TODO — how are conflicting publications handled?>

### 6.6 Trust & Verification

<TODO — describe the strategy at a protocol level>

### 6.7 Query & Discovery Model

<TODO — how do peers find packages?>

### 6.8 Failure Modes

<TODO — enumerate the modes and discuss handling>

### 6.9 Testing Strategy

<TODO — outline test modes >

### 6.10 Observability

<TODO — discuss>

### 6.11 Security

<TODO — describe attack surfaces, hardening, mitigations, recovery strategies>

### 6.12 Scaling & Performance

<TODO — can it reach planet-scale without bottlenecking somewhere?>

### 6.13 Deployment

<TODO — describe the deployment pipeline and process>

### 6.14 Ecosystem Compatiblity

<TODO - existing package manager interopability with the p2p registry >

### 6.15 Trade-offs

<TODO — describe trade-offs made, rejected alternatives>

### 6.16 Roadmap

<TODO — describe current feature set, target MVP features and target feature-complete set >

### 6.17 Other Notables

<TODO — anything else noteworthy>