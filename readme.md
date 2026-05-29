# Cloud Full-Stack Developer Portfolio Deployment

Proyek ini adalah implementasi deployment aplikasi full-stack Next.js ke infrastruktur cloud production dengan menerapkan best practice DevOps: Automasi CI/CD, Aspek Keamanan, Cloud Auto-Scaling, serta Real-time Monitoring & Logging.

## 🚀 Fitur & Kriteria Teknis Infrastruktur

### 1. CI/CD Pipeline & Deployment
* **Cloud Platform:** Vercel (Cloud Platforms as a Service) dengan arsitektur Serverless.
* **Pipeline Otomatis:** Terintegrasi langsung dengan GitHub. Setiap aktivitas `git push` pada branch `main` akan memicu webhook Vercel untuk melakukan tahapan *Automated Build* dan *Seamless Deployment* tanpa downtime.
* **Live URL:** [https://cloud-fullstack-deployment.vercel.app](https://cloud-fullstack-deployment.vercel.app)

### 2. Monitoring & Real-Time Logging
* **Infrastructure Logging:** Menggunakan **Vercel Logs** untuk menangkap application runtime events, log request, dan HTTP status code secara real-time untuk kebutuhan troubleshooting.
* **Dashboard Monitoring:** Mengaktifkan **Vercel Web Analytics** untuk memantau metrik performa aplikasi, core web vitals, serta statistik kunjungan user secara visual.

### 3. Keamanan (Security Measures)
* **Transport Security:** Implementasi enkripsi SSL/TLS secara otomatis (HTTPS aktif) untuk mencegah intercept data.
* **Infrastructure Access Security:** Manajemen dashboard cloud dilindungi dengan autentikasi ganda menggunakan **Two-Factor Authentication (2FA) / TOTP** via aplikasi authenticator di mobile device.

### 4. High Availability & Scaling
* **Auto-Scaling:** Menggunakan arsitektur berbasis Serverless Function yang didistribusikan lewat Global Edge Network, memungkinkan aplikasi melakukan scaling horizontal secara otomatis saat terjadi lonjakan traffic tanpa memerlukan manajemen server manual.
