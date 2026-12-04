# CareSync

```bash
npm install
cp .env.example .env.local   # set NEXT_PUBLIC_API_BASE_URL
npm run dev
```

- Photos: put `hero.jpg`, `about.jpg`, `corridor.jpg` in `public/images/`.
- Backend: all API calls live in `lib/api/auth.ts`. Change the login path/payload there.
- Spring Boot needs CORS allowing this origin with credentials, if you use cookie auth.
