# Business Context Manifest (BCM) Specification v1.0

An open standard for AI agent B2B transactions.

## What is BCM?

A Business Context Manifest is a structured JSON file a company publishes once, describing how external AI agents should interact with it for specific transaction types.

## The Problem

AI procurement agents are already live. But when an agent tries to submit an invoice or send a purchase order, it has no idea what format you accept, what fields are required, or where to send it.

## The Solution

One API call returns everything an agent needs:

GET https://bcmspec.org/api/bcm/{domain}/{transaction_type}

## Registry

List your company free at https://bcmspec.org

## License

Apache 2.0
