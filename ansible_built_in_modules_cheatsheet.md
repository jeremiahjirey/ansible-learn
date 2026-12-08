# Ansible Built-in Modules Cheatsheet for Sysadmin

Panduan cepat referensi modul inti (`ansible.builtin.*`) yang paling sering digunakan oleh System Administrator dalam manajemen server Linux, deployment aplikasi, dan otomatisasi infrastruktur harian.

---

## 1. Manajemen Paket & Sistem (Package Management)

| Modul | Fungsi Utama | Distro Target |
| :--- | :--- | :--- |
| `ansible.builtin.dnf` | Instal, update, dan hapus paket RPM | Amazon Linux 2023, RHEL, Rocky, AlmaLinux, Fedora |
| `ansible.builtin.apt` | Instal, update, dan hapus paket DEB | Ubuntu, Debian, Linux Mint |
| `ansible.builtin.package` | Abstraksi lintas distro (otomatis memilih `dnf`/`apt`) | Semua distro Linux |

### Contoh Penggunaan:
```yaml
# Amazon Linux / RHEL (Multi-package)
- name: Instal paket dasar di RHEL/Amazon Linux
  ansible.builtin.dnf:
    name:
      - git
      - nginx
      - htop
    state: present  # opsi: present | latest | absent

# Ubuntu / Debian (Update cache + upgrade)
- name: Update cache dan instal paket di Ubuntu/Debian
  ansible.builtin.apt:
    name: nginx
    state: present
    update_cache: yes
    cache_valid_time: 3600
```

---

## 2. Manajemen Service & Daemon

| Modul | Fungsi Utama | Keterangan |
| :--- | :--- | :--- |
| `ansible.builtin.service` | Kelola daemon standar (`start`, `stop`, `restart`, `reload`) | Kompatibel lintas init system |
| `ansible.builtin.systemd` | Kelola unit `systemd` + `daemon_reload` | Wajib jika baru membuat/mengubah file `.service` |

### Contoh Penggunaan:
```yaml
- name: Nyalakan Nginx dan aktifkan saat boot
  ansible.builtin.service:
    name: nginx
    state: started     # opsi: started | stopped | restarted | reloaded
    enabled: yes

- name: Reload daemon systemd setelah menambah service custom
  ansible.builtin.systemd:
    name: myapp.service
    daemon_reload: yes
    state: restarted
    enabled: yes
```

---

## 3. Manajemen File, Direktori & Konfigurasi

| Modul | Fungsi Utama | Padanan Perintah Linux |
| :--- | :--- | :--- |
| `ansible.builtin.copy` | Menyalin file statis dari Control Node ke Target | `scp` / `cp` + `chmod` + `chown` |
| `ansible.builtin.template` | Memproses file `.j2` (Jinja2) dengan variabel lalu menyalinnya ke Target | `envsubst` + `cp` |
| `ansible.builtin.file` | Membuat/menghapus direktori, symlink, atau mengubah permission | `mkdir -p`, `rm -rf`, `ln -s`, `chmod` |
| `ansible.builtin.lineinfile` | Memastikan satu baris konfigurasi tertentu ada/diubah di dalam file | `sed` / `grep` + `echo >>` |
| `ansible.builtin.blockinfile` | Menyisipkan/memperbarui blok teks multi-baris berpenanda | `cat << EOF >> file` |
| `ansible.builtin.fetch` | Mengambil file dari Target ke Control Node (untuk backup/log) | `scp user@target:/path ./` |
| `ansible.builtin.unarchive` | Mengekstrak file `.tar.gz` atau `.zip` di server Target | `tar -xzf` / `unzip` |

### Contoh Penggunaan:
```yaml
# Buat folder proyek
- name: Pastikan direktori aplikasi tersedia
  ansible.builtin.file:
    path: /var/www/webapp
    state: directory   # opsi: directory | file | link | touch | absent
    owner: ec2-user
    group: ec2-user
    mode: '0755'

# Ubah satu baris konfigurasi SSH (Hardening)
- name: Nonaktifkan login root via SSH
  ansible.builtin.lineinfile:
    path: /etc/ssh/sshd_config
    regexp: '^#?PermitRootLogin'
    line: 'PermitRootLogin no'
    validate: '/usr/sbin/sshd -t -f %s'

# Render config Nginx dinamis
- name: Deploy virtual host Nginx dari template
  ansible.builtin.template:
    src: templates/nginx.conf.j2
    dest: /etc/nginx/conf.d/app.conf
    mode: '0644'
  notify: Reload Nginx
```

---

## 4. Manajemen User, Group & SSH Key

| Modul | Fungsi Utama | Padanan Perintah Linux |
| :--- | :--- | :--- |
| `ansible.builtin.user` | Tambah, ubah, atau hapus akun user Linux | `useradd` / `usermod` / `userdel` |
| `ansible.builtin.group` | Tambah atau hapus grup Linux | `groupadd` / `groupdel` |
| `ansible.posix.authorized_key` | Menambahkan SSH Public Key ke user target | `ssh-copy-id` |

### Contoh Penggunaan:
```yaml
- name: Buat user deploy dan masukkan ke grup wheel/docker
  ansible.builtin.user:
    name: deploy
    shell: /bin/bash
    groups: wheel
    append: yes        # PENTING: agar grup lama tidak tertimpa
    state: present
```

---

## 5. Deployment Aplikasi & Jaringan

| Modul | Fungsi Utama | Padanan Perintah Linux |
| :--- | :--- | :--- |
| `ansible.builtin.git` | Clone atau pull repository Git | `git clone` / `git pull` |
| `ansible.builtin.uri` | Melakukan HTTP/HTTPS request (API call / Health check) | `curl` |
| `ansible.builtin.get_url` | Mengunduh file binary/arsip langsung dari URL ke Target | `wget` / `curl -O` |
| `ansible.builtin.wait_for` | Menunggu port terbuka atau server selesai reboot | `nc -zv` / polling |

### Contoh Penggunaan:
```yaml
- name: Pull source code aplikasi dari GitHub
  ansible.builtin.git:
    repo: 'https://github.com/org/repo-app.git'
    dest: /var/www/webapp
    version: main
    force: yes

- name: Verifikasi aplikasi merespons HTTP 200
  ansible.builtin.uri:
    url: http://127.0.0.1:80
    status_code: 200
```

---

## 6. Eksekusi Perintah Mentah & Kontrol Alur

*(Gunakan modul di bawah ini hanya jika tidak ada modul deklaratif khusus yang tersedia).*

| Modul | Fungsi Utama | Catatan Penting |
| :--- | :--- | :--- |
| `ansible.builtin.command` | Menjalankan perintah di Target secara langsung | **Lebih aman**, tidak memproses variabel shell (`$HOME`, `\|`, `>`) |
| `ansible.builtin.shell` | Menjalankan perintah lewat `/bin/sh` | Mendukung pipe (`\|`), redirect (`>`), dan env variable |
| `ansible.builtin.debug` | Mencetak nilai variabel atau pesan ke layar terminal | Sangat berguna untuk troubleshooting |
| `ansible.builtin.stat` | Mengecek status/keberadaan file sebelum menjalankan task lain | Setara `test -f` / `stat` |
| `ansible.builtin.reboot` | Me-reboot server target dan menunggu hingga kembali online | Otomatis melanjutkan task setelah SSH aktif lagi |

### Contoh Penggunaan:
```yaml
- name: Cek sisa disk di server target
  ansible.builtin.command: df -h /
  register: disk_output
  changed_when: false  # Mencegah status 'changed' untuk perintah baca saja

- name: Tampilkan hasil pengecekan disk
  ansible.builtin.debug:
    var: disk_output.stdout_lines
```

---

## 7. Quick Reference: CLI Commands Harian

```bash
# Cek daftar host yang terbaca dari inventory
ansible-inventory --list -y

# Ad-hoc ping ke semua server
ansible all -m ping

# Cek uptime seluruh server tanpa menulis playbook
ansible all -a "uptime"

# Restart service Nginx di grup webservers via ad-hoc
ansible webservers -b -m ansible.builtin.service -a "name=nginx state=restarted"

# Validasi sintaks YAML sebelum eksekusi
ansible-playbook playbook.yml --syntax-check

# Dry-run (simulasi perubahan tanpa mengubah server)
ansible-playbook playbook.yml --check --diff

# Baca dokumentasi & contoh resmi modul langsung dari terminal
ansible-doc ansible.builtin.lineinfile
```