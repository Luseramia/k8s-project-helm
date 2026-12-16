# screen-lineage (Kubernetes)

เว็บอ่านเอกสาร "ที่มาตัวเลขบนหน้าจอ" (ชิ้นความรู้ที่ติด tag `data-lineage`) โดยอ่านฐานข้อมูลของ Agent Hub Work ตรง ไม่เรียก API ของ Agent Hub

- **วิธี deploy:** manifest ธรรมดา แบบเดียวกับ `agent-hub-work/` โดย Jenkins build image แล้ว commit tag ใหม่ลงโฟลเดอร์นี้ จากนั้น Argo CD sync ให้
- **โค้ด, Dockerfile และ Jenkinsfile:** อยู่ใน repo `screen-lineage`

## รูปแบบการรัน

| รายการ | ค่า |
|---|---|
| Namespace | `screen-lineage` |
| Image | `registry.registry.svc.cluster.local:5000/screen-lineage:<build>` (tag `bootstrap` ใช้ได้แค่ก่อน Jenkins รันครั้งแรก) |
| พอร์ต | 7878 · Service `screen-lineage` (ClusterIP) |
| สาธารณะ | `https://screen-lineage.tarchunk.win` **ไม่มี login** |
| Probe | `/healthz` (ไม่แตะฐาน) |
| สิทธิ์ | uid 65532, root filesystem อ่านอย่างเดียว, ไม่มี service account token |

ที่เปิดโดยไม่มี login เป็นการตัดสินใจของเจ้าของระบบ ใครมีลิงก์ก็อ่านเอกสาร `data-lineage` ได้ทุกชิ้น ซึ่งรวมชื่อตาราง คอลัมน์ และสูตรของ ERP ส่วนชิ้นความรู้ที่ไม่ได้ติด tag นี้ เว็บไม่แสดง แม้จะเปิดด้วย slug ตรงๆ

## ฐานข้อมูล

ใช้ฐานของ Agent Hub Work ตัวเดียวกับที่ `agent-hub-work-secrets` ชี้อยู่ ให้สร้าง role อ่านอย่างเดียวแยกไว้ ห้ามใช้ user `agent_hub`

```sql
CREATE ROLE screen_lineage LOGIN PASSWORD '<password>';
GRANT CONNECT ON DATABASE <agent hub work db> TO screen_lineage;
GRANT USAGE ON SCHEMA public TO screen_lineage;
GRANT SELECT ON knowledge, knowledge_versions, projects TO screen_lineage;
```

- **`pg_hba.conf`:** ต้องยอมให้ IP ของ node ใน cluster ต่อเข้า role นี้ได้
- **SSL:** แอปต่อแบบไม่เข้ารหัส (`NoTls`) ถ้าฐานบังคับ SSL ต้องแก้โค้ดก่อน

## Secret

ใช้ Vault path เดียวกับ agent-hub และ role `external-secrets-agent-hub` ตัวเดิม

```bash
vault kv put agent-hub/screen-lineage \
  database_url="postgres://screen_lineage:<password>@<host>:5432/<agent hub work db>?connect_timeout=5"
```

ถ้า policy `agent-hub-read` ไม่ครอบคลุม path นี้ ให้เพิ่มสิทธิ์อ่านก่อน

## ติดตั้งครั้งแรก

1. สร้าง DNS `screen-lineage.tarchunk.win` ใน Cloudflare
2. สร้าง role ในฐานข้อมูล และใส่ `database_url` ใน Vault (2 หัวข้อด้านบน)
3. push repo `screen-lineage` ขึ้น GitHub (`Luseramia/screen-lineage` branch `main` ตามที่ Jenkinsfile อ้าง)
4. merge โฟลเดอร์นี้และ `argocd/screen-lineage.yaml` เข้า `main`
5. เตรียม namespace และ secret ก่อน Argo sync:

   ```bash
   kubectl apply -f screen-lineage/namespace.yaml -f screen-lineage/secret-store.yaml -f screen-lineage/external-secret.yaml
   kubectl -n screen-lineage wait --for=condition=Ready externalsecret/screen-lineage-secrets --timeout=120s
   ```

6. สร้าง Pipeline job ใน Jenkins จาก SCM `Luseramia/screen-lineage` script path `Jenkinsfile` แล้วรันครั้งแรก เพื่อให้มี image และ tag จริงใน `deployment.yaml`
7. ลงทะเบียนแอปใน Argo CD:

   ```bash
   kubectl apply -f argocd/screen-lineage.yaml
   kubectl -n screen-lineage rollout status deployment/screen-lineage --timeout=5m
   ```

## ตรวจหลัง deploy

```bash
kubectl -n screen-lineage logs deployment/screen-lineage   # ต้องเห็น "อ่านจากฐานข้อมูล Agent Hub ตรง"
curl -s https://screen-lineage.tarchunk.win/healthz         # ok
```

ถ้าเปิดหน้าแล้วเจอ "ดึงเอกสารไม่สำเร็จ" รายละเอียดจะอยู่ใน log ของ Pod (เช่น ต่อฐานไม่ได้ หรือ role ไม่มีสิทธิ์)

## ย้อนกลับ

revert commit ที่เปลี่ยน tag ของ image แล้ว Argo CD จะ sync tag เดิมกลับมา ถ้าเปลี่ยน config หรือ secret ต้อง restart Deployment เอง
