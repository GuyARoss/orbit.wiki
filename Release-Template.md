This document outlines the release template for orbit.

***
# Orbit Version [version_number]

## Sign-offs
Required sign-offs during the release of orbit.

### Testing
- [ ] `make test` has run and all tests pass successfully.
- [ ] `./scripts/build-times.py` has run, and no zero regressions have been found.

### Licensing
- [ ] `make license` has run successfully.

### Documentation
- [ ] the website has been updated with the latest API documentation.
- [ ] the website has been updated with the latest release version. 

### Source Control
- [ ] the changelog has been updated with the latest release.
- [ ] a new version tag has been pushed to the git tags. 