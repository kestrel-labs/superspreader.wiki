## Smoke test
### Description
bracelet is powered using programming pins.
### Acceptance Criteria
No more than <XXX> mA is consumed.
### Depends
- bracelet assembled  

## Firmware upload
### Description
`health_monitor.ino` binary uploads to bracelet.
### Acceptance Criteria
Upload completes
### Depends
- [Smoke test](#smoke-test)
