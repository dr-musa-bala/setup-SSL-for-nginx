````md
# Runbook: Deploy Nginx with Self-Signed SSL on App Server 2 (Stratos DC)

This runbook documents how I prepared **App Server 2** for application deployment by installing **Nginx**, deploying a **self-signed SSL certificate**, creating a simple homepage (`Welcome!`), and validating HTTPS access from the **jump host**.

---

## What the task required (plain English)

1. Install and configure **Nginx** on **App Server 2**.
2. Move the provided SSL certificate and key from:
   - `/tmp/nautilus.crt`
   - `/tmp/nautilus.key`
   into a proper persistent location and configure Nginx to use them.
3. Create an `index.html` under Nginx document root with the content:
   - `Welcome!`
4. Test from the **jump host** using:
   - `curl -Ik https://<app-server>/`

---

## Mental model (how I approached it)

Most web-server tasks reduce to a predictable checklist:

1. **Package installed?** (nginx exists)
2. **Service running?** (systemctl status)
3. **Config valid?** (nginx -t)
4. **Port listening?** (ss -lntp on 443)
5. **Client can reach it?** (curl from jump host)

---

## Procedure (step-by-step)

> Note: Commands below assume you are already on the **jump host** and have SSH access to App Server 2.

### 1) SSH into App Server 2

```bash
ssh stapp02
````

**Why:** All configuration (install, cert, nginx config, webpage) is done on App Server 2.

---

### 2) Install Nginx

**RHEL/CentOS-based servers**

```bash
sudo yum install -y nginx
```

**Ubuntu/Debian-based servers**

```bash
sudo apt-get update
sudo apt-get install -y nginx
```

**Why:** The server needs a web server. Nginx will serve the application (and later, real app content).

---

### 3) Start Nginx and enable it on boot

```bash
sudo systemctl enable --now nginx
sudo systemctl status nginx --no-pager
```

**Why:**

* `enable` ensures Nginx starts after reboot.
* `--now` starts it immediately.
* `status` confirms it is running.

---

### 4) Move the SSL certificate and key to a proper location

The certificate and key were provided in `/tmp/` (temporary). Best practice is to store them under `/etc/nginx/`.

Create a dedicated directory:

```bash
sudo mkdir -p /etc/nginx/ssl
```

Move the files:

```bash
sudo mv /tmp/nautilus.crt /etc/nginx/ssl/
sudo mv /tmp/nautilus.key /etc/nginx/ssl/
```

Lock down permissions:

```bash
sudo chown root:root /etc/nginx/ssl/nautilus.*
sudo chmod 644 /etc/nginx/ssl/nautilus.crt
sudo chmod 600 /etc/nginx/ssl/nautilus.key
```

**Why:**

* `/tmp` is not permanent and not secure.
* The **private key** must be protected (`600` = root only).
* The certificate can be readable (`644`).

---

### 5) Create the website landing page: `Welcome!`

Nginx default document root is commonly:

* `/usr/share/nginx/html` (often on RHEL/CentOS)
* sometimes `/var/www/html`

I placed `index.html` under the Nginx document root:

```bash
echo "Welcome!" | sudo tee /usr/share/nginx/html/index.html
```

**Why:**

* This creates the required homepage content.
* `tee` is used so writing happens with `sudo` privileges.

---

### 6) Configure Nginx to serve HTTPS (port 443)

Create a dedicated SSL server config:

```bash
sudo vi /etc/nginx/conf.d/ssl.conf
```

Paste the configuration:

```nginx
server {
    listen              443 ssl;
    server_name         _;

    ssl_certificate     /etc/nginx/ssl/nautilus.crt;
    ssl_certificate_key /etc/nginx/ssl/nautilus.key;

    root                /usr/share/nginx/html;
    index               index.html;
}
```

**Why these directives matter:**

* `listen 443 ssl;` enables HTTPS traffic on port 443.
* `ssl_certificate` points to the public certificate.
* `ssl_certificate_key` points to the private key.
* `root` defines where `index.html` lives.
* `server_name _;` acts as a catch-all for incoming hostnames.

---

### 7) Validate configuration and reload Nginx

Test config syntax:

```bash
sudo nginx -t
```

Reload Nginx to apply changes:

```bash
sudo systemctl reload nginx
```

**Why:**

* `nginx -t` prevents applying broken configs.
* `reload` applies updates without stopping the service.

---

## Verification (how I confirmed it worked)

### A) Verify App Server 2 is listening on 443

```bash
sudo ss -lntp | grep :443
```

**Why:** Confirms a process (nginx) is listening on the HTTPS port.

---

### B) Test locally on App Server 2

```bash
curl -Ik https://localhost/
```

**Why:**

* `-I` shows response headers only.
* `-k` skips certificate verification (self-signed).
* Confirms HTTPS is responding locally.

---

### C) Final test from the jump host

From the **jump host**:

```bash
curl -Ik https://stapp02/
```

or using IP:

```bash
curl -Ik https://<APP_SERVER_2_IP>/
```

To confirm the body:

```bash
curl -k https://stapp02/
```

Expected output includes:

* HTTP response like `200 OK`
* Page content: `Welcome!`

---

## Common issues and quick fixes

### 1) `curl: (7) Failed to connect`

* Nginx not running:

  ```bash
  sudo systemctl status nginx --no-pager
  ```
* Port not listening:

  ```bash
  sudo ss -lntp | grep :443

### 2) `nginx -t` fails (syntax/config error)

* Fix the file and re-test:

  ```bash
  sudo nginx -t
  sudo systemctl reload nginx
  ```
* Confirm files exist:

  ```bash
  ls -l /etc/nginx/ssl/
  ```
* Confirm config points to correct paths in `/etc/nginx/conf.d/ssl.conf`.

### 4) Certificate warning in curl/browser

This is expected for a self-signed certificate. Use:

```bash
curl -k https://stapp02/
```

---

## What I learned (DevOps takeaway)

This task reinforced a simple, reusable approach:

* Install package → start service → configure → validate config → verify port → test from client.
  Also, most DevOps “confusion” disappears when I verify one layer at a time using:
* `systemctl`, `nginx -t`, `ss`, `curl`.

```
::contentReference[oaicite:0]{index=0}
```

### 3) SSL key/cert path issues


