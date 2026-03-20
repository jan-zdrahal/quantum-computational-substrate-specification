# Quantum Computational Substrate Specification

Version: 1.0  
Status: Stable  
Date: 2026-03-20  

Author: Jan Zdráhal  
ORCID: https://orcid.org/0009-0005-2012-1234  
DOI: https://doi.org/10.5281/zenodo.19129696  

---

## Overview

This document defines an abstract operational model for quantum computational substrates.

It formalizes quantum state-transition systems over density operators and admissible operations, including CPTP maps and quantum instruments, with explicitly defined execution and measurement semantics.

The specification is architecture-neutral and does not introduce new physical theory.

---

## Scope

This specification defines:

- an abstract quantum state-transition model over density operators  
- admissible quantum operations including CPTP maps and measurement instruments  
- non-selective execution semantics and selective measurement semantics  

This specification does not define:

- any physical quantum hardware implementation  
- any circuit model, programming language, or execution environment  
- any classical control, timing, or concurrency model  

---

## Conceptual Structure

The specification is organized into the following components:

### Quantum Substrate System

An abstract state-transition system defined as QS = (H, Q, O, E).

- density-operator state space  
- admissible operation set  
- non-selective evolution relation  

---

### Execution Model

A deterministic execution model defined over non-selective evolution.

- operation sequences over O  
- relational execution semantics  
- deterministic subset over CPTP channels  

---

### Measurement Semantics

A probabilistic measurement model defined independently of execution.

- outcome probability distribution  
- conditional post-measurement states  
- non-selective state update  

---

## Publication

The authoritative version of this specification is available at:

https://doi.org/10.5281/zenodo.19129696

---

## Versioning

The authoritative version is defined by the publication reference above.

Repository content must not contradict the authoritative version.

---

## Related Specifications

Deterministic System Specification: https://doi.org/10.5281/zenodo.18830029  

---

## License

This specification is licensed under:

Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0)
