```
/
├── 📁/server
│   ├── 📄README.md                   # Notice_Board README.md 파일
│   ├── 📄app.js                      # node.js로 작성된 웹 서버 진입점
│   ├── 📄.gitignore                  # node_modules, env 등 포함되지 않게 설정요망
│   ├── 📁/config                     # 환경설정
│   │    ├── 📄config.js        
│   │    └── 📄jwt.js                 # jwt토큰 환경설정 파일
│   ├── 📁/controllers               # 기능 API
│   │    ├── 📄index.js        
│   │    ├── 📁User                   #유저관련 API
│   │    │    ├── 📄index.js 
│   │    │    ├── 📄join.js            # join
│   │    │    ├── 📄login.js           # login
│   │    │    ├── 📄mypage.js          # mypage
│   │    │    └── 📄logout.js          # logout
│   │    ├── 📁/board                  #게시판 관련 API
│   │    └── 📁/reply                  #댓글 관련 API
│   ├── 📁/middlewares
│   │    ├── 📄CheckEmail.js            # email 양식이 맞는지 확인하는 middleware     
│   │    ├── 📄CheckPassword.js         # password 조건이 맞는지 확인하는 middleware          
│   │    └── 📄checkToken.js            # jwt토큰 검증 middleware
│   ├── 📁/migrations           
│   ├── 📁/models                       # DB 모델 파일
│   │    ├── 📄index.js
│   │    └── 📄users.js
│   ├── 📁/routes
│   │    └── 📄index.js                  # 분기 파일
│   └── 📁/package.json
│   
└.gitignore                                          # node_modules, env 등 포함되지 않게 설정요망
```