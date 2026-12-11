# Changelog

All notable changes to the Data Element Explorer application
will be documented in this file.

## [1.0.0] - 2026-12-11

### Added

- Paginated data element list with 20 records per page.
- Search by name and filtering by value type, with
  a 300 ms debounce and automatic pagination reset.
- Data element details modal displaying nine metadata fields,
  with missing-field handling and stale-data prevention.
- Persistent notes using the DHIS2 Data Store, supporting
  creation, retrieval, editing and deletion.

### Quality and reliability

- TypeScript interfaces for API responses.
- Separation of queries, hooks, types and components.
- Automated tests for debouncing and application rendering.
- Loading, error and empty states.
- Note deletion confirmation and request-state protection.
- Success and error notifications.
- Internationalization support.
