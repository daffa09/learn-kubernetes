# Belajar Kubernetes ☸️

Repositori ini dibuat sebagai dokumentasi pembelajaran Kubernetes (K8s) mengikuti materi dari channel YouTube **Programmer Zaman Now**.

## 📝 Deskripsi Project
Project ini berisi kumpulan file manifest YAML yang mempraktikkan berbagai fitur dan sumber daya (resources) yang ada di dalam Kubernetes. Setiap file merepresentasikan konsep tertentu dalam orkestrasi container.

## 📂 Struktur & Materi Belajar

Berikut adalah pemetaan file berdasarkan materi yang dipelajari:

### 1. Dasar Pod
- **`pod.yaml`**: Membuat Pod sederhana (unit terkecil di K8s).
- **`pod-with-label.yaml`**: Menambahkan label pada Pod untuk identifikasi.
- **`pod-with-annotation.yaml`**: Menambahkan annotation (metadata tambahan).
- **`pod-with-probe.yaml`**: Menambahkan *Liveness* dan *Readiness* Probe untuk mengecek kesehatan container.
- **`multi-container-pod.yaml`**: Satu Pod yang berisi lebih dari satu container.

### 2. Controller & Replikasi
- **`pod-rc.yaml`**: Menggunakan *Replication Controller* (Legacy) untuk menjaga jumlah Pod.
- **`pod-rs-match-expression.yaml`**: Menggunakan *Replica Set* dengan *label selector* yang lebih canggih.
- **`deployment.yaml`**: Menggunakan *Deployment* untuk manajemen Pod yang lebih modern (update & rollback).
- **`pod-daemon-set.yaml`**: Menggunakan *Daemon Set* (menjalankan satu Pod di setiap Node).
- **`statefulset.yaml`**: Menggunakan *Stateful Set* untuk aplikasi stateful (database, dll).
- **`job-nodejs.yaml`**: Menjalankan task yang berjalan sekali sampai selesai (*Job*).
- **`cronjob-nodejs.yaml`**: Menjalankan task secara terjadwal (*CronJob*).

### 3. Service & Networking (Akses Aplikasi)
- **`service-example.yaml`**: Contoh dasar Service.
- **`service-nginx.yaml`**: Service tipe *ClusterIP* (internal akses).
- **`service-nginx-nodeport.yaml`**: Service tipe *NodePort* (ekspos port di setiap node).
- **`service-with-loadbalancer.yaml`**: Service tipe *LoadBalancer* (biasanya untuk cloud provider).
- **`service-with-ingress.yaml`**: Menggunakan *Ingress* untuk routing HTTP/HTTPS.

### 4. Konfigurasi Aplikasi (Config & Secret)
- **`environtment-variabel.yaml`**: Menginject env vars langsung di manifest.
- **`configmap.yaml`**: Menyimpan konfigurasi terpisah dari image (*ConfigMap*).
- **`secret.yaml`**: Menyimpan data sensitif seperti password/token (*Secret*).
- **`downward-api.yaml`**: Pod mengakses informasi dirinya sendiri (metadata) via file/env.

### 5. Storage (Penyimpanan)
- **`volume.yaml`**: Dasar penggunaan volume (emptydir, hostpath).
- **`sharing-volume.yaml`**: Berbagi volume antar container dalam satu Pod.
- **`persistent-volume.yaml`**: Manajemen penyimpanan permanen (*Persistent Volume* & *PVC*).

### 6. Resource Management & Scaling
- **`resources.yaml`**: Mengatur limit CPU dan Memory (*Resource Quota*).
- **`horizontal-pod-autoscaler.yaml`**: Scaling otomatis jumlah Pod berdasarkan load CPU/Memory (*HPA*).
- **`pod-node-selector.yaml`**: Menentukan di node mana Pod harus berjalan.

## 🚀 Cara Menjalankan

Pastikan kamu sudah menginstall `kubectl` dan `minikube` (atau cluster k8s lainnya).

1. **Jalankan Cluster** (contoh pakai Minikube):
   ```bash
   minikube start
   ```

2. **Deploy Manifest**:
   Pilih file yang ingin dijalankan, misalnya `pod.yaml`.
   ```bash
   kubectl apply -f pod.yaml
   ```

3. **Cek Status**:
   ```bash
   kubectl get pods
   kubectl get deployments
   kubectl get services
   ```

4. **Hapus Resource**:
   ```bash
   kubectl delete -f pod.yaml
   ```

## 📚 Sumber Belajar
- **YouTube**: [Programmer Zaman Now - Belajar Kubernetes](https://www.youtube.com/@ProgrammerZamanNow)
