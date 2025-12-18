Perform a security and best practices audit for TypeScript/JavaScript projects:

1. **Security scanning:**

   - Search for hardcoded credentials:
     - API keys, JWT secrets, database passwords
     - Third-party service tokens (Stripe, SendGrid, etc.)
     - OAuth client secrets
     - Database connection strings
     - Environment variable leaks in client-side code
   - Check for exposed secrets in:
     - Environment files (.env, .env.local, .env.production)
     - Configuration files (next.config.js, webpack.config.js)
     - Package.json scripts
     - Git history and commits
     - Client-side bundles (check for server secrets in frontend)

2. **Code-level security:**
   **Frontend (React/TypeScript):**

   - XSS vulnerabilities (dangerouslySetInnerHTML usage)
   - CSRF token implementation
   - Insecure direct object references
   - Client-side authentication logic flaws
   - Sensitive data in localStorage/sessionStorage
   - Third-party script security (CDN integrity)
   - Content Security Policy implementation

   **Backend (Node.js/TypeScript):**

   - SQL injection in raw queries
   - NoSQL injection (if using MongoDB alongside)
   - GraphQL injection and query depth limiting
   - Authentication bypass vulnerabilities
   - Authorization logic flaws
   - Prototype pollution
   - Path traversal in file operations
   - Command injection in child_process calls

3. **GraphQL-specific security:**

   - Query depth limiting implementation
   - Query complexity analysis
   - Rate limiting per resolver
   - Field-level authorization
   - Introspection disabled in production
   - Query timeout mechanisms
   - Batch query DoS protection
   - Schema validation bypass attempts

4. **Database security (PostgreSQL):**

   - Connection string security
   - SQL injection in dynamic queries
   - Parameterized query usage
   - Database user privilege escalation
   - Row Level Security (RLS) implementation
   - Audit logging configuration
   - Connection pooling security
   - Migration script security

5. **Authentication & Authorization:**

   - JWT token security (algorithm, expiration, storage)
   - Session management
   - Password hashing implementation (bcrypt usage)
   - OAuth flow security
   - RBAC/ABAC implementation
   - Multi-factor authentication
   - Account lockout mechanisms
   - Password reset flow security

6. **File permissions audit:**

   - Check executable scripts have proper permissions
   - Verify no world-writable configuration files
   - Ensure .env files are not committed
   - Validate SSH keys and certificates permissions
   - Check Docker container user permissions

7. **Frontend security:**

   - Bundle analysis for exposed secrets
   - Source map security in production
   - Dependency vulnerabilities in node_modules
   - CDN and external resource integrity
   - Browser security headers implementation
   - HTTPS enforcement
   - Secure cookie settings

8. **API security:**

   - CORS configuration validation
   - Rate limiting implementation
   - Input validation and sanitization
   - Error message information disclosure
   - API versioning security
   - Request size limits
   - File upload security

9. **Best practices review:**

   - Error handling without information leakage
   - Proper logging without sensitive data exposure
   - Environment-specific configurations
   - Graceful degradation and failover
   - Security headers (HSTS, CSP, X-Frame-Options)
   - Input validation and output encoding

10. **Framework/Library specific:**
    **React:**

    - Component security anti-patterns
    - State management security (Redux, Context)
    - Router security configuration
    - Third-party component vulnerabilities

    **Node.js/Express:**

    - Middleware security configuration
    - Express.js security best practices
    - Helmet.js implementation
    - CORS middleware configuration

    **TypeScript:**

    - Type safety for security-critical operations
    - Any type usage in security contexts
    - Strict mode configuration

11. **Infrastructure security:**

    - Docker container security scanning
    - Package.json audit results
    - npm/yarn security advisories
    - CI/CD pipeline security
    - Environment variable management
    - Secrets management (AWS Secrets Manager, etc.)

12. **Generate audit report:**

    ````markdown
    # TypeScript/React/GraphQL Security Audit Report

    Generated: [timestamp]
    Project Type: TypeScript/JavaScript with React + GraphQL + PostgreSQL

    ## Critical Issues (Immediate Action Required)

    - [CVE-2023-XXXXX] Vulnerable React dependency: react@version
    - [SEC001] JWT secret hardcoded in src/config/auth.ts:12
    - [SEC002] SQL injection in src/resolvers/user.ts:45

    ## High Priority (Fix Soon)

    - [SEC003] Missing GraphQL query depth limiting
    - [SEC004] XSS vulnerability in src/components/UserProfile.tsx:89
    - [SEC005] Database connection string in environment file

    ## Medium Priority (Plan to Fix)

    - [SEC006] Missing CORS configuration
    - [SEC007] Weak password hashing algorithm
    - [SEC008] Missing rate limiting on GraphQL endpoint

    ## Low Priority (Best Practice)

    - [BP001] Consider implementing CSP headers
    - [BP002] Add request/response logging middleware
    - [BP003] Implement query complexity analysis

    ## Frontend Security

    - Bundle size: [size] MB
    - Source maps in production: [Yes/No]
    - Exposed API endpoints: [count]
    - Third-party dependencies: [vulnerable count]/[total count]

    ## Backend Security

    - GraphQL introspection: [Enabled/Disabled]
    - Authentication method: [JWT/Session/Other]
    - Database connections: [Secure/Insecure]
    - Error handling: [Secure/Exposes internals]

    ## Database Security

    - Connection encryption: [Yes/No]
    - Row Level Security: [Enabled/Disabled]
    - Audit logging: [Enabled/Disabled]
    - Backup encryption: [Yes/No]

    ## Compliance Status

    - OWASP Top 10 2021: [Status]
    - GraphQL Security Best Practices: [Status]
    - React Security Guidelines: [Status]
    - Node.js Security Checklist: [Status]

    ## Remediation Commands

    ### Update vulnerable dependencies:

    ```bash
    npm audit fix
    yarn audit --fix
    ```
    ````

    ### GraphQL security middleware example:

    ```typescript
    import depthLimit from "graphql-depth-limit";
    import costAnalysis from "graphql-cost-analysis";

    const server = new ApolloServer({
      validationRules: [depthLimit(10), costAnalysis()],
    });
    ```

    ### Security headers middleware:

    ```typescript
    import helmet from "helmet";
    app.use(
      helmet({
        contentSecurityPolicy: {
          directives: {
            defaultSrc: ["'self'"],
            styleSrc: ["'self'", "'unsafe-inline'"],
          },
        },
      })
    );
    ```

    ## Summary

    - Total issues found: X
    - Critical: X, High: X, Medium: X, Low: X
    - Frontend vulnerabilities: X
    - Backend vulnerabilities: X
    - Database security issues: X
    - Estimated remediation time: X hours
    - Recommended immediate actions: [prioritized list]

    ## Next Steps

    1. Address all critical issues within 24 hours
    2. Implement GraphQL security middleware
    3. Set up automated security scanning in CI/CD
    4. Establish regular dependency update schedule
    5. Conduct penetration testing on GraphQL endpoints

    ```

    ```

**Save report to:** `/tmp/typescript-security-audit-[timestamp].md`

**Additional scanning commands to run:**

```bash
# Frontend security scan
npm audit
yarn audit

# Check for secrets in code
git secrets --scan
truffleHog --regex --entropy=False .

# GraphQL schema analysis
graphql-schema-linter schema.graphql

# Bundle analysis
npx webpack-bundle-analyzer build/static/js/*.js

# TypeScript strict checks
npx tsc --noEmit --strict
```
