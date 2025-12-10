# Pre-Commit 규칙

커밋 전에 자동으로 실행되는 검사 규칙입니다. Vercel 배포 및 빌드 오류를 사전에 방지합니다.

## 검사 단계

### 1. Lint-Staged (변경된 파일만)
| 파일 타입 | 검사 내용 |
|----------|----------|
| `*.ts, *.tsx` | ESLint 자동 수정 + TypeScript 타입 검사 |
| `*.js, *.jsx` | ESLint 자동 수정 |
| `*.json, *.md` | Prettier 포맷팅 |

### 2. Type Check (전체)
```bash
tsc --noEmit
```
전체 프로젝트의 TypeScript 타입 오류를 검사합니다.

### 3. Build (전체)
```bash
next build
```
실제 프로덕션 빌드를 실행하여 빌드 오류를 확인합니다.

## 설치된 패키지
- `husky`: Git hooks 관리
- `lint-staged`: 스테이징된 파일만 검사
- `tsc-files`: 특정 파일만 타입 검사
- `prettier`: 코드 포맷팅

## 사용 방법

### 정상적인 커밋
```bash
git add .
git commit -m "커밋 메시지"
# 자동으로 lint, type-check, build 실행
```

### Pre-commit 건너뛰기 (긴급시에만)
```bash
git commit -m "커밋 메시지" --no-verify
```
⚠️ **주의**: 가능하면 사용하지 마세요. Vercel 배포 실패의 원인이 됩니다.

## 오류 해결

### ESLint 오류
```bash
npm run lint:fix
```

### TypeScript 오류
```bash
npm run type-check
```
오류 위치와 내용을 확인하고 수정하세요.

### Build 오류
```bash
npm run build
```
빌드 로그를 확인하고 해당 파일을 수정하세요.
