# Installation Guide for ONLYOFFICE

Follow this guide to install ONLYOFFICE on Ubuntu 26.04

---

## 1. Update the system and package lists

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 2. Add GPG key for ONLYOFFICE

```bash
mkdir -p -m 700 ~/.gnupg
curl -fsSL https://download.onlyoffice.com/GPG-KEY-ONLYOFFICE | gpg --no-default-keyring --keyring gnupg-ring:/tmp/onlyoffice.gpg --import
chmod 644 /tmp/onlyoffice.gpg
sudo chown root:root /tmp/onlyoffice.gpg
sudo mv /tmp/onlyoffice.gpg /usr/share/keyrings/onlyoffice.gpg
```

---

## 3. Add software repository for ONLYOFFICE

```bash
echo "deb [signed-by=/usr/share/keyrings/onlyoffice.gpg] https://download.onlyoffice.com/repo/debian squeeze main" | sudo tee /etc/apt/sources.list.d/onlyoffice.list
```

---

## 4. Update package lists

```bash
sudo apt-get update
```

---

## 5. Install Microsoft standard fonts (msscorefonts)

```bash
sudo apt-get install ttf-mscorefonts-installer
```

---

## 6. Install ONLYOFFICE Docs

```bash
sudo apt-get install onlyoffice-documentserver
```

---

## 7. Open ONLYOFFICE

```bash
http://<ip>/
```

---

You can now access ONLYOFFICE in your preferred web browser.
