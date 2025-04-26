# 권장 개발환경
- OS
Debian 계열 Ubuntu 혹은 Windows의 WSL2 Ubuntu
- IDE
Intellij or VScode 

# 설치 순서
1. Clone Project
```bash
git clone https://github.com/CBNU-MoaNote-CapstonDesign/frontend.git
```

개발 브랜치는 보통 develope에 통합됩니다. develope 브랜치에서 작업하는 것을 추천합니다.
```bash
git checkout -b develope origin/develope
```

2. Install node and npm (WSL or Ubuntu)
참고 : https://nodejs.org/en/download


3. 프로젝트 import

![image](https://github.com/user-attachments/assets/d7b0d8b2-dd48-4dd8-80cd-168cf47f3a10)

Intellij의 경우 위 방식으로 프로젝트 import

4. .env.local.example 복사
프로젝트 루트의 `/.env.local.example` 파일을 복사해서 `.env.local` 로 이름을 바꾸고 복사 (환경변수)

5. Install Nodejs Packages

IDE 콘솔등에서 프로젝트 루트에서 아래 실행
```bash
npm install
```

6. Run Dev Server
```bash
npm run dev
```
로컬에서 개발 서버를 실행. http://localhost:3000 에서 열릴 것입니다.
