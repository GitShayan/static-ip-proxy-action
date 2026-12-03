# Static IP Proxy Check

A GitHub Action for jobs that call an API, database or partner server that only accepts allowlisted IPs.
GitHub-hosted runners change IP on every run, so you send those calls through a proxy with a fixed IP. This
action:

1. checks the outbound IP through your proxy (HTTPS, HTTP or SOCKS5),
2. fails the job early if it is not the IP your allowlist expects, before any allowlisted call is made,
3. sets `HTTPS_PROXY`, `HTTP_PROXY`, `ALL_PROXY` and `NO_PROXY` for the following steps, so curl, git, pip,
   Python `requests` and most CLIs use the static IP without extra code.

It works on Linux, Windows and macOS runners and with any proxy you control.

## Usage

Add a repository secret `PROXY_URL` (Settings → Secrets and variables → Actions), for example
`https://USER:PASS@203.0.113.42:443`.

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5

      - name: Use the static IP for the next steps
        id: proxy
        uses: GitShayan/static-ip-proxy-action@v1
        with:
          proxy-url: ${{ secrets.PROXY_URL }}
          expected-ip: 203.0.113.42   # optional: fail if the outbound IP is different

      - name: Call the allowlisted API (goes through the proxy)
        run: curl --fail https://api.example.com/v1/health

      - run: echo "Outbound IP was ${{ steps.proxy.outputs.ip }}"
```

Only the steps after this action use the proxy, and only in the same job. To check the IP without changing
later steps, set `export-env: 'false'`.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `proxy-url` | yes | | Proxy URL from a secret: `https://`, `http://`, `socks5://` or `socks5h://` |
| `expected-ip` | no | | Fail if the outbound IP is different |
| `export-env` | no | `true` | Set the proxy variables for the next steps |
| `no-proxy` | no | `localhost,127.0.0.1,::1` | Value for `NO_PROXY` |
| `check-url` | no | `https://api.ipify.org` | URL that returns the caller IP as plain text |

## Outputs

| Output | Description |
|---|---|
| `ip` | The outbound IP seen through the proxy |

## Notes

- The password part of the URL is masked in logs. Always pass the URL from a secret.
- Node.js `fetch` does not read `HTTPS_PROXY` by itself. Use undici's `ProxyAgent` (or `EnvHttpProxyAgent`);
  see the examples linked below.
- Large downloads (package installs, Docker pulls) also go through the proxy while the variables are set. Put
  this action right before the steps that need the fixed IP, or add hosts to `no-proxy`.

## Where the proxy comes from

Any HTTP(S) or SOCKS5 proxy on a server with a fixed IP works: your own VPS, a NAT gateway with a proxy, or a
hosted service. This action is published by [MazeVPN](https://mazevpn.com), which provides a dedicated server
with a static IPv4 and a built-in HTTPS/SOCKS5 proxy. Step-by-step guide:
[Static IP for GitHub Actions](https://mazevpn.com/guides/github-actions-static-ip/). More examples:
[GitShayan/static-ip-examples](https://github.com/GitShayan/static-ip-examples).

## License

MIT
