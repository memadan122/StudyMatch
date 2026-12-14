# Changelog

All notable changes to StudyMatch are recorded here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project uses [Semantic Versioning](https://semver.org/). Each version is also a tagged release on GitHub.

## [1.0.0] - 2026-12-04 (Sprint 4, week 12)

### Added
- Rate limiting on sign-in and message routes.
- Security headers with Helmet.
- Privacy notice on the sign-up page.
- Account deletion (all personal data removed within 24 hours).
- Composite database index on availability slots, after stress testing showed slow matching queries.

### Changed
- Colour contrast, focus outlines and screen reader labels, following the accessibility audit.

### Fixed
- 21 bugs from the student trial, including double bookings when two group members booked at the same moment.

## [0.5.0] - 2026-11-27 (Sprint 4, week 11)

### Added
- Session check-ins.
- Reminder emails the day before a session and in-app reminders an hour before.
- Report button and admin report queue.

### Changed
- Matching v2: shared free time is now weighted highest (it was study style in v1).
- The availability grid uses tap-to-select instead of drop-down menus.

### Fixed
- Chat not reconnecting after a phone went to sleep.

## [0.4.0] - 2026-11-20 (Sprint 3)

### Added
- Groups.
- Real-time group chat with Socket.IO.
- Session booking with suggested shared times.
- Calendar (.ics) export.
- Unit board.

### Changed
- Groups can now form with two members (feedback from the pitch).

## [0.3.0] - 2026-11-06 (Sprint 2)

### Added
- Matching service v1.
- Match suggestions with accept or decline.
- Private-until-accepted profile visibility.
- Seed data of 120 test students.

### Fixed
- Availability grid saving Sunday slots on the wrong day.

## [0.2.0] - 2026-10-23 (Sprint 1)

### Added
- Sign-up and sign-in with a university email code.
- Profile page with units, study style and goals.
- Availability grid.

### Changed
- Replaced the planned university single sign-on with email code sign-up, because IT access was not available in time.

## [0.1.0] - 2026-10-09 (Sprint 0)

### Added
- Repository set-up.
- React and Express starter projects.
- Prisma with PostgreSQL.
- GitHub Actions CI with lint and test steps.
- README.

[1.0.0]: https://github.com/memadan122/StudyMatch/compare/v0.5.0...v1.0.0
[0.5.0]: https://github.com/memadan122/StudyMatch/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/memadan122/StudyMatch/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/memadan122/StudyMatch/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/memadan122/StudyMatch/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/memadan122/StudyMatch/releases/tag/v0.1.0
