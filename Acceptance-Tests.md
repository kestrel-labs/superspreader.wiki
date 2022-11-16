## smoke test
bracelet is powered using programming pins.
### Acceptance Criteria
- No more than <XXX> mA is consumed.
### Depends
- bracelet assembled  

## firmware upload
`health_monitor.ino` binary uploads to bracelet.
### Acceptance Criteria
- Upload completes
### Depends
- [smoke test](#smoke-test)

## initial super healthy
Initially, the bracelet starts in a `SUPER_HEALTHY` state
to give the player some minor exposure resistance.
### Acceptance Criteria
- On start, the first state is `SUPER_HEALTHY`.
### Depends
- [firmware upload](#firmware-upload)

## super healthy to healthy reversion
From `SUPER_HEALTHY`, state should revert to `HEALTHY`.
### Acceptance Criteria
- After X number of sleep cycles, state should transition from
  `SUPER_HEALTHY` to `HEALTHY` and stay there (check for Y cycles).
### Depends
- [firmware upload](#firmware-upload)

## low health to healthy reversion
From low health, state should revert to `HEALTHY`.
### Acceptance Criteria
- After X number of sleep cycles, state should transition
  to `HEALTHY` and stay there (check for Y cycles).
### Depends
- [firmware upload](#firmware-upload)

## health reversion
```
Scenario: Uninfected/susceptible bracelet should revert to HEALTHY over time.
Given a state in the range of [SUPER_HEALTHY, INFECTED_ASYM)
      | state             |
      | SUPER_HEALTHY     | 
      | HEALTHY           |
      | INFECTED_ASYM - 1 |
When multiple sleep cycles
      | state             | cycles |
      | SUPER_HEALTHY     | 5      |
      | HEALTHY           | 0      |
      | INFECTED_ASYM - 1 | 20     |
Then the state should be HEALTHY for 10 cycles
```

## infection
```
Scenario: Exposure to an infectious source should lead to infection
Given a HEALTHY bracelet exposed to an infectious source
      | infectious source |
      | CAT               |
      | INFECTED_ASYM     |
      | INFECTED_SYM      |
      | INFECTED_SYM_LATE |
      | ZOMBIE            |
When exposed multiple times 
      | infectious source | times |
      | CAT               |  8    |
      | INFECTED_ASYM     | 14    |
      | INFECTED_SYM      | 14    |
      | INFECTED_SYM_LATE | 14    |
      | ZOMBIE            | 14    |
Then the bracelet should become INFECTED_ASYM
```