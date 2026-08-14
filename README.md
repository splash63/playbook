# Observability stack playbook: ClickHouse + Vector + LightHouse

Orchestrates three roles across three separate host groups:

| Group        | Role (from `requirements.yml`)                              | What it does                                              |
|---------------|-----------------------------------------------------------------|-----------------------------------------------------------|
| `clickhouse`  | `clickhouse` — [AlexeySetevoi/ansible-clickhouse](https://github.com/AlexeySetevoi/ansible-clickhouse) (external, pinned `1.13`) | Installs/configures ClickHouse server |
| `vector`      | `vector` — our own role, `ansible-role-vector`                  | Installs Vector from the official tarball, systemd service |
| `lighthouse`  | `lighthouse` — our own role, `ansible-role-lighthouse`          | Installs nginx + deploys the LightHouse static UI for ClickHouse |

## Repository layout

```
.
├── site.yml                # 3 plays, one per role/group
├── requirements.yml        # pulls in all three roles via ansible-galaxy
├── inventory/prod.yml      # clickhouse / vector / lighthouse host groups
├── group_vars/
│   ├── clickhouse/vars.yml # variables for the external clickhouse role
│   ├── vector/vars.yml     # variables for our vector role
│   └── lighthouse/vars.yml # variables for our lighthouse role
└── .ansible-lint           # excludes vendored roles/ from our own linting
```

`roles/` itself is **not** committed (see `.gitignore`) — it's populated by `ansible-galaxy` from
`requirements.yml` at install time, same as any other dependency directory.

## Combining roles with tasks

The `clickhouse` play uses `roles:` for the reusable install/configure logic, plus a `post_tasks:`
step that creates the `logs` database. That step is specific to *this* environment (Vector ships logs
into it, LightHouse browses it) — it isn't generic ClickHouse setup, so it doesn't belong inside the
reusable `clickhouse` role. This is the intended way to combine `roles:` (shared, versioned, reusable)
with `tasks:`/`pre_tasks:`/`post_tasks:` (environment-specific glue) in the same play.

## LightHouse's dependency on ClickHouse

LightHouse's UI talks to ClickHouse's HTTP API directly from the browser — it needs a reachable
ClickHouse endpoint, but that's a runtime/architectural dependency, not something Ansible's role
`dependencies:` (in `meta/main.yml`) can express, because ClickHouse and LightHouse live on **different
hosts** (different inventory groups) — role dependencies only ever run on the same host as the
depending role. Instead:

- the `clickhouse` play is ordered **before** the `lighthouse` play in `site.yml`, so ClickHouse is up
  before LightHouse comes online;
- point people opening LightHouse at your ClickHouse host explicitly, e.g.
  `http://<lighthouse-host>:8080/?user=default&host=http://<clickhouse-host>:8123`.

## Installing the roles

```bash
ansible-galaxy install -r requirements.yml -p roles/
```

(`requirements.yml` uses `git@github.com:...` SSH URLs — make sure your SSH key is set up with GitHub,
or switch to `https://github.com/...` URLs if you'd rather use HTTPS.)

## Setup

1. Edit `inventory/prod.yml` with your real hosts.
2. Adjust `group_vars/*/vars.yml` as needed:
   - `group_vars/clickhouse/vars.yml` — see the
     [ansible-clickhouse README](https://github.com/AlexeySetevoi/ansible-clickhouse) for the full
     variable reference (users, profiles, TLS, cluster config, etc.) — only `clickhouse_version` is
     set here by default.
   - `group_vars/vector/vars.yml` / `group_vars/lighthouse/vars.yml` — see each role's own README for
     its variables.

## Running

```bash
ansible-galaxy install -r requirements.yml -p roles/
ansible-lint site.yml
ansible-playbook site.yml -i inventory/prod.yml --check --diff
ansible-playbook site.yml -i inventory/prod.yml --diff
ansible-playbook site.yml -i inventory/prod.yml --diff   # again, to confirm idempotency
```

Limit to one group at a time the same way as before:

```bash
ansible-playbook site.yml -i inventory/prod.yml --limit clickhouse
ansible-playbook site.yml -i inventory/prod.yml --limit vector
ansible-playbook site.yml -i inventory/prod.yml --limit lighthouse
```
