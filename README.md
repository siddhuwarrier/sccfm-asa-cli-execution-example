# SCC Firewall Manager ASA CLI Execution Example

A command-line tool to execute ASA CLI commands on devices managed by Cisco Security Cloud Control (SCC) Firewall Manager.

This illustrates how the SCC Firewall Manager SDK can be used to execute CLI commands.


## Prerequisites

- Python 3.12+
- An SCC Firewall Manager API token
- Device UIDs for the ASA devices you want to target

## Installation

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

```bash
./execute-asa-cli <device_uids> <api_token> <region> <cli>
```

### Arguments

| Argument | Description                                                                                   |
|----------|-----------------------------------------------------------------------------------------------|
| `device_uids` | Comma-separated list of device UIDs (e.g., `uid1,uid2,uid3`)                                  |
| `api_token` | Your SCC Firewall Manager API token                                                           |
| `region` | SCC Firewall Manager region: `int` (developers only), `apj`, `au`, `in`, `uae`, `us`, or `eu` |
| `cli` | Path to a file containing ASA CLI commands (one per line), or a single CLI command            |

### Examples

**Execute a single command on one device:**
```bash
./execute-asa-cli abc123 "your-api-token" us "show ver | grep Cisco Adaptive Security Appliance Software Version"
```

**Execute a single command on multiple devices:**
```bash
./execute-asa-cli abc123,def456,ghi789 "your-api-token" eu "show running-config"
```

**Execute commands from a file:**
```bash
./execute-asa-cli abc123 "your-api-token" us commands.txt
```

Where `commands.txt` contains:
```
show version
show running-config
show interface
```

## Finding Your Device UIDs

Device UIDs can be found in the SCC Firewall Manager UI or via the API.

## Obtaining an API Token

Generate an API token from the SCC Firewall Manager settings page in your tenant.
