<!--
SPDX-FileCopyrightText: 2024 The Chaste Authors
SPDX-License-Identifier: CC0-1.0
-->

# Security model

Chaste's goal is to accurately match the behaviour of package managers, whatever they do.
In their model, the loaded project, and its dependencies downloaded and verified for integrity
(if known), are considered trusted, since by design they are code downloaded to be executed.
However, behaviour inconsistent with the package manager may be a security issue.

# Reporting a security vulnerability

Please follow contact methods specified in security.txt: <https://liberda.nl/.well-known/security.txt>
