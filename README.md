# 1141 mkdocs-course-template

以 MkDocs Material 建站，並透過 Docker Compose 同步本機 Jupyter Notebooks 至網站內容，支援 `mkdocs-jupyter`、Mermaid、LaTeX 等常見擴充。

## 需求
- Docker + Docker Compose

## 快速開始
```bash
docker compose up --build
# Docs:    http://127.0.0.1:11411
# Jupyter: http://127.0.0.1:11412
```

## 專案結構（精簡）
```txt
.
├─ docker-compose.yml
├─ notebooks/                      # 本機編輯的 .ipynb 來源
└─ mkdocs/
   ├─ Dockerfile                   # MkDocs build 環境（含外掛）
   ├─ mkdocs.yml                   # 站台設定（docs_dir=My_Notes）
   └─ My_Notes/                    # 站內內容根目錄
      ├─ index.md
      ├─ 00專案重點/
      │  ├─ ipynb掛載.md
      │  └─ 技術總結.md
      └─ 01課程筆記/
```

## 開發筆記
- 內容根目錄：`mkdocs/My_Notes`（見 `mkdocs/mkdocs.yml` 的 `docs_dir`）。
- Notebooks 掛載：`./notebooks -> /docs/My_Notes/notebooks`（只讀），由 MkDocs 直接讀取。
- 需要 Mermaid、數學公式與提示框等已在 `mkdocs/mkdocs.yml` 啟用。

## 相關文件
- 技術總結：`mkdocs/My_Notes/00專案重點/技術總結.md`
- Notebooks 掛載與部署：`mkdocs/My_Notes/00專案重點/ipynb掛載.md`

