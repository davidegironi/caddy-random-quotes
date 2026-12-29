# Caddy Random Quotes

A minimal project that uses Caddy to return a randomly selected quote as plain text. Each response has the format:

```text
quote (author)
```

The quote data is stored in `quotes.json`. The file was taken from [JamesFT/Database-Quotes-JSON](https://github.com/JamesFT/Database-Quotes-JSON), a collection of more than 5,000 quotes.

## Requirements

- Caddy with its standard modules, including the `templates` handler
- `quotes.json` in the project directory

## Caddy setup

Add a site block like this to your Caddyfile. Replace `/path/to/quotes` with the absolute path to this project's directory on your server, and point `quotes.example.com` to that server in DNS.

```caddyfile
http://quotes.example.com, https://quotes.example.com {
	root * /path/to/quotes
    header Content-Type "text/plain; charset=utf-8"
    header Cache-Control "no-store"
	route {
		templates
		respond `{{- $quotes := include "quotes.json" | fromJson -}}{{- $quote := index $quotes (randInt 0 (len $quotes)) -}}{{ $quote.quote }}{{- if $quote.author }} ({{ $quote.author }}){{ end }}`
	}
}
```

The template reads and parses `quotes.json`, then selects a random entry for each request. The `no-store` header asks clients and proxies not to cache the response. A random selection can repeat the previous quote.

Ensure that the Caddy process can read `quotes.json`, then validate and reload your Caddy configuration using your usual Caddy service setup.

## Data and license

The MIT license in this repository applies to the project's original files. `quotes.json` comes from [JamesFT/Database-Quotes-JSON](https://github.com/JamesFT/Database-Quotes-JSON), which currently has no license specified on GitHub. The MIT license here does not grant rights to that data; check the upstream repository and applicable rights before redistributing it.
