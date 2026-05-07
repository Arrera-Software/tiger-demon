# Tiger Demon - Python Object

A Python utility class for checking application updates against a remote version repository.

## Overview

`tiger_demon` is a lightweight class that helps you manage version control and update checking for your applications. It automatically detects internet connectivity, fetches the latest version information from a remote repository, and compares it with your local version.

## Features

- **Internet Connectivity Detection**: Automatically checks if the system has internet access
- **Remote Version Fetching**: Retrieves version information from a GitHub-hosted repository
- **Update Checking**: Compares local version with online version to detect available updates
- **Development Mode**: Supports "dev" version mode to bypass update checks

## Installation

1. Ensure you have the `requests` library installed:
```bash
pip install requests
```

2. Import the class into your project:
```python
from tiger_demon import tiger_demon
```

## Usage

### Basic Example

```python
from tiger_demon import tiger_demon

# Create an instance with your application name and version
demon = tiger_demon(name="MyApp", version="1.0.0")
```

### Checking for Updates

```python
# Check if an update is available
if demon.checkUpdate():
    print("An update is available!")
    print(f"Current version: {demon.get_local_version()}")
    print(f"Latest version: {demon.get_online_version()}")
else:
    print("You are running the latest version")
```

### Getting Version Information

```python
# Get the local version
local_version = demon.get_local_version()

# Get the online version (from repository)
online_version = demon.get_online_version()

# Check internet connectivity
has_internet = demon.getInternet()
```

## Constructor Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | `str` | The name of your application as registered in the remote repository |
| `version` | `str` | Your local application version (use "dev" to disable update checks) |

## Methods

### `checkUpdate() -> bool`
Checks if an update is available for your application.

**Returns:**
- `True` if an update is available
- `False` if you're on the latest version or if the check cannot be performed

**Note:** Returns `False` for development versions (version="dev")

### `get_local_version() -> str`
Returns the local application version specified during initialization.

### `get_online_version() -> str`
Returns the latest version available in the remote repository. Empty string if not yet loaded.

### `getInternet() -> bool`
Returns the internet connectivity status.

**Returns:**
- `True` if internet connection is available
- `False` if offline

## Remote Repository Structure

The class expects the remote repository to contain a JSON file with the following structure:

```json
{
  "application": [
    {
      "name": "MyApp",
      "version": "1.0.5"
    }
  ],
  "assistants": []
}
```

The repository URL is:
```
https://raw.githubusercontent.com/Arrera-Software/distribution/refs/heads/main/index.json
```

## Example: Complete Update Check Flow

```python
from tiger_demon import tiger_demon

# Initialize the demon
demon = tiger_demon(name="MyApp", version="1.0.0")

# Check internet status
if not demon.getInternet():
    print("No internet connection available")
    exit()

# Check if update is needed
if demon.checkUpdate():
    print(f"Update available: {demon.get_local_version()} -> {demon.get_online_version()}")
    # Perform update logic here
else:
    print("Application is up to date")
```

## Notes

- The class automatically checks internet connectivity on initialization
- If internet is unavailable, `load_version()` will return `False` and update checks will be disabled
- Development versions (version="dev") always return `False` for update checks
- The online version is fetched asynchronously during initialization via the `load_version()` method
