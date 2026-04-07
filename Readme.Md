# Fitness Influencer Coaching Platform ER Design

## Overview
This ER model describes an fitness influencer coaching ecosystem for trainers and influencers who manage multiple clients online. It supports client onboarding, plan sales, subscription management, consultation scheduling, progress tracking, and regular check-ins.

## Core Entities
- `User` - core account record for both clients and trainers.
- `TrainerProfile` - trainer-specific details, certifications, specialties, and bio.
- `ClientProfile` - client-specific goals, preferences, health metrics, and onboarding details.
- `ProgramPlan` - a coaching program or product offering that includes workout guidance, diet guidance, duration, and price.
- `Subscription` - links a client to a `ProgramPlan` with purchase details, start/end dates, status, and assigned trainer.
- `Session` - booked consultations or live coaching sessions between a trainer and a client.
- `CheckIn` - scheduled or ad hoc client progress submissions separate from sessions.
- `ProgressRecord` - historical tracking of weight, body measurements, metrics, and summary notes.
- `Payment` - payment and billing records for subscriptions, consultations, or stand-alone coaching services.
- `TrainerNote` - optional trainer feedback, session notes, or coaching guidance linked to client activity.

## Relationships and Cardinality
- One `Trainer` can coach many `Clients`.
- One `Client` can subscribe to many `ProgramPlans` over time through `Subscription`.
- One `ProgramPlan` can be subscribed to by many clients.
- `Session` and `CheckIn` are separate entities to distinguish scheduled consultations from progress updates.
- `ProgressRecord` is stored separately from the `User` and `ClientProfile` records for clean longitudinal tracking.
- `Payment` links a client to the related `Subscription` or `Session`.
- `TrainerNote` is stored independently so coach feedback can attach to subscriptions, sessions, or check-ins.

## Design Notes
- The model supports clients who join only for consultation, clients on long-term coaching plans, and clients who receive only workout or diet guidance.
- Diet and workout guidance are captured abstractly within `ProgramPlan`, avoiding unnecessary complexity in the core ER model.
- The platform supports many clients on the same program and multiple trainers managing different client sets.
- Subscription lifecycle details such as purchase date, start date, end date, and status are stored in `Subscription`.
- Progress tracking includes check-ins, periodic measurements, and trainer notes without mixing those details into user accounts.

## Primary Keys / Foreign Keys
- `User.user_id` - PK for all users.
- `TrainerProfile.trainer_id` - PK, FK to `User.user_id`.
- `ClientProfile.client_id` - PK, FK to `User.user_id`.
- `ProgramPlan.plan_id` - PK.
- `Subscription.subscription_id` - PK, FK to `ClientProfile.client_id`, `ProgramPlan.plan_id`, and `TrainerProfile.trainer_id`.
- `Session.session_id` - PK, FK to `ClientProfile.client_id` and `TrainerProfile.trainer_id`.
- `CheckIn.checkin_id` - PK, FK to `ClientProfile.client_id`.
- `ProgressRecord.record_id` - PK, FK to `ClientProfile.client_id`.
- `Payment.payment_id` - PK, FK to `ClientProfile.client_id`, and to `Subscription.subscription_id` or `Session.session_id`.
- `TrainerNote.note_id` - PK, FK to `TrainerProfile.trainer_id`, and optionally to `Subscription.subscription_id`, `Session.session_id`, or `CheckIn.checkin_id`.

## Goal
Use this ER design as the basis for an ER diagram that supports online coaching workflows, client onboarding, plan subscriptions, consultation scheduling, progress tracking, and payment records.
