# Install Python packages behind a corporate proxy

A corporate network may restrict direct internet access. In that case, pip or uv may need to send package requests through an approved HTTP proxy, or use an internal Python package index provided by your organization. Ask your IT or platform team for the supported proxy or index URL, authentication method, certificate requirements, and permitted package sources. Do not guess these settings.

A **proxy** forwards network traffic between your computer and the internet. A **package index** (such as an internal Artifactory or Nexus repository) hosts or mirrors Python packages. They are different services, and your organization may require one or both.

## pip: pass a proxy for one command

Activate the project's virtual environment first, then use pip's `--proxy` option. Replace the example hostname and port with the values supplied by your organization:

```powershell
python -m pip install requests --proxy http://proxy.example.com:8080
```

Install packages from a requirements file the same way:

```powershell
python -m pip install -r requirements.txt --proxy http://proxy.example.com:8080
```

The proxy URL commonly uses the form `http://hostname:port`, even when the package site itself uses HTTPS. The client negotiates a secure connection to the destination through the proxy. Use the exact scheme and configuration given by your organization.

## Configure a proxy for the current PowerShell session

For multiple pip commands, set the standard proxy environment variables in the current terminal session:

```powershell
$env:HTTP_PROXY = "http://proxy.example.com:8080"
$env:HTTPS_PROXY = "http://proxy.example.com:8080"
python -m pip install requests
```

These variables apply to programs started from that PowerShell session. To remove them from the current session when you are done:

```powershell
Remove-Item Env:HTTP_PROXY -ErrorAction SilentlyContinue
Remove-Item Env:HTTPS_PROXY -ErrorAction SilentlyContinue
```

Avoid putting credentials in a command, script, shared configuration file, or source control. Command history and process environments may expose secrets. If authentication is required, use an organization-approved credential method or ask IT how to authenticate; do not assume that embedding a username and password in the URL is safe or supported.

## uv

uv recognizes the `HTTP_PROXY` and `HTTPS_PROXY` environment variables. Set them in PowerShell as above, then run the relevant uv command, for example:

```powershell
$env:HTTP_PROXY = "http://proxy.example.com:8080"
$env:HTTPS_PROXY = "http://proxy.example.com:8080"
uv add requests
```

For an existing environment managed with uv's pip interface, use `uv pip install requests`. If your organization provides an internal package index instead of (or in addition to) an outbound proxy, follow the [uv index configuration documentation](https://docs.astral.sh/uv/concepts/indexes/) and use the exact index URL and authentication setup supplied by your organization. Do not treat a proxy URL as an index URL.

## What firewalls and proxies can affect

- **Access may be restricted by destination.** A firewall or proxy may allow the package index but block a separate host that serves a package file. Downloads can therefore fail even when index lookup succeeds. Give IT the failing host and error details so they can confirm the approved route or mirror.
- **Authentication may be required.** Corporate proxies can use credentials, single sign-on, or device authentication. A browser being able to access a site does not guarantee pip or uv can authenticate to the proxy.
- **TLS inspection can affect certificate checks.** Some organizations inspect encrypted traffic and issue certificates from an internal certificate authority. If pip or uv reports a certificate verification error, request the organization-approved CA certificate setup from IT. Do not disable certificate verification or use options such as `--trusted-host` as a workaround; that weakens protection against tampered downloads.
- **Package policies may apply.** Internal indexes can restrict, scan, cache, or approve packages. Use the organization-designated index and follow its package review policy rather than bypassing it with a public index.
- **Builds may need more than a package download.** Packages distributed as source may need build tools or additional dependencies. Prefer compatible prebuilt wheels when available and follow organizational guidance for build requirements.

## Troubleshooting checklist

1. Confirm the exact proxy URL or package index URL, authentication method, and any CA certificate requirements with IT.
2. Check that the environment is active and that `python -m pip` targets the expected interpreter; see [Venv](Venv.md).
3. Note whether the error occurs during index lookup, package download, authentication, or certificate verification. Share the relevant host and sanitized error with IT.
4. Check whether your organization requires an internal package index rather than direct access to the public Python Package Index.
5. Do not paste credentials, authorization headers, or sensitive internal configuration into tickets or public logs.

For pip's proxy and index options, see the [pip install reference](https://pip.pypa.io/en/stable/cli/pip_install/). For certificate troubleshooting, see [pip HTTPS certificates](https://pip.pypa.io/en/stable/topics/https-certificates/).