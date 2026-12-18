# Release Notes

## 3.5.6

### Security

Dependency ranges are what consumers install, so the minimum versions were raised above the known advisories. `yarn audit` on production dependencies goes from 41 findings to 3.

- **`@gqlify-legacy/server`**: removed `axios` and `bluebird`. Neither was imported anywhere in the source, but `axios@^0.18.0` pinned consumers to an 0.18.x release with about 30 open advisories.
- **`lodash`**: `^4.17.10` / `^4.17.11` → `^4.18.1` in both packages. The previous lockfile-only upgrade did not change what consumers resolve.
- **`mongodb`**: `^6.12.0` → `^6.22.0` (fixes the driver timeout issue that can expose other requests' replies, GHSA-77w5-j825-v4qm).
- **`flat`**: `^4.1.0` → `^5.0.2` (prototype pollution fix).
- **`moment-timezone`**: removed. It was only used as `moment().toDate()`, now `new Date()`.

### Still open

- `mongodb` driver advisories fixed only in driver 7 (GHSA-qmhq-mh7j-xr7c, SRV validation, needs `>= 7.8.0`; GHSA-c5cf-gf4q-92vj, OIDC, needs `>= 7.9.0`). Moving to driver 7 has to be coordinated with consumers.
- `uuid@3` through `graphql-tools@4`.

### Repository

- Added Dependabot configuration for npm and GitHub Actions.
- README now points to the `@gqlify-legacy/*` packages.

## 3.5.1

- Fixed CI: mocha now exits after tests complete (was hanging due to open MongoDB connections)

## 3.5.0

### Dependency upgrades

- **MongoDB driver**: `^3.5.11` → `^6.12.0`
- **TypeScript**: `^3.1.3` / `^4.3.5` → `^5.7.3` (all packages)
- **@types/node**: `9.4.6` → `^20.17.0`
- **tsconfig target**: `es6` → `es2020`

### Breaking changes (internal to MongoDB driver)

These changes affect only the internal implementation of `@gqlify-legacy/mongodb`. The public API of both `@gqlify-legacy/server` and `@gqlify-legacy/mongodb` remains unchanged.

- `MongoClient` connection: replaced deprecated `MongoClient.connect()` static method with `new MongoClient()` + `connect()`. Removed `useNewUrlParser` and `useUnifiedTopology` options (default in v4+).
- `ObjectID` replaced with `ObjectId` (lowercase d) — the old export was removed in driver v6.
- `FilterQuery<T>` replaced with `Filter<T>` — renamed in driver v4.
- `findOneAndUpdate` option `returnOriginal: false` replaced with `returnDocument: 'after'`.
- `findOneAndUpdate` return value: in v6 it returns the document directly instead of `{ value: document }`.

### Bug fixes

- **ManyToMany relations: missing context in `create()` and `delete()` calls** — `createAndAddIdForModelA`, `createAndAddIdForModelB`, `deleteAndRemoveIdFromModelA`, and `deleteAndRemoveIdFromModelB` in `manyToMany.ts` were not passing the `graphQlContext` to the underlying DataSource `create()` and `delete()` methods. This caused `Cannot read properties of undefined (reading 'user')` errors when creating or deleting related items through many-to-many relations with the MongoDB data source.

- **`MongodbDataSource.findOneByRelation` returned an array instead of a single object** — The `ToOneRelation` interface defines `findOneByRelation` as returning a single document. The `MemoryDataSource` correctly returned `first(data)`, but `MongodbDataSource` returned the raw array from `.toArray()`. This caused `Cannot return null for non-nullable field` errors when resolving bidirectional one-to-one relations from the non-owning side with MongoDB.

### CI

- Added GitHub Actions workflow (`ci.yml`) with MongoDB 7 service container.
- Runs build and all test suites (gqlify-mongodb integration tests + gqlify Memory/MongoDB tests).

### Tests

- Added 21 integration tests for `@gqlify-legacy/mongodb` covering: connection, CRUD, regex filters, ordering, one-to-one/one-to-many relations, many-to-many relations, activity logging, and map operations.
