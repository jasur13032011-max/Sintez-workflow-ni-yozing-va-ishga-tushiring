# Sintez-workflow-ni-yozing-va-ishga-tushiring
Quyida **trigger + `paths`**, **`concurrency`**, **3 ta matrix kombinatsiyasi (`fail-fast: false`)**, **`cache: "pip"`** va **SSH secret + oddiy `env`** o‘zgaruvchilarini bitta `.github/workflows/ci-cd.yml` faylida birlashtirgan tayyor namuna keltirilgan. Uni o‘z shaxsiy repozitoriyangizdagi `.github/workflows/ci-cd.yml` fayliga joylashtirib, `push` qilishingiz mumkin.

```yaml
name: CI/CD Synthesis Workflow

on:
  push:
    branches: ["main"]
    paths:
      - "backend/**"
      - ".github/workflows/ci-cd.yml"
  workflow_dispatch:

concurrency:
  group: ci-cd-${{ github.ref }}
  cancel-in-progress: false

env:
  SERVICE_NAME: backend-api
  SSH_USER: deploy

jobs:
  test-and-deploy:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.10", "3.11", "3.12"]
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: "pip"
          cache-dependency-path: backend/requirements.txt

      - name: Install dependencies and check syntax
        working-directory: backend
        run: |
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
          python -m py_compile app/main.py

      - name: Run tests
        working-directory: backend
        run: pytest || python -m unittest discover

      - name: Configure SSH and deploy
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
        run: |
          mkdir -p ~/.ssh
          chmod 700 ~/.ssh
          printf "%s\n" "$SSH_PRIVATE_KEY" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          ssh-keyscan -H "$SSH_HOST" >> ~/.ssh/known_hosts
          ssh "$SSH_USER@$SSH_HOST" "echo Deploying $SERVICE_NAME on Python ${{ matrix.python-version }} from ${{ github.sha }}"

```

### Talablar bajarilishini tekshirish

1. **3 ta matrix kombinatsiyasi:** `strategy.matrix.python-version: ["3.10", "3.11", "3.12"]` orqali job uchta alohida kombinatsiyada (`3.10`, `3.11`, `3.12`) parallel ishga tushadi.
2. **Secret va oddiy `env`:** `SSH_HOST` va `SSH_PRIVATE_KEY` repozitoriya **Secrets** (`Settings -> Secrets and variables -> Actions`) orqali, `SERVICE_NAME` va `SSH_USER` esa oddiy `env` orqali berilgan.
3. **Kesh va HIT/MISS:** `actions/setup-python@v5` ichida `cache: "pip"` yoqilgan; birinchi run'da logda `Cache not found` (`MISS`), ikkinchi run'da esa `Cache restored from key` (`HIT`) ko‘rinadi.
4. **Push va isbot (skrinshot/log):** Men shaxsiy repozitoriyangizga `push` qila olmayman va sahifadan skrinshot ololmayman. Faylni `backend/` o‘zgarishi bilan `push` qilgach, **Actions** tabidagi muvaffaqiyatli run skrinshoti, `Cache restored from key` satri va secret'lar (`SSH_HOST`, `SSH_PRIVATE_KEY`) sozlanganini hisobotga qo‘shing.
5. Quyida oldingi sintez workflow'ga (`backend` test + matrix + `cache: "pip"` + SSH deploy) **frontend build bosqichi** va **`cache: "npm"`** (`actions/setup-node@v4`) qo‘shilgan tayyor `.github/workflows/ci-cd.yml` namunasi keltirilgan. `paths` filtriga `frontend/**` ham qo‘shilgan, shunda frontend o‘zgarishlari ham workflow'ni ishga tushira oladi.

```yaml
name: CI/CD Synthesis Workflow

on:
  push:
    branches: ["main"]
    paths:
      - "backend/**"
      - "frontend/**"
      - ".github/workflows/ci-cd.yml"
  workflow_dispatch:

concurrency:
  group: ci-cd-${{ github.ref }}
  cancel-in-progress: false

env:
  SERVICE_NAME: backend-api
  FRONTEND_SERVICE_NAME: frontend-app
  SSH_USER: deploy

jobs:
  test-and-build:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        python-version: ["3.10", "3.11", "3.12"]
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}
          cache: "pip"
          cache-dependency-path: backend/requirements.txt

      - name: Install backend dependencies and check syntax
        working-directory: backend
        run: |
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
          python -m py_compile app/main.py

      - name: Run backend tests
        working-directory: backend
        run: pytest || python -m unittest discover

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: frontend/package-lock.json

      - name: Install frontend dependencies and build
        working-directory: frontend
        run: |
          if [ -f package-lock.json ]; then npm ci; elif [ -f package.json ]; then npm install; fi
          if [ -f package.json ]; then npm run build --if-present; fi

      - name: Configure SSH and deploy
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
        run: |
          mkdir -p ~/.ssh
          chmod 700 ~/.ssh
          printf "%s\n" "$SSH_PRIVATE_KEY" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          ssh-keyscan -H "$SSH_HOST" >> ~/.ssh/known_hosts
          ssh "$SSH_USER@$SSH_HOST" "echo Deploying $SERVICE_NAME and $FRONTEND_SERVICE_NAME on Python ${{ matrix.python-version }} from ${{ github.sha }}"

```

### Qo‘shilgan asosiy o‘zgarishlar

* **`paths` filtri:** `frontend/**` qo‘shildi, endi faqat `frontend/` papkasidagi o‘zgarishlar ham `main` branchga `push` qilinganda workflow'ni ishga tushiradi.
* **`cache: "npm"`:** `actions/setup-node@v4` step'ida `cache: "npm"` va `cache-dependency-path: frontend/package-lock.json` ko‘rsatildi. Eslatma: `cache: "npm"` to‘g‘ri ishlashi uchun repozitoriyada `frontend/package-lock.json` mavjud bo‘lishi kerak; agar lock-fayl bo‘lmasa, `actions/cache@v4` bilan `frontend/node_modules` yoki `~/.npm` keshini sozlash mumkin.
* **Frontend build:** `working-directory: frontend` ichida `npm ci` (yoki `npm install`) va `npm run build --if-present` bajariladi.
* GitHub Actions workflow'da SSH ulanish yoki deploy bosqichi xato bersa, avval ulanish darajasida (`Permission denied`, `Host key verification failed`, timeout) muammo bormi yoki server ichidagi deploy buyrug‘i (masalan, `systemctl`, `docker`, papka huquqlari) yiqilyaptimi — shuni ajratib olish kerak.

1. **Xatoning qaysi bosqichda chiqqanini aniqlang:** GitHub Actions log -.
SSH step">
**Actions** bo‘limida xato chiqqan run va job'ni oching hamda SSH/deploy step'ining logini o‘qing. `Permission denied (publickey)` yoki `Connection timed out` ko‘rinsa, SSH ulanishda muammo bor; SSH muvaffaqiyatli kirib, keyin `command not found` yoki `exit status 1` chiqsa, serverdagi buyruq yoki muhitda xato bor.
*Verification:* Logda muammo `ssh` ulanish vaqtida yoki undan keyingi masofaviy buyruq bajarilayotganda chiqqani aniq ko‘rinadi.


2. **:** GitHub Repo -.
Settings -> Secrets and variables -> Actions" title="Secret'lar (`SSH_HOST`, `SSH_PRIVATE_KEY`) va `SSH_USER` ni tekshiring">
`SSH_PRIVATE_KEY` secret'ida kalitning boshidan oxirigacha (`-----BEGIN ... PRIVATE KEY-----` dan `-----END ... PRIVATE KEY-----` gacha) to‘liq va bo‘sh satrlarsiz saqlanganiga ishonch hosil qiling. `SSH_HOST` manzili (IP yoki domen) va `env` ichidagi `SSH_USER` (masalan, `ubuntu` yoki `deploy`) to‘g‘ri yozilganini tekshiring; `SSH_PRIVATE_KEY` o‘rniga `public key` (`.pub`) qo‘yilmagan bo‘lishi kerak.
*Verification:* Secret nomlari workflow'dagi `${{ secrets.SSH_HOST }}` va `${{ secrets.SSH_PRIVATE_KEY }}` bilan harfma-harf mos keladi va kalit fayli to‘liq nusxalangan.


3. **Serverdagi ~/.ssh/authorized_keys va firewall/port sozlamasini tekshiring:** Masofaviy server (SSH orqali).
Serverda `SSH_USER` foydalanuvchisining `~/.ssh/authorized_keys` fayliga aynan shu `SSH_PRIVATE_KEY` ga mos **ochiq kalit** (`public key`) qo‘shilganini tekshiring. Shuningdek, `~/.ssh` katalogi huquqlari `700`, `authorized_keys` esa `600` bo‘lishi va server porti (odatda `22`) tashqi ulanishga ochiq bo‘lishi kerak.
*Verification:* Serverda `~/.ssh` ruxsati `700`, `authorized_keys` ruxsati `600` ko‘rinadi va server porti ochiq.


4. **Kalit fayli huquqlari, known_hosts va deploy buyrug‘ini to‘g‘rilang:** Workflow step'i va server buyruqlari.
Workflow ichida shaxsiy kalit fayli yozilgandan so‘ng `chmod 600 ~/.ssh/id_ed25519` (yoki mos kalit nomi) bajarilganiga, `ssh-keyscan -H "$SSH_HOST" >> ~/.ssh/known_hosts` orqali host kaliti qo‘shilganiga ishonch hosil qiling. Serverda ishlaydigan deploy buyruqlarida esa interaktiv parol so‘raydigan buyruqlar (`sudo` parolsiz sozlanmagan holatda) ishlatilmasligi kerak.
*Verification:* O‘zgarish `push` qilingach, SSH ulanish xatosiz o‘tadi va deploy step'i `0` exit code bilan yakunlanadi.

`Permission denied (publickey)` xatosi masofaviy server SSH ulanishda taqdim etilgan shaxsiy kalitni (`private key`) qabul qilmaganini bildiradi. Buni tuzatish uchun serverdagi `authorized_keys`, GitHub secret'idagi kalit matni va workflow step'dagi kalit/foydalanuvchi sozlamalarini tekshirish kerak.

1. **Serverdagi ~/.ssh/authorized_keys ga to‘g‘ri ochiq kalit qo‘yilganini tekshiring:** Serverda (SSH yoki konsol orqali).
Deploy qilinayotgan foydalanuvchi (`SSH_USER`, masalan `deploy` yoki `ubuntu`) uchun `~/.ssh/authorized_keys` faylini oching va unda GitHub secret'idagi shaxsiy kalitga mos **ochiq kalit** (`ssh-ed25519 ...` yoki `ssh-rsa ...`) mavjudligini tekshiring. Agar kalit yangi yaratilgan bo‘lsa, `.pub` fayl ichidagi matnni `authorized_keys` ga alohida satr qilib qo‘shing va `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys` bajaring.
*Verification:* Serverda `~/.ssh/authorized_keys` ichida kerakli ochiq kalit satri ko‘rinadi va fayl ruxsati `600` bo‘ladi.


2. **:** GitHub -.
Settings -> Secrets and variables -> Actions" title="`SSH_PRIVATE_KEY` secret'i to‘liq va to‘g‘ri saqlanganini tekshiring">
`SSH_PRIVATE_KEY` qiymatini tahrirlang va ichiga **ochiq kalit (`.pub`) emas**, balki **shaxsiy kalit** (`-----BEGIN OPENSSH PRIVATE KEY-----` yoki `-----BEGIN RSA PRIVATE KEY-----` dan boshlanib `-----END ... PRIVATE KEY-----` bilan tugaydigan matn) to‘liq kiritilganiga ishonch hosil qiling. Oxirida bitta yangi satr bo‘lishi yetarli; ortiqcha belgilar yoki bo‘sh joy qo‘shilmaganini tekshiring.
*Verification:* Secret qiymati boshidan oxirigacha to‘liq shaxsiy kalit blokidan iborat bo‘ladi.


3. **Kalit fayl yo‘li, ruxsati (600) va SSH_USER mosligini tekshiring:** Workflow .yml fayli.
Workflow step'ida shaxsiy kalit yozilayotgan fayl nomi va `ssh -i` yo‘li bir xil ekanini tekshiring (masalan, `~/.ssh/id_ed25519`), `chmod 600 ~/.ssh/id_ed25519` chaqirilganini ko‘ring va `ssh` buyrug‘idagi foydalanuvchi nomi (`$SSH_USER`) serverdagi `authorized_keys` joylashgan foydalanuvchi bilan mos kelishiga ishonch hosil qiling.
*Verification:* Workflow qayta ishga tushirilganda `Permission denied (publickey)` o‘rniga SSH ulanish o‘tadi va keyingi buyruqlar bajariladi.

GitHub Actions deploy uchun **Ed25519** formatida yangi SSH kalit juftini yaratish, uni serverdagi foydalanuvchiga ulash va GitHub secret'lariga joylash tartibi quyidagicha.

1. **Yangi id_ed25519 SSH kalit juftini yarating:** Lokal terminal.
```bash
ssh-keygen -t ed25519 -C "github-actions-deploy" -f ~/.ssh/github_deploy_ed25519 -N ""

```

Bu buyruq ikkita fayl yaratadi: shaxsiy kalit `~/.ssh/github_deploy_ed25519` va ochiq kalit `~/.ssh/github_deploy_ed25519.pub`. Kalitni faqat CI/CD uchun ishlatish maqsadida parolsiz (`-N ""`) yaratish qulay, lekin uni hech qachon repozitoriyaga qo‘shmang.
*Verification:* `~/.ssh/github_deploy_ed25519` va `~/.ssh/github_deploy_ed25519.pub` fayllari yaratiladi.


2. **Ochiq kalitni serverdagi ~/.ssh/authorized_keys ga qo‘shing:** Serverda (SSH_USER foydalanuvchi).
Avval lokal mashinada ochiq kalit matnini ko‘ring:

```bash
cat ~/.ssh/github_deploy_ed25519.pub

```

Chiqgan `ssh-ed25519 ... github-actions-deploy` satrini nusxalab, serverdagi deploy foydalanuvchisi (`SSH_USER`) nomidan `~/.ssh/authorized_keys` fayliga qo‘shing va huquqlarni sozlang:

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
echo "ssh-ed25519 AAAA... github-actions-deploy" >> ~/.ssh/authorized_keys
sort -u ~/.ssh/authorized_keys -o ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys

```

*Verification:* Serverda `~/.ssh` ruxsati `700`, `authorized_keys` ruxsati `600` bo‘ladi va fayl ichida yangi ochiq kalit satri ko‘rinadi.


3. **:** GitHub Repo -.
Settings -> Secrets and variables -> Actions" title="Kalit va server ma'lumotlarini GitHub Secrets'ga saqlang">
Lokal terminalda **shaxsiy kalit** (`~/.ssh/github_deploy_ed25519`) mazmunini ko‘ring:

```bash
cat ~/.ssh/github_deploy_ed25519

```

Butun blokni (`-----BEGIN OPENSSH PRIVATE KEY-----` dan `-----END OPENSSH PRIVATE KEY-----` gacha) nusxalab, GitHub repozitoriyasida quyidagi secret'larni yarating:

* **`SSH_PRIVATE_KEY`** — `~/.ssh/github_deploy_ed25519` faylining to‘liq matni (`.pub` emas).
* **`SSH_HOST`** — server IP manzili yoki domeni.
* **`SSH_USER`** (agar secret sifatida saqlansa) — server foydalanuvchi nomi.
*Verification:* `Settings -> Secrets and variables -> Actions` ro‘yxatida `SSH_PRIVATE_KEY` va `SSH_HOST` ko‘rinadi.


4. **Kalit juftini lokal mashinada ssh -i bilan sinab ko‘ring:** Lokal tekshiruv.
```bash
ssh -i ~/.ssh/github_deploy_ed25519 -o IdentitiesOnly=yes deploy@SERVER_IP "echo connected"

```

Agar `connected` qaytsa, kalit serverda to‘g‘ri ulangan. Keyin workflow step'ida `SSH_PRIVATE_KEY` secret'i faylga yozilib (`chmod 600`), `ssh` orqali xuddi shu ulanish amalga oshiriladi; ish tugagach lokal test kalitni yoki keraksiz fayllarni tartibga soling.
*Verification:* Buyruq parol so‘ramasdan `connected` deb javob qaytaradi.
Quyida GitHub Actions workflow step'ida `SSH_PRIVATE_KEY` secret'ini xavfsiz faylga yozish (`chmod 600` bilan), `known_hosts` ni sozlash va `ssh` orqali ulanish namunasini keltiraman.

```yaml
      - name: Deploy over SSH
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_USER: ${{ secrets.SSH_USER }}
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
        run: |
          set -euo pipefail

          KEY_FILE="$(mktemp)"
          trap 'rm -f "$KEY_FILE"' EXIT

          chmod 600 "$KEY_FILE"
          printf "%s\n" "$SSH_PRIVATE_KEY" > "$KEY_FILE"

          mkdir -p ~/.ssh
          chmod 700 ~/.ssh
          ssh-keyscan -H "$SSH_HOST" >> ~/.ssh/known_hosts

          ssh -i "$KEY_FILE" -o IdentitiesOnly=yes "$SSH_USER@$SSH_HOST" \
            "echo 'Connected to $SSH_HOST as $SSH_USER'"

```

### Xavfsizlik va ishonchlilik jihatlari

* **`mktemp` va `trap ... EXIT`:** Kalit `RUNNER_TEMP` ichida vaqtinchalik faylga yoziladi va step tugashi bilan (hatto buyruq xato bilan to‘xtasa ham) avtomatik o‘chiriladi; standart `~/.ssh/id_ed25519` faylini qayta yozmaydi.
* **`chmod 600 "$KEY_FILE"`:** OpenSSH shaxsiy kalit faylida boshqa foydalanuvchilarga o‘qish/yozish huquqi bo‘lsa ulanishni rad etadi, shuning uchun fayl yaratilgach darhol `600` o‘rnatiladi.
* **`printf "%s\n" "$SSH_PRIVATE_KEY"`:** Kalit oxirida yangi satr (`newline`) yo‘qolmasligini ta'minlaydi, aks holda OpenSSH `error in libcrypto` yoki noto‘g‘ri kalit xatosi berishi mumkin.
* **`set -euo pipefail` va `-o IdentitiesOnly=yes`:** Har qanday xatoda step darhol to‘xtaydi va `ssh` faqat ko‘rsatilgan `$KEY_FILE` ni ishlatadi.
* Quyida GitHub Actions SSH step'ida serverga ulanib, deploy buyruqlarini xavfsiz va tartibli bajarish uchun `.github/workflows/deploy.yml` (yoki sintez workflow ichidagi step) namunasi keltirilgan. Namuna `set -euo pipefail`, vaqtinchalik kalit fayli (`mktemp` + `trap`), `BatchMode=yes` hamda aniq loyiha katalogida tartibli buyruqlar ketma-ketligini ishlatadi.

```yaml
      - name: Deploy to server over SSH
        env:
          SSH_HOST: ${{ secrets.SSH_HOST }}
          SSH_USER: ${{ secrets.SSH_USER }}
          SSH_PRIVATE_KEY: ${{ secrets.SSH_PRIVATE_KEY }}
          APP_DIR: /opt/app
          SERVICE_NAME: backend-api
          DEPLOY_SHA: ${{ github.sha }}
        run: |
          set -euo pipefail

          KEY_FILE="$(mktemp)"
          trap 'rm -f "$KEY_FILE"' EXIT

          chmod 600 "$KEY_FILE"
          printf "%s\n" "$SSH_PRIVATE_KEY" > "$KEY_FILE"

          mkdir -p ~/.ssh
          chmod 700 ~/.ssh
          ssh-keyscan -H "$SSH_HOST" >> ~/.ssh/known_hosts

          ssh \
            -i "$KEY_FILE" \
            -o IdentitiesOnly=yes \
            -o BatchMode=yes \
            "$SSH_USER@$SSH_HOST" \
            "APP_DIR='$APP_DIR' SERVICE_NAME='$SERVICE_NAME' DEPLOY_SHA='$DEPLOY_SHA' bash -s" <<'EOF'
set -euo pipefail

cd "$APP_DIR"
git fetch --all --prune
git checkout main
git pull --ff-only origin main

# Masalan, virtual muhit yoki servisni qayta ishga tushirish:
if [ -d "venv" ]; then
  ./venv/bin/pip install -r backend/requirements.txt
fi

systemctl restart "$SERVICE_NAME"
systemctl is-active --quiet "$SERVICE_NAME"
echo "Deployed commit $DEPLOY_SHA for $SERVICE_NAME"
EOF

```

### Tartibli va xavfsiz deploy qoidalari

* **`<<'EOF'` (qo‘shtirnoqli `EOF`) va `bash -s`:** Masofaviy skript matni lokal shell'da emas, balki bevosita serverdagi `bash` ga uzatiladi; qiymatlar (`APP_DIR`, `SERVICE_NAME`, `DEPLOY_SHA`) esa xavfsiz tarzda muhit o‘zgaruvchisi sifatida yuboriladi.
* **`BatchMode=yes`:** Agar kalit yoki autentifikatsiyada muammo chiqsa, `ssh` interaktiv parol/prompt kutib osilib qolmasdan darhol xato bilan tugaydi.
* **Har bir qadamni tekshirish (`set -euo pipefail`):** `git pull` yoki `systemctl restart` xato bersa, keyingi buyruqlar davom etmaydi va GitHub Actions run'i muvaffaqiyatsiz (`failed`) deb belgilanadi.
* **Katalog va servisni aniq ko‘rsatish:** Buyruqlar ixtiyoriy papkada emas, aniq `$APP_DIR` ichida bajariladi va `systemctl is-active --quiet` orqali servisning ishga tushgani tekshiriladi.
* GitHub Actions deploy foydalanuvchisi (`SSH_USER`, masalan `deploy`) serverda `systemctl` buyruqlarini parolsiz bajarishi uchun `/etc/sudoers.d/` katalogida alohida `NOPASSWD` qoidasi qo‘shish kerak. Xavfsizlik uchun foydalanuvchiga faqat kerakli servis buyruqlariga ruxsat berish ma’qul.

1. **/etc/sudoers.d/ da parolsiz systemctl qoidasini yarating:** Serverda (root yoki sudo huquqli sessiya).
Masalan, `deploy` foydalanuvchisi `backend-api` servisini qayta ishga tushira olishi va holatini tekshira olishi uchun `/etc/sudoers.d/deploy-service` faylini yarating (o‘z foydalanuvchi va servis nomingizga moslang):

```bash
cat <<'EOF' | sudo tee /etc/sudoers.d/deploy-service
deploy ALL=(root) NOPASSWD: /bin/systemctl restart backend-api, /bin/systemctl reload backend-api, /bin/systemctl status backend-api, /bin/systemctl is-active backend-api
EOF
sudo chmod 0440 /etc/sudoers.d/deploy-service

```

*Verification:* `/etc/sudoers.d/deploy-service` fayli yaratiladi va uning huquqlari `0440` bo‘ladi.


2. **Sintaksisni tekshiring va parolsiz ishlashini sinang:** Serverda (visudo).
`sudoers` faylida sintaksis xatosi bo‘lsa `sudo` butunlay ishlamay qolishi mumkin, shuning uchun avval tekshiring:

```bash
sudo visudo -c
sudo -u deploy sudo -n systemctl status backend-api

```

`-n` (`--non-interactive`) bayrog‘i parol so‘ralmasligini kafolatlaydi.
*Verification:* `visudo -c` xatosiz (`parsed OK`) javob qaytaradi va `sudo -n systemctl status ...` parol so‘ramasdan bajariladi.


3. **Deploy buyruqlarida sudo -n dan foydalaning:** Workflow yoki server skripti.
Serverdagi deploy buyruqlarida `systemctl` oldidan `sudo -n` yozing:

```bash
sudo -n systemctl restart "$SERVICE_NAME"
sudo -n systemctl is-active --quiet "$SERVICE_NAME"

```

Agar `docker` yoki boshqa servis ishlatilsa, `docker` guruhiga qo‘shish (`sudo usermod -aG docker deploy`) yoki kerakli binary yo‘lini (`/usr/bin/systemctl` yoki `/bin/systemctl` — `which systemctl` bilan tekshiring) aniq ko‘rsating.
*Verification:* GitHub Actions deploy step'i `sudo` parol kutmasdan yakunlanadi.
Serverda `systemctl` ning haqiqiy yo‘lini `which` yoki `command -v` orqali aniqlab, so‘ng o‘sha aniq yo‘lni `/etc/sudoers.d/` fayliga yozish kerak (chunki ba’zi tizimlarda `/bin/systemctl` va `/usr/bin/systemctl` turlicha yoki symlink bo‘lishi mumkin).

1. **systemctl binary yo‘lini aniqlang:** Serverda (SSH).
```bash
which systemctl
command -v systemctl
readlink -f "$(command -v systemctl)"

```

Masalan, javob `/usr/bin/systemctl` (yoki `/bin/systemctl`) chiqadi. `sudoers` qoidasida aynan shu yo‘ldan foydalaning.
*Verification:* Terminalda `/usr/bin/systemctl` yoki `/bin/systemctl` kabi to‘liq yo‘l chiqadi.


2. **Aniqlangan yo‘l bilan /etc/sudoers.d/ faylini yarating:** Serverda (root yoki sudo).
Quyidagi namunada `/usr/bin/systemctl` o‘rniga o‘zingizda chiqqan yo‘lni (`deploy` va `backend-api` o‘rniga o‘z foydalanuvchi va servis nomingizni) qo‘ying:

```bash
cat <<'EOF' | sudo tee /etc/sudoers.d/deploy-service
deploy ALL=(root) NOPASSWD: /usr/bin/systemctl restart backend-api, /usr/bin/systemctl reload backend-api, /usr/bin/systemctl status backend-api, /usr/bin/systemctl is-active backend-api
EOF
sudo chmod 0440 /etc/sudoers.d/deploy-service

```

*Verification:* `/etc/sudoers.d/deploy-service` fayli yaratiladi va `0440` huquqiga ega bo‘ladi.


3. **Sintaksisni va parolsiz ishlashini tekshiring:** Serverda (visudo).
```bash
sudo visudo -c
sudo -u deploy sudo -n systemctl is-active backend-api

```

*Verification:* `visudo -c` xatosiz yakunlanadi va `deploy` foydalanuvchisi parol so‘ramasdan `systemctl is-active` natijasini qaytaradi.
GitHub Actions deploy paytida serverda `docker` (va `docker compose`) buyruqlarini parolsiz bajarishning eng keng tarqalgan va qulay usuli deploy foydalanuvchisini (`SSH_USER`, masalan `deploy`) `docker` guruhiga qo‘shishdir. E'tiborda tuting: `docker` guruhiga a'zo bo‘lish amalda `root` darajasiga yaqin imkoniyat beradi, shuning uchun bu foydalanuvchining SSH kaliti xavfsiz saqlanishi kerak.

1. **Deploy foydalanuvchisini docker guruhiga qo‘shing:** Serverda (root yoki sudo).
```bash
sudo usermod -aG docker deploy

```

(`deploy` o‘rniga o‘zingizning `SSH_USER` foydalanuvchi nomingizni yozing.)
*Verification:* `id deploy` buyrug‘i natijasida `docker` guruhi ro‘yxatda ko‘rinadi.


2. **Guruh o‘zgarishini faollashtiring va parolsiz ishlashini tekshiring:** Serverda (SSH sessiya).
Mavjud SSH sessiyada guruh a'zoligi darhol yangilanmasligi mumkin. Yangi sessiya oching yoki joriy shell'da `newgrp docker` buyrug‘ini berib tekshiring:

```bash
newgrp docker
docker ps

```

Agar `docker ps` parolsiz va `permission denied` xatosisiz natija qaytarsa, sozlama ishlagan.
*Verification:* `docker ps` va `docker compose version` buyruqlari parol so‘ramasdan, xatosiz bajariladi.


3. **Workflow step'ida docker buyruqlarini ishlating:** GitHub Actions workflow.
Foydalanuvchi `docker` guruhida bo‘lgach, deploy skriptida `sudo` ishlatmasdan to‘g‘ridan-to‘g‘ri `docker` yoki `docker compose` chaqirish mumkin:

```bash
cd "$APP_DIR"
docker compose pull
docker compose up -d --remove-orphans
docker compose ps

```

*Verification:* GitHub Actions deploy step'i `permission denied` yoki parol so‘rovisiz yakunlanadi va konteynerlar ishga tushadi.
Serverda `docker compose` ishlamasa yoki xato bersa, avval plagin (`docker compose`) o‘rnatilganmi, `docker` servisi ishlayaptimi va `compose.yml` / `docker-compose.yml` faylida xato bormi — shularni ketma-ket tekshiring.

1. **docker compose mavjudligi va Docker daemon holatini tekshiring:** Serverda (SSH).
```bash
docker compose version
sudo systemctl status docker --no-pager

```

Agar `docker compose: command not found` chiqsa, Compose plagini o‘rnatilmagan yoki `PATH` da yo‘q; `docker` servisi to‘xtab qolgan bo‘lsa, `sudo systemctl start docker` bilan ishga tushiring.
*Verification:* `docker compose version` versiya raqamini qaytaradi va `docker` servisi `active (running)` holatda ko‘rinadi.


2. **/var/run/docker.sock ruxsatini va docker guruhini tekshiring:** Serverda (SSH_USER foydalanuvchi).
```bash
id
docker ps

```

Agar `permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock` chiqsa, foydalanuvchi `docker` guruhida emas (`sudo usermod -aG docker "$USER"` va yangi sessiya ochish kerak).
*Verification:* `docker ps` buyrug‘i `permission denied` xatosiz konteynerlar ro‘yxatini chiqaradi.


3. **To‘g‘ri katalogda ekaningizni va compose fayl sintaksisini tekshiring:** Loyiha papkasida.
```bash
cd /opt/app
ls -la docker-compose.yml compose.yml 2>/dev/null || true
docker compose config

```

Ko‘p hollarda buyruq noto‘g‘ri papkada chaqiriladi (`no configuration file provided: not found`) yoki YAML indentation / env o‘zgaruvchisi xatosi chiqadi.
*Verification:* `docker compose config` xatosiz yakunlanadi va yakuniy konfiguratsiyani ko‘rsatadi.


4. **Aniq xato logini olib, port yoki image muammosini aniqlang:** Serverda.
```bash
docker compose up -d
docker compose logs --tail=50

```

Agar `bind: address already in use` chiqsa, port band; `pull access denied` yoki tarmoq xatosi chiqsa, registry/image yoki internet ulanishini tekshiring.
*Verification:* `docker compose ps` da konteynerlar `Up` (yoki `running`) holatda ko‘rinadi.
`docker compose: command not found` xatosi serverda Docker CLI Compose plaginini (`docker-compose-plugin`) topolmayotganini bildiradi. Avval plagin yoki eski `docker-compose` o‘rnatilgan-o‘rnatilmaganini tekshiring, keyin kerak bo‘lsa o‘rnating.

1. **Docker CLI plagin papkalari va docker-compose ni tekshiring:** Serverda (SSH).
```bash
docker --version
ls -la /usr/libexec/docker/cli-plugins/ ~/.docker/cli-plugins/ 2>/dev/null || true
which docker-compose || true

```

Agar `docker-compose-plugin` katalogda yo‘q bo‘lsa, plagin o‘rnatilmagan.
*Verification:* `docker --version` Docker versiyasini ko‘rsatadi; `cli-plugins` ichida `docker-compose` fayli bor-yo‘qligi aniqlanadi.


2. **Rasmiy Docker omboridan docker-compose-plugin ni o‘rnating:** Ubuntu / Debian serverda (apt).
Agar server Ubuntu yoki Debian bo‘lsa, quyidagi buyruqlar bilan `docker-compose-plugin` paketini o‘rnating:

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/$(. /etc/os-release && echo "$ID")/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/$(. /etc/os-release && echo "$ID") \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-compose-plugin

```

*Verification:* `docker compose version` buyrug‘i `Docker Compose version v2...` kabi natija qaytaradi.


3. **Deploy foydalanuvchisi bilan docker compose ni sinab ko‘ring:** Serverda (SSH_USER foydalanuvchi).
```bash
docker compose version
docker compose config --quiet && echo "Compose OK"

```

*Verification:* Buyruq xatosiz (`exit code 0`) bajariladi va `Compose OK` ko‘rinadi.
Serveringiz **AlmaLinux**, **CentOS Stream / RHEL** yoki **Alpine Linux** bo‘lsa, `docker compose` plaginini distributiv paket menejeri (`dnf` yoki `apk`) orqali o‘rnatish mumkin. Quyida har biri uchun qisqa va aniq tartib keltirilgan.

1. **Docker omborini qo‘shib, docker-compose-plugin ni o‘rnating:** AlmaLinux / CentOS Stream (dnf).
```bash
sudo dnf -y install dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker

```

(Agar tizimda `podman` o‘rnatilgan bo‘lsa, ziddiyat chiqmasligi uchun avval tekshiring yoki olib tashlang.)
*Verification:* `docker compose version` buyrug‘i Compose versiyasini chiqaradi va `systemctl is-active docker` `active` qaytaradi.


2. **community ombori orqali docker-cli-compose ni o‘rnating:** Alpine Linux (apk).
`/etc/apk/repositories` faylida `community` ombori faol (izoh belgisi `#` olib tashlangan) ekaniga ishonch hosil qiling, so‘ng o‘rnating:

```bash
apk update
apk add docker docker-cli docker-cli-compose
rc-update add docker default
/etc/init.d/docker start

```

*Verification:* `docker compose version` buyrug‘i plagin versiyasini ko‘rsatadi va `/etc/init.d/docker status` ishlayotganini bildiradi.


3. **Deploy foydalanuvchisini docker guruhiga qo‘shing va tekshiring:** Deploy foydalanuvchisi (SSH_USER).
```bash
sudo usermod -aG docker "$USER"

```

(Alpine'da `adduser <foydalanuvchi> docker` ishlatiladi.) Yangi sessiya ochib tekshiring:

```bash
docker compose version
docker compose config --quiet && echo "Ready for CI/CD"

```

*Verification:* `docker compose version` va `docker compose config --quiet` parol so‘ramasdan, `0` exit code bilan yakunlanadi.
AlmaLinux yoki CentOS (yoki boshqa RHEL-asosli distributiv) serverida `dnf` orqali `docker-compose-plugin` o‘rnatishda repozitoriya yoki GPG kalit xatosi chiqsa, sababi ko‘pincha noto‘g‘ri/eski `.repo` manzili, keshlangan buzilgan metadata, `dnf` versiyasidagi (`DNF4` va `DNF5`) buyruq farqi yoki GPG kalitning import qilinmaganligida bo‘ladi.

1. **Eski/noto‘g‘ri Docker repo faylini tozalang va dnf keshini yangilang:** Serverda (SSH).
Noto‘g‘ri URL bilan qo‘shilgan repo yoki eskirgan metadata `404` yoki `Cannot download repomd.xml` xatosini keltirib chiqaradi. Avval eski faylni olib tashlab, keshni tozalang:

```bash
sudo rm -f /etc/yum.repos.d/docker-ce*.repo
sudo dnf clean all
sudo rm -rf /var/cache/dnf/*

```

*Verification:* `/etc/yum.repos.d/` ichida eski `docker-ce` `.repo` fayli qolmaydi va `sudo dnf clean all` xatosiz yakunlanadi.


2. **To‘g‘ri repozitoriyani qo‘shing (DNF4 yoki DNF5 ga mos) va GPG kalitni import qiling:** Serverda (SSH).
Agar tizimingizda `dnf --version` **DNF5** (masalan, AlmaLinux 10) ko‘rsatsa:

```bash
sudo dnf config-manager addrepo --from-repofile=https://download.docker.com/linux/centos/docker-ce.repo

```

Agar **DNF4** (masalan, AlmaLinux 9) bo‘lsa, avval `dnf-plugins-core` o‘rnating va quyidagini bajaring:

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

```

Keyin Docker'ning rasmiy GPG kalitini import qilib, metadata keshini yarating:

```bash
sudo rpm --import https://download.docker.com/linux/centos/gpg
sudo dnf makecache

```

*Verification:* `dnf repolist` ro‘yxatida `docker-ce-stable` ko‘rinadi va `sudo dnf makecache` xatosiz tugaydi.


3. **docker-compose-plugin va Docker paketlarini o‘rnating:** Serverda (SSH).
```bash
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
docker compose version

```

*Verification:* `docker compose version` buyrug‘i Compose versiyasini chiqaradi va `systemctl is-active docker` `active` qaytaradi.
`dnf install` paytida **GPG check** yoki **GPG key** tekshiruvida xato chiqsa, sababi ko‘pincha Docker'ning imzolash kaliti (GPG key) tizimga import qilinmaganida, eski/buzilgan metadata keshida yoki noto‘g‘ri `.repo` faylida bo‘ladi. Kalitni qabul qilishda Docker RPM kalitining fingerprint'i `060A 61C5 1B55 8A7F 742B 77AA C52F EB6B 621E 9F35` ga mos kelishini tekshiring.

1. **Eski docker-ce .repo faylini tozalang va dnf keshini yangilang:** Serverda (SSH).
```bash
sudo rm -f /etc/yum.repos.d/docker-ce*.repo
sudo dnf clean all
sudo rm -rf /var/cache/dnf/*

```

*Verification:* `/etc/yum.repos.d/` ichida eski `docker-ce` fayli qolmaydi va `sudo dnf clean all` xatosiz yakunlanadi.


2. **Rasmiy Docker omborini qo‘shing va GPG kalitni import qiling:** Serverda (SSH).
Agar `dnf --version` **DNF5** bo‘lsa:

```bash
sudo dnf config-manager addrepo --from-repofile=https://download.docker.com/linux/centos/docker-ce.repo

```

Agar **DNF4** bo‘lsa:

```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

```

Keyin Docker'ning GPG kalitini import qilib, metadata keshini yangilang:

```bash
sudo rpm --import https://download.docker.com/linux/centos/gpg
sudo dnf makecache

```

*Verification:* `dnf repolist` ro‘yxatida `docker-ce-stable` ko‘rinadi va `sudo dnf makecache` xatosiz tugaydi.


3. **docker-compose-plugin ni o‘rnating va versiyasini tekshiring:** Serverda (SSH).
```bash
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
docker compose version

```

*Verification:* `docker compose version` buyrug‘i Compose versiyasini chiqaradi va `systemctl is-active docker` `active` qaytaradi.
`sudo rpm --import [https://download.docker.com/linux/centos/gpg](https://download.docker.com/linux/centos/gpg)` buyrug‘ida tarmoq yoki HTTPS xatosi chiqsa, sababi ko‘pincha serverdan `download.docker.com` ga to‘g‘ridan-to‘g‘ri HTTPS ulanishda muammo borligi (masalan, DNS, TLS/sertifikat, proxy yoki firewall/bloklash) bo‘ladi. Avval `curl` orqali ulanishni tekshirib, kalitni faylga yuklab olib, keyin `rpm --import` bilan import qilish qulay.

1. **curl orqali HTTPS ulanishni va xato kodini tekshiring:** Serverda (SSH).
```bash
curl -I -v https://download.docker.com/linux/centos/gpg

```

Agar DNS xatosi (`Could not resolve host`), vaqt tugashi (`Connection timed out`) yoki SSL/TLS sertifikat xatosi chiqsa, tarmoq, proxy yoki sertifikat sozlamasida muammo bor.
*Verification:* Agar ulanish ishlasa, `HTTP/2 200` (yoki `HTTP/1.1 200`) javobi va PGP kalit matni ko‘rinadi.


2. **Kalitni vaqtinchalik faylga yuklab oling va rpm --import bilan o‘rnating:** Serverda (SSH).
```bash
curl -fsSL https://download.docker.com/linux/centos/gpg -o /tmp/docker.gpg
sudo rpm --import /tmp/docker.gpg
rm -f /tmp/docker.gpg

```

Agar serverda korporativ proxy yoki o‘zining CA sertifikati bo‘lsa, `HTTPS_PROXY` o‘zgaruvchisi yoki `/etc/pki/ca-trust/source/anchors/` sertifikatlarini tekshiring.
*Verification:* `rpm -q gpg-pubkey --qf '%{NAME}-%{VERSION}-%{RELEASE} %{SUMMARY}\n' | grep -i docker` buyrug‘i import qilingan Docker kalitini ko‘rsatadi.


3. **DNS, soat va .repo ichidagi gpgkey manzilini tekshiring:** Serverda (SSH).
TLS sertifikat tekshiruvi ba’zan server tizim vaqti noto‘g‘ri bo‘lganda ham xato beradi (`date -u` bilan tekshiring). Shuningdek, `/etc/yum.repos.d/docker-ce.repo` ichidagi `gpgkey` satri ham `[https://download.docker.com/linux/centos/gpg](https://download.docker.com/linux/centos/gpg)` ga ishora qilishiga ishonch hosil qiling:

```bash
date -u
grep -n "gpgkey" /etc/yum.repos.d/docker-ce.repo

```

*Verification:* Server vaqti joriy sanaga mos keladi va `sudo dnf makecache` xatosiz bajariladi.
`curl` yoki `rpm --import` paytida SSL/TLS sertifikat xatosi (`SSL certificate problem`, `unable to get local issuer certificate`, `certificate has expired` yoki `certificate is not yet valid`) chiqsa, sababi ko‘pincha server tizim vaqti noto‘g‘ri bo‘lishi, CA sertifikat paketi eskirgani/yo‘qligi yoki tarmoqda TLS ulanishni tutib qoluvchi proxy/firewall bo‘lishida.

1. **Tizim vaqti va sanasini tekshiring:** Serverda (SSH).
TLS sertifikatlar muddati tekshirilganda soat yoki yil noto‘g‘ri bo‘lsa, haqiqiy sertifikat ham xato beradi:

```bash
date -u
timedatectl status

```

Agar vaqt noto‘g‘ri bo‘lsa, NTP sinxronizatsiyasini yoqing:

```bash
sudo timedatectl set-ntp true

```

*Verification:* `date -u` joriy sana va vaqtni ko‘rsatadi, `timedatectl status` da `System clock synchronized: yes` ko‘rinadi.


2. **CA sertifikat paketini yangilang va ca-trust ni qayta yig‘ing:** Serverda (SSH).
AlmaLinux / CentOS / RHEL tizimlarida ildiz sertifikatlar `ca-certificates` paketida saqlanadi:

```bash
sudo dnf install -y ca-certificates
sudo update-ca-trust extract
curl -I https://download.docker.com/linux/centos/gpg

```

*Verification:* `update-ca-trust extract` xatosiz yakunlanadi va `curl -I` sertifikat xatosiz `HTTP/2 200` qaytaradi.


3. **Proxy yoki o‘zining CA sertifikati bor-yo‘qligini tekshiring:** Serverda (SSH).
Agar tarmoqda proxy yoki TLS inspect qiluvchi qurilma bo‘lsa, `curl -v` orqali qaysi sertifikat zanjiri (`issuer`) qaytayotganini ko‘ring:

```bash
curl -v https://download.docker.com/linux/centos/gpg 2>&1 | grep -E "issuer:|SSL certificate|error:"

```

Agar tashkilotning ichki CA sertifikati ishlatilsa, `.crt`/`.pem` faylni `/etc/pki/ca-trust/source/anchors/` ga qo‘yib, `sudo update-ca-trust extract` bajaring. (`curl -k` faqat vaqtinchalik sinov uchun; doimiy yechim emas.)
*Verification:* `curl -fsSL [https://download.docker.com/linux/centos/gpg](https://download.docker.com/linux/centos/gpg) -o /tmp/docker.gpg && sudo rpm --import /tmp/docker.gpg && rm -f /tmp/docker.gpg` xatosiz bajariladi.
