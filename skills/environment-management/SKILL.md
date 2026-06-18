---
name: "environment-management"
description: "Manage .env files with encryption for secrets and multi-environment support"
---

# Environment Management Skill

Generate and manage .env files with AES-256-GCM encryption for secrets.

## Usage
- `generate_env_file(environment, variables)` — Create .env
- `generate_env_example(env_content)` — Create .env.example without secrets
- `validate_env(file_path, required_keys)` — Validate required keys
- `encrypt_secrets(file_path)` — Encrypt sensitive values
- `get_variable(file_path, key)` — Read decrypted value
- `update_variable(file_path, key, value)` — Update encrypted value

## Secret Patterns
Keys matching `*_PASSWORD`, `*_SECRET`, `*_API_KEY`, `*_TOKEN` are auto-encrypted.
