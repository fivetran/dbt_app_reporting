# dbt_app_reporting v1.5.0

[PR #44](https://github.com/fivetran/dbt_app_reporting/pull/44) includes the following updates:

## Schema/Data Change
**1 total change • 0 possible breaking changes**

| Data Model(s) | Change type | Old | New | Notes |
| ------------- | ----------- | --- | --- | ----- |
| app_reporting__app_version_report<br>app_reporting__country_report<br>app_reporting__device_report<br>app_reporting__os_version_report<br>app_reporting__overview_report<br>app_reporting__traffic_source_report | New field/model |  | inferred_app_name | Adds `inferred_app_name` so you can filter Apple App Store and Google Play apps by a shared name. For Google Play, it's the text after the final period in `package_name`. For Apple App Store, it matches `app_name`. `app_name` is unchanged. |

## Dependency Updates
- Bumps `fivetran/google_play` from >=1.4.0,<1.5.0 to >=1.5.0,<1.6.0 — Required for the new `inferred_app_name` column.

# dbt_app_reporting v1.4.0

[PR #43](https://github.com/fivetran/dbt_app_reporting/pull/43) includes the following updates:

## Feature Update
- **Breaking change**: Raises the minimum dbt version to 1.10.0.
- Adds `dbt_utils.unique_combination_of_columns` tests to staging and end models. If a test fails, please [open an issue](https://github.com/fivetran/dbt_app_reporting/issues/new/choose).

## Dependency Updates
- Bumps `fivetran/google_play` from [">=1.3.0", "<1.4.0"] to [">=1.4.0", "<1.5.0"] — Adds support for the latest upstream release.
- Bumps `fivetran/apple_store` from [">=1.3.0", "<1.4.0"] to [">=1.4.0", "<1.5.0"] — Adds support for the latest upstream release.

# dbt_app_reporting v1.3.2

[PR #40](https://github.com/fivetran/dbt_app_reporting/pull/40) includes the following updates:

## Feature Updates
- Adds DuckDB as a supported destination.

# dbt_app_reporting v1.3.1

[PR #39](https://github.com/fivetran/dbt_app_reporting/pull/39) includes the following updates:

## Feature Updates
- Updates Quickstart to surface the connector-level models that App Reporting does not already build, so you can enable them directly from Quickstart:
  - [`apple_store__subscription_report`](https://fivetran.github.io/dbt_app_reporting/#!/model/model.apple_store.apple_store__subscription_report)
  - [`google_play__finance_report`](https://fivetran.github.io/dbt_app_reporting/#!/model/model.google_play.google_play__finance_report)
- Adds support for configuring individual `apple_store` and `google_play` package-level variables (e.g. `apple_store__subscription_events`) directly from Quickstart.

## Under the Hood
- Adds system-only table variables for non-essential connector source tables (`app_crash_daily` for Apple Store, `stats_store_performance_traffic_source` for Google Play) so a missing optional source no longer blocks downstream Quickstart models.

# dbt_app_reporting v1.3.0

[PR #37](https://github.com/fivetran/dbt_app_reporting/pull/37) includes the following updates:

## Schema/Data Changes (--full-refresh required after upgrading)
**1 total change • 1 possible breaking change**

| Data Model(s) | Change type | Old | New | Notes |
| ------------- | ----------- | --- | --- | ----- |
| All models | `source_relation` column (when not using the union connections of the same type feature) | Empty string (`''`) | `<database>.<schema>` |  |

## Feature Updates
- Introduces the new (recommended) `{connector_name}_sources` variables for more robust union data configuration. The old `{connector_name}_union_schemas` and `{connector_name}_union_databases` variables will still be supported. See the [README](https://github.com/fivetran/dbt_app_reporting/tree/main#define-database-and-schema-variables) for specific details.

## Upstream Dependency Changes
- Increases the required Google Play package to version [1.3.0](https://github.com/fivetran/dbt_google_play/releases/tag/v1.3.0)
- Increases the required Apple Store package to version [1.3.0](https://github.com/fivetran/dbt_apple_store/releases/tag/v1.3.0)

# dbt_app_reporting v1.2.0

[PR #33](https://github.com/fivetran/dbt_app_reporting/pull/33) includes the following updates:

## Documentation
- Updates README with standardized Fivetran formatting

## Upstream Dependency Changes
- Increases the required Google Play package to version [1.2.0](https://github.com/fivetran/dbt_google_play/releases/tag/v1.2.0)
- Increases the required Apple Store package to version [1.2.0](https://github.com/fivetran/dbt_apple_store/releases/tag/v1.2.0)

# dbt_app_reporting v1.1.0
[PR #32](https://github.com/fivetran/dbt_app_reporting/pull/32) includes the following updates:

## Features
- Increases the required dbt version upper limit to v3.0.0.

# dbt_app_reporting v1.0.0
[PR #31](https://github.com/fivetran/dbt_app_reporting/pull/31) includes the following updates:

## Upstream Breaking Changes

### Source Package Consolidation (Google Play & Apple Store)
- Removed the dependency on the `fivetran/google_play_source` package in `fivetran/dbt_google_play`, and the `fivetran/apple_store_source` package in `fivetran/dbt_apple_store`. See the v1.0.0 release notes of both `dbt_apple_store` ([link](https://github.com/fivetran/dbt_apple_store/releases/tag/v1.0.0)) and `dbt_google_play` ([link](https://github.com/fivetran/dbt_google_play/releases/tag/v1.0.0)) for more details.

### dbt Fusion Compatibility Updates
- Updated package to maintain compatibility with dbt-core versions both before and after v1.10.6, which introduced a breaking change to multi-argument test syntax (e.g., `unique_combination_of_columns`).
- Temporarily removed unsupported tests to avoid errors and ensure smoother upgrades across different dbt-core versions. These tests will be reintroduced once a safe migration path is available.
  - Removed all `dbt_utils.unique_combination_of_columns` tests.

### Under the Hood
- Updated conditions in `.github/workflows/auto-release.yml`.
- Added `.github/workflows/generate-docs.yml`.

# dbt_app_reporting v0.6.0

[PR #28](https://github.com/fivetran/dbt_app_reporting/pull/28) includes the following updates:

## Breaking Change for dbt Core < 1.9.6
> *Note: This is not relevant to Fivetran Quickstart users.*

Migrated `freshness` from a top-level source property to a source `config` in alignment with [recent updates](https://github.com/dbt-labs/dbt-core/issues/11506) from dbt Core ([Google Play Source v0.5.0](https://github.com/fivetran/dbt_google_play_source/releases/tag/v0.5.0) and [Apple App Store Source v0.6.0](https://github.com/fivetran/dbt_apple_store_source/releases/tag/v0.6.0)). This will resolve the following deprecation warning that users running dbt >= 1.9.6 may have received:

```
[WARNING]: Deprecated functionality
Found `freshness` as a top-level property of `google_play` and `apple_store` in file
`models/src_google_play.yml` and `models/src_apple_store.yml`. The `freshness` top-level property should be moved
into the `config` of `google_play` and `apple_store`.
```

**IMPORTANT:** Users running dbt Core < 1.9.6 will not be able to utilize freshness tests in this release or any subsequent releases, as older versions of dbt will not recognize freshness as a source `config` and therefore not run the tests.

If you are using dbt Core < 1.9.6 and want to continue running Google Play and Apple App Store freshness tests, please elect **one** of the following options:
  1. (Recommended) Upgrade to dbt Core >= 1.9.6
  2. Do not upgrade your installed version of the `app_reporting` package. Pin your dependency on v0.5.0 in your `packages.yml` file.
  3. Utilize a dbt [override](https://docs.getdbt.com/reference/resource-properties/overrides) to overwrite the package's `google_play` source and `apple_store` source and apply freshness via the previous release top-level property route. This will require you to copy and paste the entirety of the previous release `src_google_play.yml` and `src_apple_store.yml` files and add an `overrides: google_play_source` and`overrides: apple_store_source` property, respectively.

## Under the Hood
- Updates to ensure integration tests use latest version of dbt.

# dbt_app_reporting v0.5.0

## Breaking Changes: dbt_apple_store v0.5.0 
- This package has been updated to align with upstream schema changes introduced in version v0.5.0 of the `dbt_apple_store` package. For more information on the breaking changes, refer to the `dbt_apple_store` [release notes](https://github.com/fivetran/dbt_apple_store/releases/tag/v0.5.0).

## Documentation
- Added Quickstart model counts to README. ([#26](https://github.com/fivetran/dbt_app_reporting/pull/26))
- Corrected references to connectors and connections in the README. ([#26](https://github.com/fivetran/dbt_app_reporting/pull/26)) 

## Under the Hood
- Addition of a section tag within the README so the model descriptions may be accessible within the Fivetran UI for Quickstart.

# dbt_app_reporting v0.4.0
[PR #21](https://github.com/fivetran/dbt_app_reporting/pull/21) includes the following updates:

## 🚨 Breaking hanges 🚨
- Identifier variables for the following packages have been updated for consistency with the source name and compatibility with the union schema feature. See the package's changelog for a full list of changes.
  - [dbt_apple_store](https://github.com/fivetran/dbt_linkedin/blob/main/CHANGELOG.md#dbt_apple_store-v040)
  - [dbt_google_play](https://github.com/fivetran/dbt_microsoft_ads/blob/main/CHANGELOG.md#dbt_google_play-v040)

## Feature update 🎉
- Unioning capability! This adds the ability to union source data from multiple app_reporting connectors. Refer to the [README](https://github.com/fivetran/dbt_app_reporting/blob/main/README.md#union-multiple-connectors) for more details.
- Added a `source_relation` column in each upstream model for tracking the source of each record.
  - The `source_relation` column is also persisted from the upstream models to the end models.

## Under the hood
- Included auto-releaser GitHub Actions workflow to automate future releases.

# dbt_app_reporting v0.3.2
## Bug Fixes
[PR #19](https://github.com/fivetran/dbt_app_reporting/pull/19) includes the following update:
- Shortened the field description for `source_type` in the upstream [dbt_apple_store source](https://github.com/fivetran/dbt_apple_store_source) package. This was causing an error if the persist docs config was enabled because the description size exceeded warehouse constraints.

# dbt_app_reporting v0.3.1
## Bug Fixes
[PR #16](https://github.com/fivetran/dbt_app_reporting/pull/16) includes the following bug fix.
- Included the `country_long` field in the unique combination of columns test for the `app_reporting__country_report`. It has been identified that Apple will sometimes provide records with different `country_long` names; however, they will be the same `country_short`. This is due to some countries having multiple `country_long` spelling variations. 

# dbt_app_reporting v0.3.0

## Bug Fixes:
[PR #14](https://github.com/fivetran/dbt_app_reporting/pull/14) includes the following changes:
- This version of the transform package points to breaking changes in the upstream [Google Play](https://github.com/fivetran/dbt_google_play_source/blob/main/CHANGELOG.md) and [Apple Store](https://github.com/fivetran/dbt_apple_store_source/blob/main/CHANGELOG.md) source packages in which the [country code](https://github.com/fivetran/dbt_apple_store_source/blob/main/seeds/apple_store_country_codes.csv) mapping tables were updated to align with Apple's [format and inclusion list](https://developer.apple.com/help/app-store-connect/reference/app-store-localizations/) of country names.
  - This is a 🚨**breaking change**🚨 as you will need to re-seed (`dbt seed --full-refresh`) the `google_play__country_codes` [file](https://github.com/fivetran/dbt_google_play_source/blob/main/seeds/google_play__country_codes.csv) and `apple_store_country_codes` [file](https://github.com/fivetran/dbt_apple_store_source/blob/main/seeds/apple_store_country_codes.csv) again.

## Under the Hood:
[PR #13](https://github.com/fivetran/dbt_app_reporting/pull/13) includes the following changes:
- Incorporated the new `fivetran_utils.drop_schemas_automation` macro into the end of each Buildkite integration test job.
- Updated the pull request [templates](/.github).

# dbt_app_reporting v0.2.0

## 🚨 Breaking Changes 🚨:
[PR #12](https://github.com/fivetran/dbt_app_reporting/pull/12) includes the following breaking changes:
- Dispatch update for dbt-utils to dbt-core cross-db macros migration. Specifically `{{ dbt_utils.<macro> }}` have been updated to `{{ dbt.<macro> }}` for the below macros:
    - `any_value`
    - `bool_or`
    - `cast_bool_to_text`
    - `concat`
    - `date_trunc`
    - `dateadd`
    - `datediff`
    - `escape_single_quotes`
    - `except`
    - `hash`
    - `intersect`
    - `last_day`
    - `length`
    - `listagg`
    - `position`
    - `replace`
    - `right`
    - `safe_cast`
    - `split_part`
    - `string_literal`
    - `type_bigint`
    - `type_float`
    - `type_int`
    - `type_numeric`
    - `type_string`
    - `type_timestamp`
    - `array_append`
    - `array_concat`
    - `array_construct`
- For `current_timestamp` and `current_timestamp_in_utc` macros, the dispatch AND the macro names have been updated to the below, respectively:
    - `dbt.current_timestamp_backcompat`
    - `dbt.current_timestamp_in_utc_backcompat`
- `packages.yml` has been updated to reflect new default `fivetran/fivetran_utils` version, previously `[">=0.3.0", "<0.4.0"]` now `[">=0.4.0", "<0.5.0"]`.
# dbt_app_reporting v0.1.1-v0.1.2

## Updates
- `README` update to remove release badge as they are confusing in the current state of package/downstream tooling.

# dbt_app_reporting v0.1.0

## Initial Release
This is the initial release of this package. 

__What does this dbt package do?__
- Standardizes schemas from various app platform connectors and creates reporting models for all activity aggregated to the device, country, OS version, app version and traffic source
- Currently supports the following Fivetran app platform connectors:
    - [Apple App Store](https://github.com/fivetran/dbt_apple_store)
    - [Google Play](https://github.com/fivetran/dbt_google_play)
- Generates a comprehensive data dictionary of your source and modeled App Reporting data via the [dbt docs site](https://fivetran.github.io/dbt_app_reporting/)

__References__
- [lukes/ISO-3166-Countries-with-Regional-Codes](https://github.com/lukes/ISO-3166-Countries-with-Regional-Codes) for the foundation of our `country_codes` mapping table

For more information refer to the [README](/README.md).
