# Planscape Database

## Overview
We use PostGIS, which roughly means Postgres + PostGIS extensions for map-related operations.  The DB is used for storing
user account information, user data (plans, scenarios), as well as layer data used for computation (e.g. per-stand averages
of RRK metrics).

### Configuration
Planscape expects a DB user named "planscape", and a database also named "planscape".  For convenience, the planscape DB user
may have superuser privileges.

We use Django to manage the DB schema, including userauth-related tables.

