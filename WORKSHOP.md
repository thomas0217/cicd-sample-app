# CI/CD Workshop：Demo 與練習程式碼

## Part 2：GitHub Actions 基礎

### 事前準備

```bash
git clone https://github.com/<your-username>/github-actions-lab.git
cd github-actions-lab
mkdir -p .github/workflows
```

### Demo 1：`.github/workflows/hello.yml`

```yaml
name: Hello GitHub Actions

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  greeting:
    runs-on: ubuntu-latest
    steps:
      - name: Say Hello
        run: echo "Hello, GitHub Actions!"

      - name: Show System Info
        run: |
          echo "OS: $(uname -s)"
          echo "Architecture: $(uname -m)"
          echo "Go Version: $(go version)"
          echo "Docker Version: $(docker --version)"
          echo "Current Time: $(date)"

      - name: Show GitHub Context
        run: |
          echo "Repository: ${{ github.repository }}"
          echo "Branch: ${{ github.ref_name }}"
          echo "Commit SHA: ${{ github.sha }}"
          echo "Actor: ${{ github.actor }}"
          echo "Event: ${{ github.event_name }}"
```

```bash
git add .github/workflows/hello.yml
git commit -m "Add first GitHub Actions workflow"
git push origin main
```

### Demo 2：`.github/workflows/fake-deploy.yml`

```yaml
name: Fake Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      environment:
        description: "部署環境"
        type: choice
        options: [staging, production]
        default: staging
      version:
        description: "版本 tag"
        type: string
        default: latest

jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      TARGET_ENV: ${{ inputs.environment || 'staging' }}
      VERSION: ${{ inputs.version || 'latest' }}
    steps:
      - name: Production warning
        if: ${{ env.TARGET_ENV == 'production' }}
        run: echo "Deploying to PRODUCTION, be careful"

      - name: Deploy (simulated)
        run: |
          echo "Event: ${{ github.event_name }}"
          echo "Pulling ghcr.io/nycu-sdc/app:$VERSION"
          echo "Restarting app on $TARGET_ENV server"
          echo "$TARGET_ENV is now running $VERSION"
```

### Demo 3：`.github/workflows/repo_info.yml`

#### 故意失敗的版本

```yaml
name: Repo Info

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  fetch-info:
    runs-on: ubuntu-latest
    steps:
      - name: Fetch repository info
        run: curl -s "https://api.github.com/repos/${{ github.repository }}" > repo.json

      - name: Show repository name
        run: jq -r .full_name repo.json

      - name: Show star count
        run: |
          STARS=$(jq -e .stars repo.json)
          echo "This repo has $STARS stars"

      - name: Show description
        run: jq -r .description repo.json
```

#### 修正

```yaml
      - name: Show star count
        run: |
          STARS=$(jq -e .stargazers_count repo.json)
          echo "This repo has $STARS stars"
```

### 練習 1：填空

```yaml
on:
  ____
    ____
  ____
jobs:
  greeting:
    runs-on: ubuntu-latest
    steps:
      # ...原本的三個 step 不變
      - name: Checkout Repository
        uses: actions/checkout@v4
      - name: List Files
        run: ____
      - name: Show Git Info
        run: |
          echo "Branch: $(git branch --show-current)"
          echo "Message: $(git log -1 --pretty=format:%s)"
```

## Part 3：Go 專案 CI pipeline

### 建立自己的 repo

`thomas0217/cicd-sample-app` → **Use this template** → **Create a new repository**

```bash
git clone <你的 repo 網址>
cd cicd-sample-app
go run .
```

### Demo 4：`.github/workflows/ci.yml`（repo 裡已經有）

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.24'
      - name: Run golangci-lint
        uses: golangci/golangci-lint-action@v6
        with:
          version: latest

  test:
    name: Test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.24'
      - name: Verify dependencies
        run: go mod verify
      - name: Run tests
        run: go test -v -race -coverprofile=coverage.out ./...
      - name: Show coverage
        run: go tool cover -func=coverage.out
      - name: Upload coverage
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage.out

  build:
    name: Build
    needs: [lint, test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.24'
      - name: Build binary
        run: go build -o bin/app .
      - name: Upload binary
        uses: actions/upload-artifact@v4
        with:
          name: app-binary
          path: bin/app
```

### Demo 5：`.github/workflows/artifact-demo.yml`

```yaml
name: Artifact Demo

on:
  workflow_dispatch:

jobs:
  produce:
    runs-on: ubuntu-latest
    steps:
      - run: |
          mkdir -p out
          echo "hi from produce" > out/report.txt
      - uses: actions/upload-artifact@v4
        with:
          name: my-report
          path: out/report.txt
          retention-days: 1
  without-download:
    needs: produce
    runs-on: ubuntu-latest
    steps:
      - run: |
          ls -la
          cat out/report.txt ||
            echo "找不到：新的 runner"
  with-download:
    needs: produce
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          name: my-report
          path: out
      - run: cat out/report.txt
```

### 練習 2：PR 檢查

#### 1. 開 branch

```bash
git checkout -b feature/update-greeting
```

#### 2. 改 `handler.go`

```go
if _, err := w.Write([]byte("Hello from <你的名字>!")); err != nil {
```

#### 3. push 並開 PR（test 會失敗）

```bash
git add handler.go
git commit -m "chore: personalize greeting message"
git push origin feature/update-greeting
```

```
--- FAIL: TestHandleRoot
    handler_test.go:22: expected body "Hello, GitHub Actions!", got "Hello from <你的名字>!"
```

#### 4. 改 `handler_test.go`

```go
expected := "Hello from <你的名字>!"
```

#### 5. 本機確認後再 push，三個 job 全綠後 merge

```bash
go test -v -race ./...

git add handler_test.go
git commit -m "test: align expected greeting with new message"
git push
```
