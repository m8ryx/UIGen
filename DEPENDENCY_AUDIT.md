# Dependency Audit Report

**Date:** 2025-12-28
**Project:** UIGen

## Executive Summary

This audit identified **7 security vulnerabilities** (1 critical, 5 moderate, 1 low) and several outdated packages. The most critical issue is a Remote Code Execution vulnerability in Next.js that requires immediate attention.

**Total dependencies:** 756 (200 prod, 520 dev, 127 optional)

---

## 🚨 Critical Security Vulnerabilities

### 1. Next.js - Remote Code Execution (CRITICAL)

**Current version:** 15.3.3
**Severity:** Critical (CVSS 10.0)
**CVE:** GHSA-9qr9-h5gf-34mp

**Issue:** RCE vulnerability in React flight protocol allows attackers to execute arbitrary code.

**Fix:** Upgrade to Next.js 15.5.9 or higher

```bash
npm install next@15.5.9
```

**Additional Next.js vulnerabilities fixed in 15.5.9:**
- Cache Key Confusion for Image Optimization (Moderate)
- Content Injection for Image Optimization (Moderate)
- SSRF via Improper Middleware Redirect (Moderate)
- Server Actions Source Code Exposure (Moderate)
- Denial of Service with Server Components (High)

---

## ⚠️ Moderate Security Vulnerabilities

### 2. AI SDK - Multiple Issues

**Current version:** 4.3.16
**Severity:** Moderate
**Issues:**
- File type whitelist bypass (GHSA-rwvc-j5jr-mgvh) - CVSS 3.7
- XSS via jsondiffpatch dependency (GHSA-33vc-wfww-vjfv) - CVSS 4.7

**Fix:** Upgrade to AI SDK 6.0.3

```bash
npm install ai@6.0.3
npm install @ai-sdk/anthropic@3.0.1
```

**⚠️ Breaking Changes:** AI SDK 6.x is a major version upgrade. Review the [migration guide](https://sdk.vercel.ai/docs/upgrading).

### 3. Vite - Path Traversal Issues

**Severity:** Moderate
**Issues:**
- Can serve files outside public directory (GHSA-g4jq-h2w9-997c)
- server.fs settings not applied to HTML (GHSA-jqfw-vq24-v9c3)
- server.fs.deny bypass on Windows (GHSA-93m4-6634-74q7)

**Fix:** Automatically resolved when updating vitest (uses latest vite)

### 4. mdast-util-to-hast - Unsanitized Class Attribute

**Severity:** Moderate
**CVE:** GHSA-4fh9-h7wg-q85m

Used by react-markdown dependency. Auto-fixed via npm audit fix.

### 5. js-yaml - Prototype Pollution

**Severity:** Moderate (CVSS 5.3)
**CVE:** GHSA-mh29-5h37-fv8m

Transitive dependency. Auto-fixed via npm audit fix.

---

## 📊 Outdated Packages

### High-Priority Updates

| Package | Current | Latest | Type | Notes |
|---------|---------|--------|------|-------|
| **next** | 15.3.3 | 16.1.1 | Major | Security fixes in 15.5.9, new features in 16.x |
| **ai** | 4.3.16 | 6.0.3 | Major | Security fixes, breaking changes |
| **@ai-sdk/anthropic** | 1.2.12 | 3.0.1 | Major | Required for AI SDK 6.x compatibility |
| **@prisma/client** | 6.10.1 | 7.2.0 | Major | Performance improvements, new features |
| **react-resizable-panels** | 3.0.3 | 4.0.16 | Major | Bug fixes and improvements |

### Medium-Priority Updates

| Package | Current | Latest | Type |
|---------|---------|--------|------|
| lucide-react | 0.517.0 | 0.562.0 | Minor |
| @radix-ui/react-* | Various | Latest | Patch |
| @tailwindcss/typography | 0.5.16 | 0.5.19 | Patch |

---

## 🎯 Recommendations

### Immediate Actions (Critical)

1. **Update Next.js to 15.5.9+ immediately**
   ```bash
   npm install next@15.5.9 eslint-config-next@15.5.9
   ```
   - Fixes critical RCE vulnerability
   - Maintains compatibility with current codebase
   - Test thoroughly after update

2. **Update AI SDK with caution**
   ```bash
   npm install ai@6.0.3 @ai-sdk/anthropic@3.0.1
   ```
   - Major version upgrade with breaking changes
   - Review migration guide carefully
   - Update API route handlers and streaming logic
   - Key breaking changes to check:
     - Tool calling API changes
     - Streaming response format
     - Message format changes

3. **Run automated fixes**
   ```bash
   npm audit fix
   ```
   - Fixes vite, mdast-util-to-hast, js-yaml, @eslint/plugin-kit vulnerabilities

### Short-Term Actions (1-2 weeks)

4. **Update Prisma to v7**
   ```bash
   npm install @prisma/client@latest prisma@latest
   npx prisma generate
   npx prisma migrate dev
   ```
   - Major performance improvements
   - Review breaking changes in [Prisma 7 upgrade guide](https://www.prisma.io/docs/guides/upgrade-guides/upgrading-versions/upgrading-to-prisma-7)
   - Custom output path may require adjustment

5. **Update other dependencies**
   ```bash
   npm install lucide-react@latest react-resizable-panels@latest
   ```

### Long-Term Considerations

6. **Consider Next.js 16 upgrade**
   - Current: 15.3.3
   - Latest: 16.1.1
   - Wait for 16.x to stabilize (currently in early release)
   - Review [Next.js 16 upgrade guide](https://nextjs.org/docs/upgrading) when ready

7. **Dependency hygiene**
   - All dependencies are actively used (verified via code search)
   - No bloat detected - all packages serve specific purposes
   - Consider implementing automated dependency audits in CI/CD

---

## 🔍 Dependency Analysis: Bloat Assessment

All dependencies were verified as actively used in the codebase:

- ✅ **@babel/standalone** - Used for in-browser JSX transformation (`src/lib/transform/jsx-transformer.ts`)
- ✅ **@monaco-editor/react** - Code editor component (`src/components/editor/CodeEditor.tsx`)
- ✅ **@radix-ui/** (7 packages) - UI components (dialogs, popovers, tabs, etc.)
- ✅ **tw-animate-css** - Imported in `src/app/globals.css` for animations
- ✅ **cmdk** - Command palette component (`src/components/ui/command.tsx`)
- ✅ **react-markdown** - Markdown rendering in chat interface
- ✅ **bcrypt** - Password hashing for authentication
- ✅ **jose** - JWT token handling
- ✅ **prisma** - Database ORM with SQLite

**Verdict:** No unnecessary dependencies detected. All packages serve specific purposes in the application.

---

## 📋 Implementation Checklist

### Phase 1: Security Fixes (Do Today)
- [ ] Update Next.js to 15.5.9
- [ ] Run `npm audit fix` for automated fixes
- [ ] Test application thoroughly
- [ ] Verify authentication still works
- [ ] Verify preview system still works

### Phase 2: AI SDK Migration (This Week)
- [ ] Review AI SDK v6 migration guide
- [ ] Update AI SDK and Anthropic provider
- [ ] Update `/api/chat/route.ts` for new API
- [ ] Update chat context for new streaming format
- [ ] Test tool calling (str_replace_editor, file_manager)
- [ ] Verify mock provider still works
- [ ] Test with and without ANTHROPIC_API_KEY

### Phase 3: Other Updates (Next Week)
- [ ] Update Prisma to v7
- [ ] Regenerate Prisma client
- [ ] Test database operations
- [ ] Update other minor dependencies
- [ ] Run full test suite

---

## 🧪 Testing Strategy

After each update phase:

1. **Automated Tests**
   ```bash
   npm test
   ```

2. **Development Server**
   ```bash
   npm run dev
   ```

3. **Manual Testing Checklist**
   - [ ] User authentication (login/logout)
   - [ ] Project creation
   - [ ] Chat interface with AI responses
   - [ ] Code generation and editing
   - [ ] Preview frame rendering
   - [ ] File system operations (create/edit/delete)
   - [ ] Code editor functionality
   - [ ] Database persistence

4. **Build Test**
   ```bash
   npm run build
   npm start
   ```

---

## 📚 Additional Resources

- [Next.js Security Advisories](https://github.com/vercel/next.js/security/advisories)
- [AI SDK v6 Migration Guide](https://sdk.vercel.ai/docs/upgrading)
- [Prisma 7 Upgrade Guide](https://www.prisma.io/docs/guides/upgrade-guides/upgrading-versions/upgrading-to-prisma-7)
- [npm audit documentation](https://docs.npmjs.com/cli/v10/commands/npm-audit)

---

## Notes

- Total package count (756) is reasonable for a Next.js application with AI, database, and UI components
- The Babel Standalone package (~2MB) is necessary for in-browser JSX transformation
- Consider adding `npm audit` to pre-commit hooks or CI/CD pipeline
- Monitor for updates weekly using `npm outdated`
