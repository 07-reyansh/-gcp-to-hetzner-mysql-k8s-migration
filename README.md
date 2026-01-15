# GCP to Hetzner MySQL Kubernetes Migration

## Overview
This project demonstrates the design, testing, and migration of a fault-tolerant MySQL cluster
running on Kubernetes. The system is tested for node failures and recovery metrics, then migrated
from Google Cloud Platform (GCP) to Hetzner Cloud to reduce infrastructure costs.

## Tech Stack
- Kubernetes (KIND / GKE / Hetzner)
- Rancher
- Everest MySQL Operator
- MySQL
- Terraform
- Docker

## Project Phases
1. Local Kubernetes lab using KIND
2. MySQL cluster deployment & dummy data injection
3. Node failure and chaos testing
4. Metrics collection & analysis
5. Cloud migration: GCP → Hetzner
6. Cost comparison & final report

## Goals
- Zero data loss during failures
- Measurable recovery time
- Cost-efficient cloud migration
