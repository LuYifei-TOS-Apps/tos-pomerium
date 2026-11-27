# Pomerium on TOS privacy policy

The NAS administrator operates Pomerium and controls network access, proxy routes, credentials, logs, and backups.

## Processing and storage

Pomerium processes proxied requests and responses and evaluates access policies against identity claims and sessions. It stores configuration, local secrets, and session records in the TOS app data directory mounted at `/data`. Session records can contain identity information and authentication tokens. Access and operational logs may include request paths, client addresses, and identity details.

## Sharing and external services

The sample gateway uses a local demo upstream. Protected routes use the configured authenticate service and identity provider, which process login and session information. Without custom authentication settings, protected routes use Pomerium's hosted authentication service. Administrator-configured routes pass traffic to their upstream destinations. The package disables Pomerium Core product analytics. Installation and updates can contact the TOS platform, GitHub Releases and Docker Hub to download the package and images.

## Retention and data requests

The NAS administrator manages session expiration, data storage, backups and access to configuration. Rotate shared secrets if exposed. To delete all local data, review the app data directory and TOS uninstall data choices. Use this repository's issue tracker for packaging issues and exclude account details, session data, keys and unredacted logs.

[Pomerium usage data settings](https://www.pomerium.com/docs/reference/usage-data)
