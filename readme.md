# LDAP Docker untuk Gowap

Setup OpenLDAP menggunakan Docker untuk simulasi autentikasi user di environment lokal.

---

## Stack

| Service        | Image                  | Port  |
|----------------|------------------------|-------|
| LDAP Server    | `osixia/openldap`      | 389, 636 |
| phpLDAPadmin   | `osixia/phpldapadmin`  | 8081  |

---

## Konfigurasi LDAP

| Parameter       | Value                          |
|-----------------|--------------------------------|
| **Domain**      | `dev.gowap.id`                 |
| **Base DN**     | `dc=dev,dc=gowap,dc=id`        |
| **Admin DN**    | `cn=admin,dc=dev,dc=gowap,dc=id` |
| **Password**    | `admin`                        |
| **Organisasi**  | Gowap                          |

---

## Cara Menjalankan

```bash
sudo docker compose up -d
```

Untuk mematikan:

```bash
sudo docker compose down
```

> Data LDAP tersimpan di Docker volume (`ldap-data`, `ldap-config`) sehingga tidak hilang saat container di-restart.

---

## Akses phpLDAPadmin

Buka browser ke: **http://localhost:8081**

**Login credentials:**
- **Login DN**: `cn=admin,dc=dev,dc=gowap,dc=id`
- **Password**: `admin`

> Jika muncul error "Bad Request - Size of a request header field exceeds server limit", hapus cookies untuk `localhost` di browser, lalu refresh.

---

## Koneksi dari Aplikasi Gowap

Gunakan konfigurasi berikut di kode Gowap (gunakan nama service `ldap-server`, bukan `localhost`):

```env
LDAP_URL=ldap://ldap-server:389
LDAP_BIND_DN=cn=admin,dc=dev,dc=gowap,dc=id
LDAP_BIND_PW=admin
```

---

## Tools Eksternal

Untuk inspeksi LDAP dari luar container, gunakan **Apache Directory Studio** dan arahkan ke:
- **Host**: `localhost`
- **Port**: `389`
- **Bind DN**: `cn=admin,dc=dev,dc=gowap,dc=id`
- **Password**: `admin`