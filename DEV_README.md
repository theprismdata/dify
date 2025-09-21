# Dify 개발 환경 실행 가이드

## 🚀 빠른 시작

### 1. 의존성 서비스 실행 (Docker)
```bash
cd docker
docker compose -f docker-compose.middleware.yaml up -d
docker run -d --name dify-qdrant -p 6335:6333 -p 6336:6334 langgenius/qdrant:v1.7.3
```

### 2. API 서버 실행 (소스코드)
```bash
cd api
uv run --project . flask run --host 0.0.0.0 --port=5001 --debug
```

### 3. 웹 서버 실행 (소스코드)
```bash
cd web
pnpm dev --port 3001
```

## 🌐 접속 URL
- **웹 인터페이스**: http://localhost:3001
- **API 엔드포인트**: http://localhost:5001

## 🔧 환경 설정 (최초 1회만)

### API 환경 설정
```bash
cd api
cp ../docker/.env .env
sed -i '' 's/DB_HOST=db/DB_HOST=localhost/' .env
sed -i '' 's/REDIS_HOST=redis/REDIS_HOST=localhost/' .env
sed -i '' 's/qdrant:6333/localhost:6335/' .env
sed -i '' 's|PLUGIN_DAEMON_URL=http://plugin_daemon:5002|PLUGIN_DAEMON_URL=http://localhost:5002|' .env
sed -i '' 's|LOG_FILE=/app/logs/server.log|LOG_FILE=./logs/server.log|' .env
mkdir -p logs
```

### 웹 환경 설정
```bash
cd web
cp .env.example .env
sed -i '' 's|NEXT_PUBLIC_API_PREFIX=.*|NEXT_PUBLIC_API_PREFIX=http://localhost:5001|' .env
```

## 📝 일상적인 개발 실행

### 터미널 1: API 서버
```bash
cd api
uv run --project . flask run --host 0.0.0.0 --port=5001 --debug
```

### 터미널 2: 웹 서버
```bash
cd web
pnpm dev --port 3001
```

## 🖥️ IDE에서 실행 (Cursor, VS Code 등)

### API 서버 디버깅 설정
1. **launch.json** 파일 생성 (`/.vscode/launch.json`):
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "Dify API Server",
            "type": "python",
            "request": "launch",
            "program": "${workspaceFolder}/api/app.py",
            "cwd": "${workspaceFolder}/api",
            "env": {
                "FLASK_APP": "app.py",
                "FLASK_ENV": "development",
                "FLASK_DEBUG": "1"
            },
            "args": ["--host", "0.0.0.0", "--port", "5001"],
            "console": "integratedTerminal",
            "justMyCode": false
        }
    ]
}
```

2. **F5 키** 또는 **Run and Debug** 패널에서 "Dify API Server" 선택 후 실행

### 웹 서버 디버깅 설정
1. **package.json**에 스크립트 추가:
```json
{
  "scripts": {
    "dev:debug": "next dev --port 3001"
  }
}
```

2. **터미널에서 실행**:
```bash
cd web
pnpm dev:debug
```

### 🔧 IDE 설정 팁
- **Python 인터프리터**: `api/.venv/bin/python` 선택
- **Node.js 버전**: v22.11.0 이상 권장
- **포트 포워딩**: 5001(API), 3001(웹) 포트 열기

## 🛑 서비스 중지
```bash
# API/웹 서버: Ctrl+C
# Docker 서비스
cd docker
docker compose down
docker stop dify-qdrant
```

## 🔍 문제 해결

### 포트 충돌 시
- 웹 서버: `pnpm dev --port 3002` (다른 포트 사용)
- API 서버: `--port=5002` (다른 포트 사용)

### 서비스 상태 확인
```bash
# Docker 컨테이너
docker compose ps

# 포트 사용 확인
lsof -i :3001
lsof -i :5001
```

## 📊 실행 중인 서비스
- **PostgreSQL**: Docker (포트 5432)
- **Redis**: Docker (포트 6379)  
- **Qdrant**: Docker (포트 6335)
- **API 서버**: 소스코드 (포트 5001)
- **웹 서버**: 소스코드 (포트 3001)
