# Security policy

This repository holds the configuration of the ingress for the hosts at home
(Traefik). A weakness in it can expose every service behind it.

## Reporting a vulnerability

Please report privately, through GitHub: the repository's **Security** tab,
then **Report a vulnerability**. Do not open a public issue or pull request for
a security problem.

Useful details: the file and setting concerned, what an attacker can do, and
how to reproduce it against a stack started from this repository.

## Scope

- In scope: the compose files, Traefik configuration, overlays, examples and
  CI in this repository.
- Out of scope: vulnerabilities in Traefik or the socket proxy themselves;
  report those to their projects. Updates to them arrive here through
  Renovate.
