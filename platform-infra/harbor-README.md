# Harbor registry (ArgoCD app)

App ของ Harbor registry ในคลัสเตอร์ `192.168.1.51` — chart `harbor` (helm.goharbor.io) + values จาก repo นี้
รหัส admin จาก Vault ผ่าน External Secrets Operator

| ไฟล์ | หน้าที่ |
|---|---|
| `argocd/apps/07-harbor.yaml` | ArgoCD Application (root app สร้างให้อัตโนมัติ) |
| `helm-values/harbor-values.yaml` | chart values: ingress, storage, image pin v2.16.0 |
| `manifests/harbor/secret-store.yaml` | SecretStore ชี้ Vault mount `harbor` |
| `manifests/harbor/external-secret.yaml` | ExternalSecret → Secret `harbor-admin` |

> ไม่มีไฟล์ `.md` ใน `manifests/harbor/` เพราะ ArgoCD อ่านทุกไฟล์ใน path นั้นเป็น manifest

## สถานะปัจจุบัน

- Harbor ติดตั้ง **เคียงข้าง** `registry:2` เดิมใน ns `registry` ไม่ได้แทนที่
- workload ที่ยังดึงจาก `registry.registry.svc.cluster.local:5000` ไม่ได้รับผลกระทบ
- ไม่มี cert จนกว่า DNS record จะมี (cert-manager ออกให้ผ่าน DNS-01)

## ต้องทำก่อน merge / sync (ครั้งเดียว)

### 1. DNS

Cloudflare: `harbor.tarchunk.win` → A `192.168.1.101` แบบ **Proxy off (เมฆเทา)** เหมือน `n8n.tarchunk.win`

- เปิด proxy แล้ว push image เกิน ~100 MB จะพัง (limit ของ CF free)
- DNS-01 ของ cert-manager ต้องการแค่ record มีอยู่ ไม่ต้องให้ host เข้าถึงจากอินเทอร์เน็ต
- kubelet ทุก node ต้อง resolve ได้: `getent hosts harbor.tarchunk.win` จาก master

### 2. Vault (mount + policy + role)

```bash
export VAULT_ADDR=http://192.168.1.102:8200
export VAULT_TOKEN=$(cat ~/.vault-token)   # บน master

vault secrets enable -path=harbor kv-v2
vault kv put harbor/admin password='<รหัส admin ที่ต้องการ>'

vault policy write harbor-eso - <<'EOF'
path "harbor/data/admin"     { capabilities = ["read"] }
path "harbor/metadata/admin" { capabilities = ["read"] }
EOF

vault write auth/kubernetes/role/external-secrets-registry \
  bound_service_account_names=external-secrets \
  bound_service_account_namespaces=external-secrets \
  policies=harbor-eso ttl=24h
```

role name ต้องตรงกับ `spec.provider.vault.auth.kubernetes.role` ใน `secret-store.yaml`

### 3. ตรวจหลัง sync

```bash
kubectl -n registry get externalsecret,secret harbor-admin    # READY=True, SecretSynced
kubectl -n registry get pods                                  # ครั้งแรก 3-5 นาที (trivy ดึง vuln DB)
kubectl -n registry get certificate,secret harbor-tls
curl -s https://harbor.tarchunk.win/api/v2.0/systeminfo | head -c 200
kubectl -n argocd get app harbor -o jsonpath='{.status.sync.status} {.status.health.status}'
```

## หมายเหตุการออกแบบ

- **repo นี้เป็น public → ไม่มี secret ใน git เลย** มีแค่รหัส admin ที่อยู่ใน Vault
- chart นี้ generate ค่าสุ่มทุกครั้งที่ render: `core.secret`, `CSRF_KEY`, `JOBSERVICE_SECRET`,
  `REGISTRY_HTTP_SECRET`, htpasswd (salt ต่างกันทุกครั้ง), token CA (`genCA`) และ checksum annotation
  ของ pod ที่คำนวณจาก secret เหล่านั้น
  ถ้าไม่กลบ ArgoCD จะเห็น diff ทุก sync → `selfHeal` apply → pod restart วน
  จึงใช้ `ignoreDifferences` ใน Application กลบ `/data` ของ Secret และ checksum annotation ที่เกี่ยวข้อง
  - ผลข้างเคียง: แก้ Secret พวกนี้ด้วยมือแล้ว ArgoCD จะไม่ revert ให้ (ESO ยังจัดการ `harbor-admin` เอง)
  - ต้องการ rotate internal secret: `kubectl -n registry delete secret <name>` แล้ว sync ใหม่
- image ทุกตัว pin `v2.16.0` ทั้งที่ chart 1.19.4 ประกาศ appVersion 2.15.4 — ถ้าอยากได้ combo ที่ upstream
  ทดสอบเต็ม ให้เปลี่ยน tag ทั้งไฟล์เป็น `v2.15.4`
- ย้ายโดเมน: แก้ `externalURL` + `expose.ingress.hosts.core` + DNS พร้อมกัน (`externalURL` ไม่รองรับ path)
