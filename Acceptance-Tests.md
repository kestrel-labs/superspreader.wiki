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

## zoonotic infection
Exposure to zoonotic source should lead to infection.
### Acceptance Criteria
- After X number of sleep cycles when exposed to zoonotic source,
  `HEALTHY` state should transition to `INFECTED_ASYM`

### Depends
- [firmware upload](#firmware-upload)

## human asymptomatic infection
Exposure to contagious human source should lead to infection.
### Acceptance Criteria
- After X number of sleep cycles when exposed to `INFECTED_ASYM` source,
  `HEALTHY` state should transition to `INFECTED_ASYM`

### Depends
- [firmware upload](#firmware-upload)

## human symptomatic infection
Exposure to contagious human source should lead to infection.
### Acceptance Criteria
- After X number of sleep cycles when exposed to `INFECTED_SYM` source,
  `HEALTHY` state should transition to `INFECTED_ASYM`

### Depends
- [firmware upload](#firmware-upload)

## human late infection
Exposure to contagious human source should lead to infection.
### Acceptance Criteria
- After X number of sleep cycles when exposed to `INFECTED_SYM_LATE` source,
  `HEALTHY` state should transition to `INFECTED_ASYM`

### Depends
- [firmware upload](#firmware-upload)

## zombie infection
Exposure to zombie source should lead to infection.
### Acceptance Criteria
- After X number of sleep cycles when exposed to `ZOMBIE` source,
  `HEALTHY` state should transition to `INFECTED_ASYM`

### Depends
- [firmware upload](#firmware-upload)
