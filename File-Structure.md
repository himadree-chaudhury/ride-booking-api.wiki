```
├── 📁 .husky/
│   └── 📄 pre-commit
├── 📁 src/
│   ├── 📁 app/
│   │   ├── 📁 config/
│   │   │   ├── 📄 env.ts
│   │   │   ├── 📄 passport.ts
│   │   │   └── 📄 redis.ts
│   │   ├── 📁 interfaces/
│   │   │   └── 📄 index.d.ts
│   │   ├── 📁 middlewares/
│   │   │   ├── 📄 checkAuth.ts
│   │   │   ├── 📄 globalErrorHandler.ts
│   │   │   ├── 📄 traceIdHandler.ts
│   │   │   └── 📄 validateRequest.ts
│   │   ├── 📁 modules/
│   │   │   └── 📁 v1/
│   │   │       ├── 📁 auth/
│   │   │       │   ├── 📄 auth.controller.ts
│   │   │       │   ├── 📄 auth.interface.ts
│   │   │       │   ├── 📄 auth.route.ts
│   │   │       │   ├── 📄 auth.service.ts
│   │   │       │   └── 📄 auth.validation.ts
│   │   │       ├── 📁 driver/
│   │   │       │   ├── 📄 driver.controller.ts
│   │   │       │   ├── 📄 driver.interface.ts
│   │   │       │   ├── 📄 driver.model.ts
│   │   │       │   ├── 📄 driver.route.ts
│   │   │       │   ├── 📄 driver.service.ts
│   │   │       │   └── 📄 driver.validation.ts
│   │   │       ├── 📁 ride/
│   │   │       │   ├── 📄 ride.controller.ts
│   │   │       │   ├── 📄 ride.interface.ts
│   │   │       │   ├── 📄 ride.model.ts
│   │   │       │   ├── 📄 ride.route.ts
│   │   │       │   ├── 📄 ride.service.ts
│   │   │       │   └── 📄 ride.validation.ts
│   │   │       ├── 📁 stat/
│   │   │       │   ├── 📄 stat.controller.ts
│   │   │       │   ├── 📄 stat.route.ts
│   │   │       │   └── 📄 stat.service.ts
│   │   │       └── 📁 user/
│   │   │           ├── 📄 user.controller.ts
│   │   │           ├── 📄 user.interface.ts
│   │   │           ├── 📄 user.model.ts
│   │   │           ├── 📄 user.route.ts
│   │   │           ├── 📄 user.service.ts
│   │   │           └── 📄 user.validation.ts
│   │   ├── 📁 routes/
│   │   │   └── 📄 index.ts
│   │   └── 📁 utils/
│   │       ├── 📄 asyncTryCatch.ts
│   │       ├── 📄 cookie.ts
│   │       ├── 📄 error.ts
│   │       ├── 📄 genericResponse.ts
│   │       ├── 📄 jwt.ts
│   │       ├── 📄 rideUtils.ts
│   │       ├── 📄 traceId.ts
│   │       └── 📄 zodTypeValidation.ts
│   ├── 📄 app.ts
│   └── 📄 server.ts
├── 📄 .dockerignore
├── 🔒 .env 🚫 (auto-hidden)
├── 🚫 .gitignore
├── 📄 .gitmessage.txt
├── 🐳 Dockerfile
├── 📖 README.Docker.md
├── 📖 README.md
├── 📄 Ride Booking API.postman_collection.json
├── ⚙️ compose.yaml
├── 📄 eslint.config.mjs
├── 📄 package-lock.json
├── 📄 package.json
├── 📄 tsconfig.json
└── 📄 vercel.json
```