# multi-site-nginx

3 Nginx virtual hosts running on a single RHEL server, each with its own domain, document root, and separate log files. Built as part of my [syseng-journey](https://github.com/biroue10/syseng-journey) — a hands-on path from Service Desk to Junior Systems Administrator.

---

## What It Does

- 3 independent websites served from one server on port 80
- Each site has its own domain, files, and logs
- Nginx routes traffic to the right site based on the domain name

```
Request for site1.local  →  Nginx  →  /var/www/site1
Request for site2.local  →  Nginx  →  /var/www/site2
Request for site3.local  →  Nginx  →  /var/www/site3
```

---

## How Virtual Hosts Work

When a request arrives, the HTTP header contains the domain name (`Host: site1.local`). Nginx reads this header and matches it against all `server_name` directives. The matching block handles the request.

This allows multiple sites to share a single IP address.

---

## Configuration

Each site has its own `.conf` file in `/etc/nginx/conf.d/`:

```nginx
server {
    listen 80;
    server_name site1.local;
    root /var/www/site1;
    index index.html;
    access_log /var/log/nginx/site1-access.log;
    error_log  /var/log/nginx/site1-error.log;
}
```

| Directive | Purpose |
|-----------|---------|
| `listen 80` | Accept HTTP traffic on port 80 |
| `server_name` | Domain name that triggers this block |
| `root` | Directory where site files are stored |
| `index` | Default file to serve |
| `access_log` | Log all requests for this site only |
| `error_log` | Log all errors for this site only |

---

## Setup

**1. Create document roots:**
```bash
sudo mkdir -p /var/www/site1 /var/www/site2 /var/www/site3
```

**2. Copy config files:**
```bash
sudo cp site1.conf site2.conf site3.conf /etc/nginx/conf.d/
```

**3. Add local DNS entries:**
```bash
sudo bash -c 'echo "127.0.0.1 site1.local site2.local site3.local" >> /etc/hosts'
```

**4. Test and reload:**
```bash
sudo nginx -t && sudo systemctl reload nginx
```

**5. Test:**
```bash
curl http://site1.local
curl http://site2.local
curl http://site3.local
```

---

## Separate Logs

Each site writes to its own log file:

```
/var/log/nginx/site1-access.log
/var/log/nginx/site2-access.log
/var/log/nginx/site3-access.log
```

When troubleshooting, you know exactly which site has a problem without filtering through mixed logs.

---

## Roadmap

- [ ] HTTPS with Let's Encrypt for each domain
- [ ] Custom error pages per site
- [ ] Rate limiting per site

---

## Part of

[biroue10/syseng-journey](https://github.com/biroue10/syseng-journey) — documenting my path from Service Desk Analyst to Junior Systems Administrator.

Blog post: [Multi-Site Nginx](https://biroue10.github.io/posts/multi-site-nginx/)
