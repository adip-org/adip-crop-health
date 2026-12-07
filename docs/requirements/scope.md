# Current scope

Source: Group 2 SWEG5107 proposal (ADIP-REQ-PRP-001) and the Phase 1 scope
decisions. A full SRS (ADIP-REQ-SRS-001) is planned; until it exists, this file is
the requirements item. CI ID: ADIP-REQ-SCP-001, registered in ADIP-DOC-CID-001.

## Stack
Flutter (farmer app), Next.js (worker portal), NestJS (backend), PostgreSQL,
existing crop assessment provider behind an adapter.

## Components
Authentication, crop reporting, AI assessment, expert review, in-app notification,
report management.

## Workflow
1. Farmer signs in and submits a crop photo and symptoms.
2. The case is saved before it is sent for AI assessment.
3. AI gives preliminary feedback, or the case is referred to a worker (unclear,
   unsupported, uncertain or failed result, or the farmer asks for review).
4. A worker in the farmer's woreda reviews the case and saves a reply.
5. A WorkerReplied event creates an in-app notification for the farmer.
6. The farmer opens the notification and sees the linked case.

## Access rules
Farmers see only their own cases and notifications. Workers see only cases from
their assigned woreda.

## Excluded
Payments, marketplace, outbreak telemetry, multilingual guidance, weather, lessons,
offline sync, push/SMS/email notifications, OTP.

## Data and accounts
Accounts are seeded (phone and password). Data is synthetic, public or anonymized.
