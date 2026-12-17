# Callaghan Brothers' Circus ERD

This file records the relational design represented in the submitted ERD. The original diagram is retained separately in the project materials; this Mermaid version makes the structure readable directly on GitHub.

```mermaid
erDiagram
    VENUE ||--o{ BOOKING : has
    BOOKING ||--|{ SHOW : includes
    SHOW ||--o{ SHOW_ACT : has
    ACT ||--o{ SHOW_ACT : features
    ACT ||--o{ PERFORMER : has
    VENUE ||--o{ ATTRACTION : can_have
    ATTRACTION ||--o{ INCOME_COLLECTION : records
    BOOKING ||--o{ BOOKING_ATTRACTION : uses
    ATTRACTION ||--o{ BOOKING_ATTRACTION : assigned_to

    VENUE {
        int venue_numb PK
        string venue_name
        string venue_city
        string venue_state
        string venue_contact_person_first
        string venue_contact_person_last
        string venue_contact_phone
        boolean allows_midway
    }
    BOOKING {
        int booking_numb PK
        int venue_numb FK
        date start_date
        date end_date
        decimal fee
    }
    SHOW {
        int show_numb PK
        int booking_numb FK
        date show_date
        time show_time
        int full
        int reduced
    }
    ACT {
        int act_numb PK
        string act_name
        string act_description
        string status
        date date_started
    }
    SHOW_ACT {
        int show_numb PK, FK
        int act_numb PK, FK
    }
    PERFORMER {
        int performer_number PK
        int act_numb FK
        string performer_first_name
        string performer_last_name
        string performer_winter_phone
    }
    ATTRACTION {
        string attraction_name PK
        string attraction_description
    }
    INCOME_COLLECTION {
        string attraction_name PK, FK
        date collection_date PK
        decimal amount_collected
    }
    BOOKING_ATTRACTION {
        int booking_numb PK, FK
        string attraction_name PK, FK
    }
```

## Design notes

- `SHOW_ACT` is a composite-key junction table that resolves the many-to-many relationship between shows and acts.
- `INCOME_COLLECTION` uses the attraction and collection date together as its composite key, allowing daily collections to be recorded over time.
- `BOOKING_ATTRACTION` associates attractions with bookings.
- A performer belongs to one act, while an act can have multiple performers.

## Key concepts demonstrated

Entity-relationship modeling · Crow's-foot cardinality · Primary and foreign keys · Composite keys · Junction tables · Relational database design
