> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `pg_squeeze` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `pg_squeeze/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# pg_squeeze on Windows

This repository builds [pg_squeeze 1.9.6](https://github.com/Cybertec-PostgreSQL/pg_squeeze/tree/REL1_9_6)
at commit `778d170749988bdb00c1170d2dc5954540368e8b` with MSVC for
PostgreSQL 15–19 on Windows x64. The build applies a Windows compatibility
patch to the pinned upstream source.

The smoke test starts a disposable PostgreSQL cluster with logical WAL and
`shared_preload_libraries=pg_squeeze`. It creates SQL version 1.9 and runs
table, clustering-index, and TOAST squeeze cases. It then restarts the same
cluster with scheduler autostart enabled and verifies that
`squeeze.stop_worker()` stops the scheduler.

The upstream license is included in [LICENSE](LICENSE).
