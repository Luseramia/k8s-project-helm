# work-order — Vite static FE

ซอร์สโค้ด + Dockerfile: https://github.com/Luseramia/work-order

- nginx (unprivileged, port 8080) เสิร์ฟ static + proxy `/api` →
  `jira-due-backend.jira-due.svc.cluster.local:3000` (in-cluster, โดเมนเดียว ไม่ติด CORS)
- ingress: `https://work-order.tarchunk.win` (nginx + cert-manager `letsencrypt-dns01`)

## Setup ครั้งแรก

```bash
# build + push image (รันจาก root ของโปรเจกต์ work-order)
TAG=1
docker build -t registry.registry.svc.cluster.local:5000/work-order:$TAG .
docker push registry.registry.svc.cluster.local:5000/work-order:$TAG

# commit ขึ้น git แล้วสร้าง ArgoCD Application
kubectl apply -f argocd-app.yaml
```

ออก version ใหม่: build/push tag ใหม่ → แก้เลข tag ใน `deployment.yaml` → commit → ArgoCD sync เอง
