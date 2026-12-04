# jhcms Security Review — Validated MEDIUM+ Findings

Date: 2026-12-04  
Scope: `/workspace/backend` (Go), `/workspace/frontend` (Vue public), `/workspace/admin` (vben), docs/config, `.htaccess`, env samples.  
Auth deep-dive (this update): all handlers, middleware, repositories, user model, datascope, JWT/auth service — authentication, authorization, IDOR, privilege escalation, impersonation only for new IDs F09–F11 / negatives.  
Skipped: `node_modules`, `dist`.  
Method: full-file static review of authz paths; JWT forge validation against default secret (prior); refresh/access claim equivalence from source.

## Summary

| ID | Severity | Title |
|----|----------|-------|
| F00 | Critical | Production DB credentials + `jhcms@%` GRANTs committed to git |
| F01 | Critical | Default JWT secret + claim-trusted authz → full privilege forgery |
| F02 | High | Broken object-level authz on user mutate/delete/status (cross-tenant); password update bypasses tenant-guarded reset |
| F03 | High | Default / reset-admin credentials `admin123` committed |
| F04 | Medium | IDOR: `GET /api/user/:id` has no permission or scope check |
| F05 | Medium | Google Authenticator bind/unbind/login are non-functional (MFA bypass) |
| F06 | Medium | TOTP secret exfiltrated to third-party QR API |
| F07 | Medium | CORS allows `*` with `Allow-Credentials: true` (misconfig → credentialed CSRF/XSS theft) |
| F08 | Medium | Admin pinia tokens encrypted with hardcoded `VITE_APP_STORE_SECURE_KEY` |
| F09 | High | Role demotion does not clear `is_admin` → persistent platform permission bypass |
| F10 | Medium | Refresh token is interchangeable with access token (no `typ` / token-use claim) |
| F11 | Medium | `GET /api/role/permission/:id` missing permission check (authz config IDOR) |

---

### F00 — Critical: Live DB credentials committed in repo

**Evidence** (secret values intentionally not repeated here — open the cited files)

- `docs/databases.md` — documents DB host IP `192.168.11.3`, account `jhcms`, and plaintext password.
- `backend/setup-database.sql` lines 7–9 — `CREATE USER ... 'jhcms'@'%'` with the same plaintext password and `GRANT ALL PRIVILEGES ON adcms.*`.

**Why controls fail**

`.gitignore` only ignores `backend/.env`; SQL/docs with real credentials are tracked. Host `'%'` allows connection from any client that can reach MySQL.

**Attack chain**

1. Clone repo (or read history if secret was ever pushed).
2. Connect to the documented host (or any exposed MySQL) as `jhcms` with the committed password.
3. Read/modify `adcms` / `jhcms` data; plant admin users; extract password hashes / site content.

**Immediate action:** rotate the DB password, revoke `'jhcms'@'%'`, purge secrets from git history, replace files with placeholders.

---

### F01 — Critical: Default JWT secret enables forged super-admin tokens

**Evidence**

```70:70:backend/internal/config/config.go
			Secret:             getEnv("JWT_SECRET", "your-secret-key"),
```

```20:21:backend/.env.example
JWT_SECRET=your-secret-key
```

```36:46:backend/internal/middleware/auth.go
		c.Set("user_id", claims.UserID)
		c.Set("username", claims.Username)
		c.Set("role", claims.Role)
		// ...
		isAdmin := claims.IsAdmin || claims.LegacySuperAdmin
		c.Set("is_admin", isAdmin)
		c.Set("is_platform_super_admin", isAdmin)
```

```91:96:backend/internal/router/router.go
	middleware.SetPermissionChecker(func(c *gin.Context, code string) bool {
		if isSuper, ok := c.Get("is_platform_super_admin"); ok {
			if v, ok2 := isSuper.(bool); ok2 && v {
				return true
			}
		}
```

```169:177:backend/internal/repository/user_repo.go
func (r *UserRepository) GetAccessCodesByUser(userID string, role string) ([]string, error) {
	if role == "super_admin" {
		var allCodes []string
		if err := r.db.Model(&model.Permission{}).
			Where("code <> ''").
			Pluck("code", &allCodes).Error; err != nil {
```

`ParseToken` / `parseToken` return the HMAC key without enforcing `SigningMethodHS256` explicitly (jwt/v5 still rejects `none`/asymmetric mismatch for `[]byte` keys), but **role / is_admin are never re-loaded from DB**.

**Why controls fail**

- Example env ships the same default secret; `getEnv` falls back to it when unset.
- Auth middleware promotes JWT `is_admin` / `is_platform_super_admin` into a global permission bypass.
- Even without `is_admin`, forged `role=super_admin` makes `GetAccessCodesByUser` return every permission code.

**Attack chain**

1. Confirm deployment still uses `JWT_SECRET=your-secret-key` (common if operators copy `.env.example`).
2. Forge HS256 JWT: `role=super_admin`, `is_admin=true`, any `user_id`.
3. Call `GET /api/auth/codes` or any mutating admin API with `Authorization: Bearer <forged>`.
4. Create users, delete users, clear logs, assign roles — full platform takeover.

**Validation:** `go test` with `jwt.Init("your-secret-key")` + `GenerateToken`/`ParseToken` accepted forged super-admin claims.

---

### F02 — High: User update/delete/status lack object-level / tenant checks

**Evidence**

List is path-scoped:

```116:124:backend/internal/repository/user_repo.go
	if role == "super_admin" {
		// 平台超级管理员可查看全部用户，不按租户过滤。
	} else if currentUserID != "" {
		var cur model.User
		if err := r.db.Select("id, path, role, is_admin").Where("id = ?", currentUserID).First(&cur).Error; err == nil && cur.Path != "" && cur.Path != "/" {
			query = datascope.ApplyUserPathSubtree(query, "path", cur.Path)
```

Mutations are not:

```450:454:backend/internal/handler/user_handler.go
	if err := h.userRepo.UpdateStatus(req.ID, *req.Status); err != nil {
		response.Error(c, "更新用户状态失败")
		return
	}
```

```457:474:backend/internal/handler/user_handler.go
func (h *UserHandler) DeleteUserByBody(c *gin.Context) {
	// ...
	if err := h.userRepo.Delete(req.ID); err != nil {
```

`UpdateUserByBody` can set arbitrary passwords with only `system:user:update`; no tenant/path check. The dedicated reset path **does** check tenant — and is therefore bypassable via `/user/update`:

```220:226:backend/internal/handler/user_handler.go
func (h *UserHandler) resetPasswordForUser(c *gin.Context, user *model.User) {
	if tidVal, ok := c.Get("tenant_id"); ok {
		if tid, ok2 := tidVal.(string); ok2 && tid != "" && user.EffectiveTenantID() != tid {
			response.Error(c, "无权操作该用户")
			return
		}
	}
```

```386:393:backend/internal/handler/user_handler.go
	if req.Password != "" {
		hashed, hashErr := utils.HashPassword(req.Password)
		if hashErr != nil {
			response.Error(c, "密码处理失败")
			return
		}
		user.Password = hashed
	}
```

Seeded `admin` role includes `system:user:delete` / `system:user:update` (`db_init.go` seedRolePermissions) — same codes as super_admin for user management.

**Why controls fail**

Permission middleware only checks capability codes, not whether the target UUID is inside the caller’s subtree. List filtering does not apply to write paths. The only tenant guard on password reset is on `resetPasswordForUser` / `resetPassword:true`, not on the `password` field of `/user/update`.

**Attack chain**

1. Authenticate as tenant admin (seeded `admin` role has `system:user:update` / `delete`).
2. Obtain a victim UUID (dual-account test, support ticket, F04 IDOR after learning UUID, stolen JWT `user_id` claim).
3. `POST /api/user/reset-password` with that id → rejected when `EffectiveTenantID` differs (mitigation present).
4. Bypass: `POST /api/user/update` `{"id":"<victim>","password":"NewPass"}` → succeeds; or `/user/status` / `/user/delete` / `/user/batch-delete` with no scope check.
5. Impact: cross-tenant account takeover, disable, or delete — including platform super-admin if UUID is known.

---

### F03 — High: Default credentials committed (`admin123`)

**Evidence**

```337:340:backend/internal/bootstrap/db_init.go
	seeds := []userSeed{
		{Username: "admin", PasswordPlain: "admin123", IsAdmin: true, ... Role: "super_admin", ...},
		{Username: "tenant_admin", PasswordPlain: "admin123", ... Role: "admin", ...},
		{Username: "demo_user", PasswordPlain: "admin123", ... Role: "user", ...},
```

```1:7:backend/cmd/reset-admin/main.go
// 将超级管理员密码重置为 admin123（bcrypt）。
// ...
// 用法：在 backend 目录执行 go run ./cmd/reset-admin
```

```47:47:backend/cmd/reset-admin/main.go
	hash, err := bcrypt.GenerateFromPassword([]byte("admin123"), bcrypt.DefaultCost)
```

**Why controls fail**

Seeding runs whenever `DB_INIT_STATUS=0`. `reset-admin` is an unauthenticated local tool that force-resets production super-admin to a well-known password. Credentials are documented in source, not rotated by deployment.

**Attack chain**

1. Target instance initialized with seed data, or operator ran `reset-admin`.
2. `POST /api/auth/login` `{"username":"admin","password":"admin123"}`.
3. Use returned tokens for full admin API access (combined with F02 for cross-tenant impact).

---

### F04 — Medium: IDOR on user detail

**Evidence**

```194:196:backend/internal/router/router.go
			users.POST("/reset-password", withPermission("system:user:update", userHandler.ResetPassword))
			users.GET("/info", authHandler.GetUserInfo)
			users.GET("/:id", userHandler.GetUser)
```

```94:130:backend/internal/handler/user_handler.go
func (h *UserHandler) GetUser(c *gin.Context) {
	idStr := c.Param("id")
	// ... FindByID, return username/email/phone/role — no permission, no path scope
```

**Attack chain**

1. Login as any authenticated user (employee/`user` is enough — route has AuthMiddleware only, no `withPermission`).
2. Discover another user’s UUID. Concrete oracle for employees: decode own JWT (payload is base64, no secret needed) → `parent_id` is the managing admin’s UUID (`generateTokens` embeds `ParentID`; `AuthMiddleware` trusts it).
3. `GET /api/user/<parent_id or other uuid>` → username, realName, nickName, email, phone, role, status, createdBy, expireDate.
4. Feed harvested UUIDs into F02 for write-side takeover when the caller also has `system:user:*`.

---

### F09 — High: Demoting `role` does not clear `is_admin` (privilege persistence)

**Evidence**

Update only changes `Role` / `DataScope`, never `IsAdmin`:

```366:382:backend/internal/handler/user_handler.go
	if len(bytes.TrimSpace(req.Role)) > 0 {
		r, rerr := parseUserRoleJSON(req.Role)
		// ...
		user.Role = r
		user.DataScope = dataScopeForRole(r)
	}
```

Token minting treats DB `IsAdmin` as platform admin even when `role` is no longer `super_admin`:

```211:220:backend/internal/service/auth_service.go
	isSuperAdmin := user.Role == "super_admin"
	isAdmin := user.IsAdmin || isSuperAdmin

	claimBase := TokenClaims{
		UserID:               user.ID,
		Username:             user.Username,
		Role:                 user.Role,
		TenantID:             user.TenantID(),
		IsAdmin:              isAdmin,
		IsPlatformSuperAdmin: isSuperAdmin,
```

Middleware maps that claim to a global permission bypass (`is_platform_super_admin`) and allows `X-Tenant-Id` override (`tenant.go`).

Seeded platform admin is created with `IsAdmin: true` (`db_init.go` seedDefaultAdmin).

**Why controls fail**

Incident-response / admin UI demotion that only sets `role=user|admin` leaves `users.is_admin=1`. Next login/refresh still issues `is_admin=true` JWTs. Permission checker short-circuits on that flag before any role-permission lookup.

**Attack chain**

1. Account has `is_admin=1` (seeded `admin` superuser, `reset-admin`, or any row with the flag).
2. Operator demotes via `POST /api/user/update` `{"id":"...","role":"user"}` believing access is revoked.
3. Attacker logs in again (or refreshes) → JWT still has `is_admin=true` → `is_platform_super_admin` in context.
4. All `withPermission` checks pass; `X-Tenant-Id` switches tenant context; full platform control retained.

---

### F10 — Medium: Refresh token usable as access token

**Evidence**

Access and refresh tokens are minted from the **same** claim base; only `ExpiresAt` differs — no `typ` / `token_use` / audience distinction:

```224:246:backend/internal/service/auth_service.go
	// Access Token
	accessClaims := claimBase
	accessClaims.RegisteredClaims = jwt.RegisteredClaims{
		ExpiresAt: jwt.NewNumericDate(accessExpire),
		// ...
	}
	accessToken, err = jwt.NewWithClaims(jwt.SigningMethodHS256, &accessClaims).SignedString([]byte(s.config.JWT.Secret))
	// ...
	// Refresh Token
	refreshClaims := claimBase
	refreshClaims.RegisteredClaims = jwt.RegisteredClaims{
		ExpiresAt: jwt.NewNumericDate(refreshExpire),
```

`AuthMiddleware` accepts any parseable Bearer token via `jwt.ParseToken` with no token-type check. Defaults: access 7200s, refresh 604800s (`config.go`).

**Why controls fail**

Intended short-lived access sessions are bypassed by presenting the long-lived refresh JWT on every API. Stolen refresh tokens (localStorage / F08) grant full API auth for up to 7 days without calling `/auth/refresh`.

**Attack chain**

1. Obtain `refreshToken` from login response (or decrypted store / XSS).
2. `Authorization: Bearer <refreshToken>` on `GET /api/user/info`, user mutations, etc.
3. Middleware parses claims successfully → full authenticated session until refresh expiry.

---

### F11 — Medium: Unauthenticated-for-RBAC read of role permission grants

**Evidence**

```225:226:backend/internal/router/router.go
			roles.GET("/permission/:id", roleHandler.GetRolePermission)
			roles.POST("/permission", withPermission("system:role:permission", roleHandler.UpdateRolePermission))
```

```260:274:backend/internal/handler/role_handler.go
func (h *RoleHandler) GetRolePermission(c *gin.Context) {
	roleIDStr := c.Param("id")
	// ... no withPermission, no tenant/created_by check
	permissionIDs, err := h.roleRepo.GetPermissionIDs(roleIDStr)
	response.Success(c, gin.H{
		"permissionIds": permissionIDs,
		"menuIds":       permissionIDs,
	})
}
```

**Why controls fail**

Write path is gated; read path only requires a valid JWT. Any employee can dump permission UUID sets for any role ID they learn (role list for privileged users, logs, dual-account).

**Attack chain**

1. Login as low-privilege user.
2. `GET /api/role/permission/<roleUuid>`.
3. Map which permission IDs are attached to sensitive roles — aids targeted privilege-escalation / F02 follow-on and discloses authorization configuration.

---

### F05 — Medium: Broken Google Authenticator (MFA theater)

**Evidence**

```231:251:backend/internal/handler/user_profile_handler.go
func (h *UserHandler) BindGoogleAuth(c *gin.Context) {
	// ...
	var req struct {
		VerifyCode string `json:"verifyCode" binding:"required"`
	}
	// verifyCode never validated against TOTP
	user.GoogleAuthBound = true
```

```254:264:backend/internal/handler/user_profile_handler.go
func (h *UserHandler) UnbindGoogleAuth(c *gin.Context) {
	user.GoogleAuthBound = false
	// no password / TOTP confirmation
```

Login (`auth_service.go` `Login`) never checks `GoogleAuthBound` or TOTP.

**Attack chain**

1. Attacker with password (or after F03) logs in — MFA flag ignored.
2. Or victim “binds” MFA with any `verifyCode` string — false sense of security.
3. Attacker with session calls `/user/google-auth/unbind` to clear the flag without second factor.

---

### F06 — Medium: TOTP secret sent to third-party QR host

**Evidence**

```221:228:backend/internal/handler/user_profile_handler.go
		qrURL = fmt.Sprintf("https://api.qrserver.com/v1/create-qr-code/?size=200x200&data=otpauth://totp/ADCMS:%s?secret=%s&issuer=ADCMS", user.Username, secret)
	response.Success(c, gin.H{
		"isBound":   user.GoogleAuthBound,
		"qrCodeUrl": qrURL,
		"secretKey": secret,
```

**Attack chain**

1. User opens Google Auth settings (secret persisted even before bind).
2. Browser/server-side fetch of `qrCodeUrl` discloses TOTP secret to `api.qrserver.com` (and any network observer of the URL).
3. Secret also returned in JSON as `secretKey` for XSS/token theft follow-ons.

---

### F07 — Medium: CORS `*` + credentials reflection

**Evidence**

```10:30:backend/internal/middleware/cors.go
func CORSMiddleware(allowOrigins string) gin.HandlerFunc {
	origins := strings.Split(allowOrigins, ",")
	// ...
			if strings.TrimSpace(o) == origin || strings.TrimSpace(o) == "*" {
				allowed = true
			}
		if allowed {
			c.Header("Access-Control-Allow-Origin", origin)
			c.Header("Access-Control-Allow-Credentials", "true")
```

**Why controls fail**

Reflecting request `Origin` while allowing configured `*` and setting credentials breaks the browser CORS credential model and enables cross-site authenticated API reads if operators set `CORS_ALLOW_ORIGINS=*`.

**Attack chain**

1. Deploy with `CORS_ALLOW_ORIGINS=*`.
2. Victim visits attacker page while holding admin cookie/Bearer in a credentialed context the browser will attach (or XSS steals localStorage token and uses CORS for API).
3. Attacker JS calls `/api/user/list` etc.; response is readable due to reflected ACAO + credentials.

*Default example value is localhost-only; severity applies when `*` is used in production.*

---

### F08 — Medium: Hardcoded admin store encryption key

**Evidence**

```9:10:admin/apps/web-antd/.env
VITE_APP_STORE_SECURE_KEY=please-replace-me-with-your-own-key
```

```46:65:admin/packages/stores/src/setup.ts
  const ls = new SecureLSConstructor({
    encodingType: 'aes',
    encryptionSecret: import.meta.env.VITE_APP_STORE_SECURE_KEY,
```

```102:106:admin/packages/stores/src/modules/access.ts
  persist: {
    // ...
      'accessToken',
      'refreshToken',
```

**Attack chain**

1. Production admin build embeds the public default key (Vite inlines `import.meta.env`).
2. XSS or shared-browser access reads encrypted localStorage blobs.
3. Decrypt with known key → steal `accessToken`/`refreshToken` → API impersonation until expiry.

---

## Notable negatives / out of scope for MEDIUM+

### Authz deep-dive — investigated, **not** validated as exploitable MEDIUM+

- **Impersonate (`POST /api/auth/impersonate`)**: route has no `withPermission`, but `AuthService.canImpersonate` loads the actor from DB and requires `user.Role == "super_admin"`. Regular users / JWT `is_admin` alone cannot impersonate. No second check missing that completes a low-priv chain.
- **CreateUser / UpdateUser role escalation to `super_admin`**: `canAssignRole` blocks `admin` from assigning `admin` or `super_admin`; only `super_admin` may assign roles that exist in DB. No mass-assignment of `isAdmin` from JSON (Create/Update build fields explicitly).
- **Profile / security / password / phone / email / google-auth / notification endpoints**: all use `currentUser()` from JWT `user_id` → DB load; cannot target another user; request structs do not bind `role` / `isAdmin`.
- **JWT `alg` confusion**: `ParseToken` does not assert `token.Method == HS256`, but `golang-jwt/v5` with an HMAC `[]byte` key rejects `none` and asymmetric algs; no complete forge chain without the secret.
- **Employee datascope on user list**: `UserRepository.List` applies path subtree for non–`super_admin` when `path` is set; list IDOR for employees lacks `system:user:list` in seed (`user` role perms empty). Write-side gap is F02.
- **Custom-role create without `ParentID`**: admin can create users with custom roles that get `path=/<newId>/` (tenant-root shaped), but seeded/delegable permission assignment does not yield a validated privilege-escalation chain to platform admin without F01/F09.

### Other negatives

- No PHP leftover application code found (only empty `.htaccess` stubs).
- No live `os/exec`, SSRF `http.Get` client, multipart upload handler, or `InsecureSkipVerify` in Go backend.
- `r.Static("/uploads", "./uploads")` is mounted but no upload writer exists in current handlers.
- `ApplyOrder(orderBy)` is unsanitized (ORDER BY injection pattern) but **not wired** to request input in current handlers — latent only.
- Frontend `/api/public/site-meta` is called by `frontend/src/api/site.ts` but **not implemented** in `router.go` (missing feature, not a validated exploit).
- Admin `v-html` in workbench components uses local demo content; no stored XSS chain from CMS APIs validated.
- Passwords use bcrypt; no TLSConfig in-process (relies on reverse proxy per README).

## Suggested fixes (brief)

1. Fail closed if `JWT_SECRET` missing/weak; rotate; verify alg HS256; load role/`is_admin` from DB per request.
2. Enforce path/tenant checks on all user/role mutations; deny cross-scope by default; apply the same guard to `/user/update` password as `resetPasswordForUser`.
3. On role demotion, clear `is_admin` (and normalize `path`) in the same transaction; never trust JWT `is_admin` alone for permission short-circuit.
4. Separate access vs refresh with a `typ` claim; reject refresh tokens in `AuthMiddleware`.
5. Remove default passwords from seed/reset-admin; force random password + setup wizard.
6. Add permission + scope to `GET /user/:id` and `GET /role/permission/:id`.
7. Implement real TOTP verify on bind/login; require re-auth to unbind; generate QR locally.
8. Disallow CORS `*` when credentials enabled; explicit origin allowlist.
9. Require unique `VITE_APP_STORE_SECURE_KEY` at build time; prefer httpOnly cookie session store.
