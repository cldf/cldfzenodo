# Changes

## [3.3.4] - 2026-12-10

Support authorized requests by accepting the name of an environment variable holding a Zenodo
access token when instantiating an `Api` object.


## [3.3.0] - 2026-12-02

- Move to pyproject.toml-based setup.
- Store Zenodo metadata when downloading full deposits.


## [3.2.0] - 2026-11-11

- Drop py3.9 and py3.10 compat.


## [3.1.0] - 2026-10-19

- Support for uploading files for a Zenodo deposit.
- Check GitHub repos release before associating it with a Zenodo record.


## [3.0.0] - 2026-05-05

- Removed deprecated functionality.
- Removed dependency on `attrs`.


## [2.2.2] - 2026-03-25

Pinned dependencies which are about to get incompatible new major versions.
Last version of the 2.x series.


## [2.2.1] - 2026-01-13

- Adapt the default page size for API calls to the new limit for unauthenticated requests.
- Run test suite on py3.14.


## [2.2.0] - 2025-11-17

- Make all metadata from Zenodo available from a `Record` instance.
- Allow retrieval of a customized BibTeX record.


## [2.1.2] - 2024-10-15

- Fix to accomodate change in Zenodo's communities search API.
- Run tests on py 3.13.


## [2.1.1] - 2024-03-05

- Make `version_tag` argument to `from_concept_doi` optional, to make it more transparent
  that this is the method to call to get the latest version for a concept DOI.


## [2.1.0] - 2023-11-27

- Add Python 3.12 to supported versions.
- Added API method to retrieve release information from GitHub/Zenodo.


## [2.0.0] - 2023-10-20

Zenodo's upgrade from Oct. 13, 2023 brought a couple of breaking changes for the Zenodo API.
While it was possible to accomodate these changes in the implementation of `cldfzenodo`, while
keeping the **cldfzenodo** API as is, we took the opportunity to also add a streamlined API. This
only affects the `cldfzenodo` Python API, though - the commandline interface 
`cldfbench zenodo.download`, as well as the `DatasetResolver` functionality has not
changed. The old Python API is still available, though, but using it will trigger deprecation
warnings.

Deprecated functionality will be removed in v2.2.


### Other changes

- Dropped py3.7 compatibility.


## [1.1.0] - 2022-12-21

- Added support for retrieval of versioned datasets via concept DOI and version tag.
- Added support for downloading full deposits via CLI.


## [1.0.0] - 2022-11-22

First feature-complete release

