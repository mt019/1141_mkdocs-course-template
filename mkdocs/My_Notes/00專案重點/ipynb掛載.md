# 在「雙容器」下把 Jupyter Notebooks 掛載到 MkDocs，並用 GitHub Actions 部署

目的：本地同時開兩個容器（`docs`=MkDocs，`jupyter`=Jupyter）。編寫或更新 `./notebooks/*.ipynb` 後，MkDocs 即時讀取。Push 到 GitHub 後，由 Actions 同步 notebooks 到內容目錄並建置發布到 GitHub Pages。

---

## 0. 先決條件
- Docker, Docker Compose
- GitHub Pages 已啟用（Repository → Settings → Pages → Source: GitHub Actions）
- 分支：`main`

---

## 1. 專案結構（最小可行）
```txt
.
├─ docker-compose.yml
├─ notebooks/                      # 你在 Jupyter 裡工作的資料夾
│  └─ demo.ipynb
├─ mkdocs/
│  ├─ Dockerfile                   # MkDocs 映像建置規格
│  ├─ mkdocs.yml                   # MkDocs 設定（含 mkdocs-jupyter 插件）
│  └─ My_Notes/
│     └─ notebooks/                # 本機 bind mount，CI 亦會同步
└─ .github/
   └─ workflows/
      └─ deploy.yml
```

---

## 2. Compose：雙容器本地開發
說明：`docs` 把 repo 的 `./mkdocs` 掛到容器 `/docs`，並把 `./notebooks` 只讀掛到 `/docs/My_Notes/notebooks`。`jupyter` 在 `./notebooks` 工作。

```yaml
# docker-compose.yml
services:
  docs:
    build: ./mkdocs
    volumes:
      - ./mkdocs:/docs
      - ./notebooks:/docs/My_Notes/notebooks:ro 
    ports:
      - "127.0.0.1:11411:8000" # 修改端口
    command: serve -a 0.0.0.0:8000

  jupyter:
    image: jupyter/datascience-notebook:latest
    volumes:
      - ./notebooks:/home/jovyan/work
    ports:
      - "127.0.0.1:11412:8888"   # 本機11416 → 容器8888（Jupyter）
    command: start-notebook.sh --ServerApp.token='' --ServerApp.password=''
```

本地啟動：
```bash
docker compose up --build
# MkDocs: http://127.0.0.1:11411
# Jupyter: http://127.0.0.1:11412
```

---

## 3. MkDocs 容器與配置

### 3.1 Dockerfile（內含 mkdocs-jupyter）
```dockerfile
# mkdocs/Dockerfile
FROM squidfunk/mkdocs-material:latest

# 安裝處理 .ipynb 的外掛與常用擴充
RUN pip install --no-cache-dir \
    mkdocs-jupyter \
    mkdocs-material-extensions \
    pymdown-extensions \
    mkdocs-glightbox \
    mkdocs-git-revision-date-localized-plugin
```

### 3.2 mkdocs.yml（讓 .ipynb 被當作內容）
```yaml
# mkdocs/mkdocs.yml
site_name: My Notes
site_url: https://<your-user>.github.io/<your-repo>/
theme:
  name: material

nav:
  - Home: index.md
  - My Notes:
      - Notebooks:
          - notebooks index: My_Notes/notebooks/index.md
          # 也可直接列出 .ipynb，mkdocs-jupyter 會轉為頁面
          # - Demo Notebook: My_Notes/notebooks/demo.ipynb

plugins:
  - search
  - mkdocs-jupyter:
      execute: false        # CI 不執行 Notebook；只轉換
      include_source: true
  - git-revision-date-localized:
      type: date

markdown_extensions:
  - admonition
  - pymdownx.arithmatex:
      generic: true         # 若需行內/區塊 LaTeX 渲染
  - pymdownx.highlight
  - pymdownx.superfences

extra_javascript:
  # 若使用 arithmatex，常見的 MathJax 載入方式
  - https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js
```

建議新增一個目錄索引頁（非必須）：
```md
# mkdocs/My_Notes/notebooks/index.md
# Notebooks
此處匯入 notebooks 目錄下的 .ipynb 以供瀏覽。
```

---

## 4. GitHub Actions：同步 notebooks 並建置與部署
關鍵步驟：

1. Checkout（含 LFS）
2. 將 repo 根的 `./notebooks` 同步進 `mkdocs/My_Notes/notebooks`
3. 用 `mkdocs/Dockerfile` 建映像
4. 以容器在 CI 內執行 `mkdocs build`
5. 上傳 `mkdocs/site` 為 Pages artifact
6. deploy-pages

```yaml
# .github/workflows/deploy.yml

name: deploy-mkdocs

on:
  push:
    branches: [ main ]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          lfs: true   # 若 notebooks 有用 LFS，必須打開

      - name: Configure Pages
        uses: actions/configure-pages@v5

      # 將 repo 根的 ./notebooks 同步到 MkDocs 內容目錄
      - name: Sync notebooks into mkdocs content
        run: |
          mkdir -p mkdocs/My_Notes/notebooks
          rsync -av --delete notebooks/ mkdocs/My_Notes/notebooks/ || true
          echo "Synced notebooks -> mkdocs/My_Notes/notebooks"
          find mkdocs/My_Notes/notebooks -maxdepth 2 -type f -name "*.ipynb" -print || true

      # 建置 MkDocs Docker 映像（我的 mkdocs/Dockerfile）
      - name: Build mkdocs image
        run: docker build -t mkdocs-site ./mkdocs

      # 以容器建置靜態站台到 mkdocs/site
      - name: MkDocs build (Docker)
        run: |
          docker run --rm \
            -v "$PWD/mkdocs":/docs \
            mkdocs-site build --clean
          test -f mkdocs/site/index.html
          echo "---- built site preview ----"
          find mkdocs/site -maxdepth 2 -type f | head -n 50

      # 上傳產物給 Pages
      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: mkdocs/site

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

---

## 5. 常見問題與檢查點
- Notebook 沒被顯示  
  檢查 `mkdocs.yml` 有無 `plugins: mkdocs-jupyter`，且檔案路徑位在內容目錄下（本機為 `/docs/My_Notes/notebooks`）。
- LaTeX 行內數學不渲染  
  確認 `pymdownx.arithmatex` 與 `MathJax` 已載入；ipynb 內 markdown 與純 `.md` 需一致設定。
- CI 找不到 `docker` 或 build 失敗  
  GitHub-hosted Ubuntu runner 預設有 Docker。若拉套件失敗，多半是網路或暫時性問題。
- Pages 空白  
  檢查 Actions 執行是否成功、Pages 設定是否為 GitHub Actions、`mkdocs/site/index.html` 是否存在。
- LFS  
  若 notebooks 用 LFS，`actions/checkout@v4` 必須 `lfs: true`，並確保 LFS 檔案在 CI 被拉下來。

---

## 6. 工作流摘要（本機與 CI）
- 本機：  
  - 在 `http://127.0.0.1:11412` 編輯 `./notebooks/*.ipynb`  
  - 即時透過 `docs` 容器在 `http://127.0.0.1:11411` 預覽
- CI：  
  - push 到 `main` → Actions 同步 `./notebooks` → Build MkDocs → 部署到 Pages

---

## 7. .gitignore 建議
```gitignore
mkdocs/site/
**/__pycache__/
.ipynb_checkpoints/
```

---

## 8. 版本控制建議
- 大檔或二進位輸出放在 `notebooks/` 時，考慮啟用 Git LFS  
- 內容導航由 `mkdocs.yml` 控制，避免自動掃描造成目錄雜訊

---