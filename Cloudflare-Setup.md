# Cloudflare Setup

## Installation Guide

1. Go to [Cloudflare](https://www.cloudflare.com/) and create an account if you don't have one.
2. Click "Add a Site" and enter your domain name.
3. Select a plan (the Free plan is sufficient for most personal websites).
4. Cloudflare will scan your DNS records. Review and add any missing records.
5. Update your domain's nameservers to the ones provided by Cloudflare.
6. Wait for the nameserver change to propagate (can take up to 24 hours).

## Configuration Options

- Email Routing
    - Catch-all address:
        - Custom address: Catch-All
        - Action: Send to an email
        - Destination: *Replace with personal email address*
        - Status: ✅ Active
    - Custom addresses:
        - Custom address: hello@semplaatsman.nl
        - Action: Send to an email
        - Destination: *Replace with personal email address*
        - Status: ✅ Active
- SSL/TLS:
    - Mode: Full
    - Always use HTTPS: ✅
    - Minimum TLS Version: TLS 1.2
    - Opportunistic Encryption: ✅
    - TLS 1.3: ✅
    - Automatic HTTPS Rewrites: ✅
- Security
    - Security Level: High
    - Browser Integrity Check: ✅
    - WAF Rules:
        - Block Suspicious User Agents:
            - Rule name: Block Suspicious User Agents
            - Expression: 
                ```
                (http.user_agent contains "curl" or
                http.user_agent contains "wget" or
                http.user_agent contains "python" or
                http.user_agent contains "ruby" or
                http.user_agent contains "perl" or
                http.user_agent contains "postman" or
                http.user_agent contains "insomnia" or
                http.user_agent contains "got" or
                http.user_agent contains "axios" or
                http.user_agent contains "http" or
                http.user_agent contains "go-http-client" or
                http.user_agent eq "")
                and not cf.client.bot
                ```
            - Action: Block
        - Protect Contact Page:
            - Rule name: Protect Contact Page
            - Expression:
                ```
                (http.request.uri.path contains "/contact" and http.user_agent eq "")
                ```
            - Action: Managed Challenge


Here is also a detailed tabular overview of my Cloudflare DNS table:

> 💡 The GitHub pages IPv4 and IPv6 addresses were gathered from the following article: [Managing a custom domain for your GitHub Pages site](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

| Type | Name | Comment | Value | Status | TTL |
|------|------|---------|-------|--------|-----|
| A | semplaatsman.nl | GitHub Pages apex domain IPv4 address (1/4) | 185.199.108.153 | Proxied | Auto |
| A | semplaatsman.nl | GitHub Pages apex domain IPv4 address (2/4) | 185.199.109.153 | Proxied | Auto |
| A | semplaatsman.nl | GitHub Pages apex domain IPv4 address (3/4) | 185.199.110.153 | Proxied | Auto |
| A | semplaatsman.nl | GitHub Pages apex domain IPv4 address (4/4) | 185.199.111.153 | Proxied | Auto |
| AAAA | semplaatsman.nl | GitHub Pages apex domain IPv6 address (1/4) | 2606:50c0:8003::153 | Proxied | Auto |
| AAAA | semplaatsman.nl | GitHub Pages apex domain IPv6 address (2/4) | 2606:50c0:8002::153 | Proxied | Auto |
| AAAA | semplaatsman.nl | GitHub Pages apex domain IPv6 address (3/4) | 2606:50c0:8001::153 | Proxied | Auto |
| AAAA | semplaatsman.nl | GitHub Pages apex domain IPv6 address (4/4) | 2606:50c0:8000::153 | Proxied | Auto |
| CNAME | email | Mailgun tracking record | eu.mailgun.org | DNS only | Auto |
| CNAME | www | Redirect from www.semplaatsman.nl to semplaatsman.nl for www and non-www version consistency | semplaatsman.nl | Proxied | Auto |
| MX | semplaatsman.nl | `NO COMMENT` | route3.mx.cloudflare.net | DNS only | Auto |
| MX | semplaatsman.nl | `NO COMMENT` | route2.mx.cloudflare.net | DNS only | Auto |
| MX | semplaatsman.nl | `NO COMMENT` | route1.mx.cloudflare.net | DNS only | Auto |
| TXT | _dmarc | DMARC | `SECRET` | DNS only | Auto |
| TXT | _github-pages-challenge-sempl... | GitHub Pages verification code | `SECRET` | DNS only | Auto |
| TXT | `SECRET` | Mailjet DNS record | `SECRET` | DNS only | Auto |
| TXT | `SECRET` | Mailjet DKIM record (1/2) | `SECRET` | DNS only | Auto |
| TXT | `SECRET` | Mailjet DKIM record (2/2) | `SECRET` | DNS only | Auto |
| TXT | semplaatsman.nl | SPF record | `SECRET` | DNS only | Auto |
| TXT | semplaatsman.nl | Google Search Console verification code | `SECRET` | DNS only | Auto |