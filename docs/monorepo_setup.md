# Monorepo Implementation Guide (pnpm + Turborepo)

This guide details how to set up the **FitPulse** engineering architecture. We will use a Monorepo to manage the Backend, Admin Web, Dashboard, and Mobile App in a single repository. This is an industry-standard best practice for full-stack projects.

## 1. Project Structure

We will recognize the folder structure as follows:

```text
fitpulse-monorepo/
├── apps/
│   ├── api/                 # NestJS Backend
│   ├── admin/               # React + Vite (Manager Admin)
│   ├── dashboard/           # Vue 3 + Vite (Data Screen)
│   └── mobile/              # React Native (Expo)
├── packages/
│   ├── ui/                  # Shared UI components (optional)
│   ├── ts-config/           # Shared TypeScript configuration
│   └── eslint-config/       # Shared Linting rules
├── package.json             # Root configuration
├── pnpm-workspace.yaml      # pnpm config
└── turbo.json               # Turborepo pipeline config
```

## 2. Prerequisites
*   Node.js (v18 or v20 LTS)
*   pnpm (Install via `npm install -g pnpm`)

## 3. Step-by-Step Initialization

### Step 1: Initialize Root
Run these commands in your terminal to create the scaffold.

```bash
mkdir fitpulse-monorepo
cd fitpulse-monorepo
pnpm init
# Create the pnpm-workspace.yaml file
echo "packages:\n  - 'apps/*'\n  - 'packages/*'" > pnpm-workspace.yaml
```

> [!CAUTION]
> **Windows PowerShell Users**: The `echo > filename` command in PowerShell creates UTF-16 files by default, which causes errors in pnpm (`null byte is not allowed`).
> **Fix**: Create the `pnpm-workspace.yaml` file manually in VS Code and save it (VS Code defaults to UTF-8), or use `Set-Content -Encoding UTF8` if scripting.

### Step 2: Install Turborepo
```bash
pnpm add turbo -D -w
```
Create a `turbo.json` file in the root:
```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**", "!.next/cache/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "lint": {}
  }
}
```

### Step 3: Create Applications

#### A. Backend (NestJS)
```bash
cd apps
# Install Nest CLI globally if not present: npm i -g @nestjs/cli
nest new api --package-manager pnpm
# (Choose pnpm when asked, or delete package-lock.json and run pnpm install)
```

#### B. Admin Web (React)
```bash
# Inside apps/ folder
pnpm create vite admin --template react-ts
```

#### C. Dashboard (Vue 3)
```bash
# Inside apps/ folder
pnpm create vite dashboard --template vue-ts
```

#### D. Mobile (React Native / Expo)
```bash
# Inside apps/ folder
npx create-expo-app mobile -t expo-template-blank-typescript
```

### Step 4: Root `package.json` Scripts
Add these scripts to your root `package.json` to control everything at once:

```json
"scripts": {
  "dev": "turbo run dev",
  "build": "turbo run build",
  "lint": "turbo run lint",
  "clean": "turbo run clean"
}
```

## 4. Why this setup?

1.  **Unified Command**: `pnpm dev` in the root will start the API, the Admin, the Dashboard, and the Mobile metro bundler *all at the same time*.
2.  **Code Sharing**: If you make a Typescript Interface (e.g., `User` type) in `packages/ui` or a `shared` folder, both the NestJS backend and React frontend can import it. No more syncing types manually!
3.  **Resume Power**: This shows you understand "Modern CI/CD" and "Developer Experience (DX)".

## 5. Next Action
Once you approve this structure, I can help you run the specific commands to generate the files, or you can run them yourself.
