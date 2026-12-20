# Panel Tuyullx APK (loader + payload terenkripsi)

- dex luar cuma loader kecil: decrypt payload.enc -> InMemoryDexClassLoader -> panggil PanelHost.create()
- index.html full enc: assets/panel.enc AES-256-GCM (SP1)
- payload dex inner full enc: assets/payload.enc AES-256-GCM (SP1)
- Nama asset dan kelas tujuan di loader disembunyikan (char codes), string panel 0 hit di zip
- Package: com.tuyullx.panel, label Panel Tuyullx
- Signer: panel.keystore lewat Secrets

Push -> Actions otomatis -> artifact PanelTuyullx. Update: ganti app/index.html lalu push.
