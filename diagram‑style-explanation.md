                ┌───────────────────────┐
                │   External APIs        │
                │  (Air Quality, WHO,    │
                │   Translation, Meds)   │
                └───────────▲───────────┘
                            │
                            │
┌───────────────┐     ┌─────┴─────┐     ┌───────────────┐
│ Authentication │     │  Node.js  │     │   Controllers │
│   & Roles      │◄───►│  Express  │◄───►│ (Users,       │
│ (JWT, RBAC)    │     │   API     │     │  Doctors,     │
└───────────────┘     └─────▲─────┘     │  Donations…)  │
                            │            └───────────────┘
                            │
                     ┌──────┴──────┐
                     │   MySQL DB   │
                     │ (Users,      │
                     │ Appointments,│
                     │ Donations,   │
                     │ Medications…)│
                     └──────────────┘
