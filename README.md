# PASTA Threat Model — Sneaker Marketplace Mobile App

## Project overview
A security threat-modeling exercise for a mobile marketplace that connects sneaker buyers and sellers. The assessment uses the **PASTA (Process for Attack Simulation and Threat Analysis) framework** across its seven stages to identify business objectives, technical scope, data flows, threats, vulnerabilities, attack paths, and mitigations.

> **Project type:** Security analysis / threat modeling  
> **Application:** Sneaker marketplace mobile app  
> **Framework:** PASTA (7 stages)  
> **Status:** Educational portfolio project

## Business context
The app allows users to create accounts, sign in, search sneaker listings, message sellers, rate sellers, and purchase shoes through multiple payment options. User privacy and compliant payment handling are key business concerns.

## Repository contents
- [`threat-model.md`](threat-model.md) — detailed seven-stage PASTA assessment, data-flow diagram, attack tree, and controls.

## Key findings (exercise assumptions)
- SQL injection is a possible risk if database queries are assembled unsafely.
- Account takeover or session hijacking may be possible if credentials and sessions are weakly protected.
- Insider misuse may expose customer or transaction data.

## Recommended safeguards
1. Use parameterized SQL queries.
2. Enforce strong authentication, MFA where appropriate, and secure session management.
3. Protect data in transit with TLS and sensitive stored data with encryption and managed keys.
4. Apply least-privilege access, audit logging, and monitoring.

## Important technical note
SHA-256 is a cryptographic hash function; it does **not** encrypt data. For password storage, use a dedicated password-hashing scheme (such as Argon2id, bcrypt, or scrypt) with salts and suitable parameters. Avoid storing raw payment-card data; use a compliant payment provider/tokenization where possible. These are recommendations for the portfolio analysis, not claims about a real deployed system.

## How to use
Review `threat-model.md`. Diagrams are written in Mermaid and can be rendered by GitHub in Markdown.

## Disclaimer
This is a learning exercise based on the course scenario and supplied worksheet. The architecture and threats are modeled assumptions, not a production assessment or penetration test.
