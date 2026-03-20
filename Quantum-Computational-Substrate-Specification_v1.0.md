# Quantum Computational Substrate Specification

Version: 1.0  
Status: Stable
Date: 2026-03-20  
Author: Jan Zdráhal  
ORCID: https://orcid.org/0009-0005-2012-1234  

Document License: Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0)  
Copyright (c) 2026 Jan Zdráhal

---

## Abstract

This document defines an abstract operational model for quantum computational substrates.

The specification introduces a formal state-transition structure describing admissible quantum states, operations, and evolution relations. It defines the measurement semantics, execution model, and conformance conditions for systems implementing the abstract substrate model.

The specification is architecture-neutral and independent of any physical quantum hardware, gate set, or execution environment.

This specification defines an abstract operational model and does not introduce new physical theory.

---

## 1. Scope

This specification defines the abstract state-transition semantics of quantum computational substrates.

The specification formally defines:

- the abstract quantum substrate model
- the structure of quantum states and operations
- the quantum state evolution relation
- measurement semantics and probabilistic outcome structure
- the system instance model
- execution semantics
- conformance requirements

The specification is implementation-independent and does not assume any particular quantum hardware technology.

### 1.1 Non-Goals

This specification does not define:

- any physical qubit implementation
- noise models or calibration procedures
- circuit encoding or intermediate representations
- quantum programming languages
- classical control systems
- execution services or network protocols
- concurrency or scheduling models
- real-time execution semantics

These concerns are outside the scope of this specification.

---

## 2. Normative References

The following works provide normative mathematical foundations used by this specification.

1.	Nielsen, M. A., Chuang, I. L.
Quantum Computation and Quantum Information. Cambridge University Press.

2.	Watrous, J.
The Theory of Quantum Information. Cambridge University Press.

3.	Holevo, A. S.
Probabilistic and Statistical Aspects of Quantum Theory.

---

## 3. Terms and Definitions

For the purposes of this document, the following terms apply.

### 3.1 Quantum Substrate System (QS)

An abstract state-transition system over quantum states and admissible operations.

Formally defined in Section 5.

### 3.2 Quantum State

A density operator representing the state of a quantum substrate within the scope of this specification.

### 3.3 Quantum Operation

An admissible transformation of quantum states.

Quantum operations include:

- deterministic operations represented by completely positive trace-preserving (CPTP) maps  
- measurement operations represented by quantum instruments

### 3.4 Measurement Instrument

A finite collection of completely positive maps representing measurement outcomes and their associated state updates.

### 3.5 System Instance

A pair consisting of a quantum substrate system and an initial quantum state.

### 3.6 Execution

The application of a finite sequence of quantum operations to a system instance.

---

## 4. Mathematical Foundations

### 4.1 Hilbert Space

Let H be a finite-dimensional complex Hilbert space.

Let d = dim(H).

Let I denote the identity operator on H.

### 4.2 Linear Operators

Let L(H) denote the set of linear operators on H.

### 4.3 Density Operators

The set of quantum states is defined as:

D(H) = { ρ ∈ L(H) | ρ ≥ 0 and Tr(ρ) = 1 }

### 4.4 Completely Positive Maps

A map Φ : L(H) → L(H) is completely positive if it preserves positivity under tensor extension.

### 4.5 CPTP Maps

A map Φ : L(H) → L(H) is completely positive and trace-preserving (CPTP) if:

- Φ is completely positive  
- Tr(Φ(ρ)) = 1 for all ρ ∈ D(H)

### 4.6 Quantum Instruments

A quantum instrument is a finite family of completely positive maps:

{ Φ_k }_{k ∈ K}

where K is a finite non-empty outcome set, and the map:

Φ = Σ_{k ∈ K} Φ_k

is completely positive and trace-preserving.

---

## 5. Quantum Substrate System

### 5.1 Formal Definition

A quantum substrate system is defined as:

QS = (H, Q, O, E)

where:

- H is a finite-dimensional complex Hilbert space  
- Q = D(H) is the set of quantum states  
- O is the set of admissible quantum operations  
- E ⊆ Q × O × Q is the evolution relation  

### 5.2 Operation Set

The operation set O is defined as:

O = O_channel ∪ O_measurement

where:

- O_channel consists of CPTP maps Φ : L(H) → L(H)  
- O_measurement consists of quantum instruments {Φ_k}

### 5.3 Evolution Relation

The evolution relation:

E ⊆ Q × O × Q

defines admissible non-selective state transitions.

For:

- o ∈ O_channel:

  (ρ, o, ρ′) ∈ E iff ρ′ = Φ(ρ)

- o ∈ O_measurement:

  (ρ, o, ρ′) ∈ E iff ρ′ = Σ_{k ∈ K} Φ_k(ρ)

The evolution relation represents non-selective quantum evolution.

---

## 6. Axioms

A quantum substrate system QS = (H, Q, O, E) satisfies the following axioms.

### Q1 — State Validity

For all ρ ∈ Q:

ρ ≥ 0  
Tr(ρ) = 1  

### Q2 — Closure Under Channels

For all Φ ∈ O_channel and ρ ∈ Q:

Φ(ρ) ∈ Q  

### Q3 — Closure Under Measurement

For all measurement operations {Φ_k} ∈ O_measurement and ρ ∈ Q:

Σ_{k ∈ K} Φ_k(ρ) ∈ Q  

### Q4 — Uniqueness of Channel Evolution

For all Φ ∈ O_channel and ρ ∈ Q:

If (ρ, Φ, ρ₁) ∈ E and (ρ, Φ, ρ₂) ∈ E, then:

ρ₁ = ρ₂

---

## 7. System Instance

A system instance is defined as:

InstQ = (QS, ρ₀)

where:

- QS is a quantum substrate system  
- ρ₀ ∈ Q is the initial state  

Execution semantics are defined only relative to a system instance.

---

## 8. Execution Semantics

Execution semantics are defined exclusively for non-selective evolution.

### 8.1 Operation Sequences

Let O* denote the set of all finite sequences over O.

An execution input is a sequence:

ω = (o₀, o₁, ..., oₙ) ∈ O*

### 8.2 Relational Execution

Given InstQ = (QS, ρ₀) and ω ∈ O*,

there exists a sequence of states:

(ρ₀, ρ₁, ..., ρₙ₊₁)

such that for all k in [0, n]:

(ρ_k, o_k, ρ_k₊₁) ∈ E

All states in the execution sequence belong to Q.

### 8.3 Deterministic Subset

For operation sequences restricted to O_channel, execution defines a total function:

Tq* : Q × O_channel* → Q

such that:

Tq*(ρ₀, ω) = ρₙ₊₁

---

## 9. Measurement Semantics

Measurement semantics define outcome probabilities and conditional states.

These semantics do not modify execution semantics defined in Section 8.

### 9.1 Outcome Probabilities

For a measurement operation {Φ_k} applied to ρ ∈ Q:

p_k = Tr(Φ_k(ρ))

such that:

p_k ≥ 0  
Σ_{k ∈ K} p_k = 1  

### 9.2 Conditional Post-Measurement States

For p_k > 0:

ρ_k = Φ_k(ρ) / p_k

and:

ρ_k ∈ Q

For p_k = 0:

ρ_k is undefined and SHALL NOT be constructed. 

### 9.3 Non-Selective Update

The corresponding non-selective state update is:

ρ′ = Σ_{k ∈ K} Φ_k(ρ)

This non-selective update is used in execution semantics.

---

## 10. Conformance

An implementation conforms to this specification if and only if all of the following conditions are satisfied.

### 10.1 Quantum Substrate Definition

The implementation SHALL define a quantum substrate system:

QS = (H, Q, O, E)

such that:

- H is a finite-dimensional complex Hilbert space  
- Q = D(H) is the set of density operators on H  
- O = O_channel ∪ O_measurement is the set of admissible operations  
- E ⊆ Q × O × Q is the evolution relation  

### 10.2 State Representation

All states produced and consumed by the implementation SHALL be elements of Q.

For all states ρ:

- ρ ≥ 0  
- Tr(ρ) = 1  

### 10.3 Channel Operations

All operations in O_channel SHALL be implemented as completely positive trace-preserving maps:

Φ : L(H) → L(H)

For all Φ ∈ O_channel and all ρ ∈ Q:

Φ(ρ) ∈ Q

### 10.4 Measurement Operations

All operations in O_measurement SHALL be implemented as quantum instruments:

{Φ_k}_{k ∈ K}

such that:

- each Φ_k is completely positive  
- the map Φ = Σ_{k ∈ K} Φ_k is completely positive and trace-preserving  

For all ρ ∈ Q:

ρ′ = Σ_{k ∈ K} Φ_k(ρ)

### 10.5 Evolution Semantics

All state transitions performed by the implementation SHALL conform to the evolution relation E.

For all transitions, the resulting state ρ′ SHALL be defined as:

- ρ′ = Φ(ρ), for Φ ∈ O_channel  
- ρ′ = Σ_k Φ_k(ρ), for {Φ_k} ∈ O_measurement  

### 10.6 Execution Semantics

Execution SHALL be defined over non-selective evolution only.

Given:

InstQ = (QS, ρ₀)  
ω = (o₀, o₁, ..., oₙ) ∈ O*

the implementation SHALL produce a sequence:

(ρ₀, ρ₁, ..., ρₙ₊₁)

such that for all k:

(ρ_k, o_k, ρ_k₊₁) ∈ E

All states in the sequence SHALL belong to Q.

### 10.7 Deterministic Subset

For execution restricted to O_channel, the implementation SHALL define a total function:

Tq* : Q × O_channel* → Q

such that:

Tq*(ρ₀, ω) = ρₙ₊₁

### 10.8 Measurement Semantics

The implementation SHALL compute measurement outcome probabilities as:

p_k = Tr(Φ_k(ρ))

such that:

- p_k ≥ 0  
- Σ_{k ∈ K} p_k = 1  

For all outcomes with p_k > 0, the implementation SHALL define:

ρ_k = Φ_k(ρ) / p_k

Selective outcomes SHALL NOT alter execution semantics defined in Section 8.

### 10.9 Conformance Scope

Conformance to this specification requires adherence to:

- state representation constraints  
- operation typing constraints  
- evolution semantics  
- execution semantics  

This specification does not impose requirements on:

- physical realization  
- classical control systems  
- execution environments  
- performance characteristics  

---

## 11. Versioning

Versioning and compatibility rules are defined in the associated Quantum Computational Substrate Versioning Policy document.

---

## Appendix A — Informative Examples

This appendix provides illustrative examples of quantum substrate systems and admissible operations consistent with this specification.

### A.1 Single-Qubit Substrate

Let:

H = ℂ²

Then:

Q = D(H)

is the set of 2 × 2 density operators.

### A.2 Unitary Channel

Let U be a unitary operator on H.

Define the quantum channel:

Φ(ρ) = U ρ U†

Then:

Φ ∈ O_channel

and for all ρ ∈ Q:

Φ(ρ) ∈ Q

### A.3 Projective Measurement

Let {P_k} be a projective measurement such that:

P_k ≥ 0  
P_k = P_k²  
Σ_{k ∈ K} P_k = I 

Define the instrument:

Φ_k(ρ) = P_k ρ P_k

Then:

{Φ_k} ∈ O_measurement

Non-selective update:

ρ′ = Σ_{k ∈ K} P_k ρ P_k

Outcome probabilities:

p_k = Tr(P_k ρ P_k) = Tr(P_k ρ)

### A.4 General Measurement via Kraus Operators

Let {M_k} be a finite set of operators such that:

Σ_{k ∈ K} M_k† M_k = I

Define:

Φ_k(ρ) = M_k ρ M_k†

Then:

{Φ_k} defines a quantum instrument.

The corresponding POVM elements are:

E_k = M_k† M_k

such that:

E_k ≥ 0  
Σ_{k ∈ K} E_k = I  

### A.5 Depolarizing Channel

Let d = dim(H).

Define:

Φ(ρ) = pρ + (1 - p) I / d

where:

0 ≤ p ≤ 1

Then:

Φ ∈ O_channel

---

END OF Quantum Computational Substrate Specification
