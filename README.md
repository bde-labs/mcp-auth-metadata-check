# MCP authorization metadata check

Spot issuer and resource identity mismatches in saved MCP OAuth discovery documents before a client trusts them.

[![Checks](https://github.com/bde-labs/mcp-auth-metadata-check/actions/workflows/checks.yml/badge.svg)](https://github.com/bde-labs/mcp-auth-metadata-check/actions/workflows/checks.yml) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue) ![Zero Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![MIT License](https://img.shields.io/badge/license-MIT-green)

## Quickstart

```sh
# Run once without installing
uvx --from git+https://github.com/bde-labs/mcp-auth-metadata-check mcp-auth-metadata-check bundle.json

# Or install the command
pipx install git+https://github.com/bde-labs/mcp-auth-metadata-check

# Or run from a clone
git clone https://github.com/bde-labs/mcp-auth-metadata-check.git && cd mcp-auth-metadata-check
python3 -B -m mcp_auth_metadata_check samples/clean.json
bash check    # unit tests plus the sample runs
```

A clean sample (exit 0):

```console
$ python3 -B -m mcp_auth_metadata_check samples/clean.json
no findings
```

A sample with findings (exit 1):

```console
$ python3 -B -m mcp_auth_metadata_check samples/resource-mismatch.json
resource-mismatch: protected_resource.document.resource is missing or is not identical to mcp_server_url (RFC 9728 section 3.3)
```

## Details

This offline tool checks saved OAuth discovery documents for four identity problems. Run it from this project directory:

```sh
python3 -B -m mcp_auth_metadata_check samples/clean.json
python3 -B -m mcp_auth_metadata_check - < samples/clean.json
bash check
```

It checks saved documents, not a live sign-in. It does not fetch anything, follow redirects, validate tokens, or check DNS. A clean result does not mean a server is trustworthy. Comparisons are exact. `fetched_from` is accepted but not used. Duplicate JSON keys keep the last value.

The RFC 9728, RFC 8414, RFC 9207 and MCP specification citations and SDK advisory IDs GHSA-qx49-fqc8-xw99, GHSA-6qxp-vccf-f47h, GHSA-33f5-2c5q-wgwj, GHSA-c9xm-49cp-xcr9, and GHSA-5p52-q7pq-9fq2 come from the factory research notes and were not re-fetched.

Output lists findings in check order. Exit status is 0 for no findings, 1 for findings, and 2 for an input error. Input is limited to 1 MiB.

## Contributing

Bug reports and false-positive or false-negative cases are welcome. Open an issue at https://github.com/bde-labs/mcp-auth-metadata-check/issues. For questions and ideas, use https://github.com/bde-labs/mcp-auth-metadata-check/discussions. Please use synthetic samples only.
