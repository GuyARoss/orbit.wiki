This document outlines the release template for orbit.

***
# Orbit Version [version_number]

## Sign-offs
Required sign-offs during the release of orbit.

### Testing
- [ ] `make test` has run and all tests pass successfully.
- [ ] `./scripts/build-times.py` has run, and no zero regressions have been found.
- [ ] zero issues with the [`release-bug`](https://github.com/GuyARoss/orbit/labels/bug%20in%20release) label are present. 

### Licensing
- [ ] `make license` has run successfully.

### Documentation
- [ ] the website has been updated with the latest API documentation.
- [ ] the website has been updated with the latest release version. 
- [ ] `./scripts/finalize-docs.py` has run successfully. 
- [ ] version command has been updated with the correct version no. 

### Source Control
- [ ] the changelog has been updated with the latest release.
- [ ] a new version tag has been pushed to the git tags. 