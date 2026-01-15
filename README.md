# GlowMeUp Universal Links / Android App Links (Static site)

Deploy thư mục này lên domain HTTPS của bạn (ví dụ: https://link.glowmeup.vn)

## 1) iOS Universal Links
- Xcode > Target > Signing & Capabilities > Associated Domains
- Add: applinks:YOUR_DOMAIN
- Host file:
  - https://YOUR_DOMAIN/.well-known/apple-app-site-association
  - File KHÔNG có đuôi
- Sửa nội dung file AASA:
  - appID = TEAMID.bundleId (vd: ABCDE12345.com.myspa.glowmeup)

## 2) Android App Links
- AndroidManifest.xml (Activity mở link) add intent-filter autoVerify for:
  - scheme=https, host=YOUR_DOMAIN, pathPrefix=/app
- Host:
  - https://YOUR_DOMAIN/.well-known/assetlinks.json
- Sửa assetlinks.json:
  - package_name = com.myspa.glowmeup (đã đúng)
  - sha256_cert_fingerprints: lấy từ Play Console (App signing) hoặc keystore release

## 3) Content-Type headers (quan trọng)
Bạn nên set:
- /.well-known/apple-app-site-association => Content-Type: application/json
- /.well-known/assetlinks.json            => Content-Type: application/json
và tránh redirect 301/302 ở 2 đường dẫn này.

### Netlify
- Đã kèm file `_headers` để set Content-Type.

### Vercel
- Đã kèm `vercel.json` để set headers.

### Nginx (ví dụ)
location = /.well-known/apple-app-site-association {
  default_type application/json;
  try_files $uri =404;
}
location = /.well-known/assetlinks.json {
  default_type application/json;
  try_files $uri =404;
}

## 4) Test
- Open: https://YOUR_DOMAIN/app?ref=123
Nếu cấu hình đúng và app đã cài, OS sẽ mở app.
