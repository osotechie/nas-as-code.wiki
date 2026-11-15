# Role: VTO Codec Guardian

The `owendemooy.vto-codec-guardian` role installs a scheduled check that keeps a Dahua VTO's main audio codec at the desired settings for two-way talk. It runs on the NAS and manages the VTO remotely through its HTTP API; it is not a container or a continuously running daemon.

## What It Does

1. Installs `cron`, `python3`, and `util-linux` using APT.
2. Copies the Python script to `/usr/local/sbin/vto-codec-guardian`, owned by root with mode `0755`.
3. When enabled, validates that the URL, credentials, and desired codec values are non-empty, then writes a root-owned JSON configuration with mode `0600`.
4. Adds a root crontab entry named `VTO Codec Guardian`, running every five minutes by default.
5. Uses `flock -n` with `/run/lock/vto-codec-guardian.lock` to prevent overlapping scheduled runs. If the lock is held, the new invocation does not wait.

The script uses Python's standard library and HTTP Digest authentication to call `/cgi-bin/configManager.cgi` on the configured VTO:

- Reads the encoding configuration with `action=getConfig&name=Encode`.
- Compares `Encode[0].MainFormat[0].Audio.Compression` and `Encode[0].MainFormat[0].Audio.Frequency` against the desired values.
- If both match, exits without writing or logging a routine success.
- If either differs, sends `action=setConfig` with **only the changed fields**, requires an `OK` response, then reads the configuration again to verify the repair.
- Reports an error if reading, writing, or verification fails.

It does not change substream (`ExtraFormat`) audio, video settings, or other encoding fields. It restores the configured values; it does not determine why they changed or test an actual two-way audio call.

## Configuration

These are role defaults, overridable through inventory group or host variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `vto_codec_guardian_enabled` | `false` | Install the configuration and create the scheduled check when true; remove the scheduled check when false |
| `vto_codec_guardian_base_url` | `http://127.0.0.1` | VTO base URL, including `http://` or `https://`; replace the loopback default with the reachable device address |
| `vto_codec_guardian_username` | `""` | VTO account with permission to read and update encoding configuration |
| `vto_codec_guardian_password` | `""` | VTO account password; supply through the existing secret-injection mechanism |
| `vto_codec_guardian_timeout_seconds` | `10` | Timeout passed to each HTTP request, not a deadline for the whole run |
| `vto_codec_guardian_desired_compression` | `G.711A` | Required main audio compression value |
| `vto_codec_guardian_desired_frequency` | `"8000"` | Required main audio sampling frequency |
| `vto_codec_guardian_schedule_minute` | `"*/5"` | Cron minute expression; the other time fields use Ansible's wildcard defaults |
| `vto_codec_guardian_script_path` | `/usr/local/sbin/vto-codec-guardian` | Installed executable path |
| `vto_codec_guardian_config_path` | `/etc/vto-codec-guardian.json` | Root-only JSON configuration path |

The NAS needs network access to the VTO and a running cron service. The role installs the cron package but does not explicitly start or enable its service.

### Enabling the Role

First, add a role import under `tasks` in the provisioning playbook. To follow the existing `functions` pattern:

```yaml
- name: Roles - Ensure VTO Codec Guardian Role has been provisioned.
  ansible.builtin.import_role:
    name: owendemooy.vto-codec-guardian
  when: '"vto-codec-guardian" in functions'
```

Then append `vto-codec-guardian` to the target environment's **existing** `functions` list and configure its variables, for example:

```yaml
vto_codec_guardian_enabled: true
vto_codec_guardian_base_url: http://vto.example
vto_codec_guardian_username: "#{VTO_USERNAME}#"
vto_codec_guardian_password: "#{VTO_PASSWORD}#"
```

The example tokens must have corresponding secrets available to the workflow's replacement step before provisioning. They are illustrative names, not secrets already configured by this role. See [Secrets & Credentials](Secrets-&-Credentials).

Provisioning installs the script and schedule; it does **not** immediately execute a codec check. Wait for cron or run a manual check below.

### Disabling the Scheduled Check

Keep the role included and set `vto_codec_guardian_enabled: false`, then provision again. This removes its root crontab entry.

Disabling does **not** uninstall packages or the script, delete the existing JSON configuration and credentials, or revert codec changes already made on the VTO. Simply removing the role from the playbook or `functions` list does not execute its cleanup tasks and therefore leaves an existing schedule in place.

## Manual Checks and Repair

Run these commands on the NAS after enabling and provisioning the role. Substitute paths if the defaults were overridden.

Read the current state without changing the VTO:

```bash
sudo /usr/local/sbin/vto-codec-guardian \
  --config /etc/vto-codec-guardian.json --check-only
```

Example output:

```text
compression=G.711A frequency=8000 compliant=true
```

Check and repair drift, using the same lock as the scheduled job:

```bash
sudo /usr/bin/flock -n /run/lock/vto-codec-guardian.lock \
  /usr/local/sbin/vto-codec-guardian \
  --config /etc/vto-codec-guardian.json
```

| Script exit code | Meaning |
|------------------|---------|
| `0` | Already compliant, or successfully repaired and verified |
| `1` | Check failed, for example because of invalid configuration, authentication, connectivity, or failed verification |
| `2` | `--check-only` found drift; no repair attempted |

The `flock` wrapper can also exit non-zero if another invocation holds the lock.

## Logs and Troubleshooting

The script sends events through `/usr/bin/logger` using the tag `vto-codec-guardian`:

- **Warning:** A drifted codec was repaired and verified.
- **Error:** A check or repair failed; the error is also written to stderr.
- **No routine log:** The codec was already compliant.

On a system with journald, inspect recent events with:

```bash
sudo journalctl -t vto-codec-guardian --since "1 hour ago"
sudo crontab -l
sudo systemctl status cron
```

For connection or authentication errors, check the device URL, network reachability, and account permissions. A response missing the required main audio values means the script cannot interpret that device's response. A repair verification error means the subsequent read did not match the desired codec values.

Credentials are stored in the root-only configuration rather than command-line arguments, and Ansible's validation and configuration-template tasks use `no_log: true`. HTTP Digest authentication does not encrypt HTTP traffic; use HTTPS where supported, or a suitably trusted management network. Do not copy the JSON configuration into logs or support requests.

## Related Pages

- [Ansible Structure](Ansible-Structure) - role layout and conditional imports
- [Provisioning Pipeline](Provisioning-Pipeline) - how provisioning runs
- [Secrets & Credentials](Secrets-&-Credentials) - secret injection
