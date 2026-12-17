# Callaghan Brothers Circus Database Design

A relational database design project for circus venues, bookings, shows, acts, performers, and midway attractions.

## Project overview

This project translates a case study into a relational model covering venue bookings, shows within bookings, acts within shows, performers assigned to acts, and attraction income over time.

## Project files

- [Entity-relationship diagram](ERD.md) – Mermaid ERD showing entities, keys, and relationships.

## Main entities

Venue · Booking · Show · Act · Show_Act · Performer · Attraction · Income_Collection · Booking_Attraction

## Design highlights

- One venue can have multiple bookings.
- A booking includes one or more shows.
- Shows and acts have a many-to-many relationship resolved through the composite-key `Show_Act` table.
- An act can have multiple performers; each performer belongs to one act.
- Daily attraction income is recorded by attraction and collection date.
- `Booking_Attraction` associates attractions with bookings.

## Skills demonstrated

Relational database design · ER diagrams · Crow's-foot notation · Primary and foreign keys · Composite keys · Junction tables
