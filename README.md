# Figma Gallery with Payload CMS + Supabase

This is a [Next.js](https://nextjs.org) project with [Payload CMS](https://payloadcms.com) and [Supabase](https://supabase.com) integrated for content management.

## Local Setup

### 1. Install Dependencies

```bash
pnpm install
```

### 2. Set up Supabase

1. Create a free account at [Supabase](https://supabase.com)
2. Create a new project
3. Go to **Settings** > **Database**
4. Copy the **Connection string** (URI format)
   - It looks like: `postgresql://postgres:[YOUR-PASSWORD]@db.[PROJECT-REF].supabase.co:5432/postgres`

### 3. Configure Environment Variables

Create a `.env.local` file in the root directory:

```env
# Payload CMS Secret (minimum 32 characters)
PAYLOAD_SECRET=your-secret-key-change-this-in-production-min-32-characters

# Supabase Database Connection
# Use the connection string from Supabase dashboard
DATABASE_URI=postgresql://postgres:your-password@db.your-project-ref.supabase.co:5432/postgres
# Or use POSTGRES_URL (Vercel provides this automatically with Supabase integration)
# POSTGRES_URL=postgresql://postgres:your-password@db.your-project-ref.supabase.co:5432/postgres

# Next.js Configuration
NEXT_PUBLIC_SERVER_URL=http://localhost:3000
```

### 4. Run the Development Server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Payload CMS Admin Panel

Access the Payload CMS admin panel at: [http://localhost:3000/admin](http://localhost:3000/admin)

First time setup:
1. Create your first admin user
2. Start adding Products and Categories
3. Upload media files for your products

## Collections

- **Products**: Manage product listings (title, subtitle, description, price, images)
- **Categories**: Manage product categories
- **Media**: Upload and manage images and files
- **Users**: Manage admin users

## Deploy to Vercel

### Option 1: Deploy via Vercel Dashboard

1. Push your code to GitHub/GitLab/Bitbucket
2. Go to [Vercel Dashboard](https://vercel.com)
3. Click **"New Project"**
4. Import your repository
5. Configure environment variables:
   - `PAYLOAD_SECRET`: Generate a secure random string (min 32 chars)
   - `DATABASE_URI`: Your Supabase connection string
   - `NEXT_PUBLIC_SERVER_URL`: Your Vercel deployment URL (set automatically)
6. Click **"Deploy"**

### Option 2: Deploy via Vercel CLI

1. Install Vercel CLI:
   ```bash
   npm i -g vercel
   ```

2. Login to Vercel:
   ```bash
   vercel login
   ```

3. Deploy:
   ```bash
   vercel
   ```

4. Set environment variables:
   ```bash
   vercel env add PAYLOAD_SECRET
   vercel env add DATABASE_URI
   ```

### Option 3: Connect Supabase in Vercel (Recommended)

1. In your Vercel project dashboard, go to **Settings** > **Integrations**
2. Connect **Supabase** integration
3. This automatically sets `POSTGRES_URL` environment variable
4. Update `payload.config.ts` to use `POSTGRES_URL` if using this method

### Environment Variables for Production

Make sure to set these in your Vercel project settings:

- `PAYLOAD_SECRET`: A secure random string (use `openssl rand -base64 32` to generate)
- `DATABASE_URI`: Your Supabase connection string
- `NEXT_PUBLIC_SERVER_URL`: Your Vercel deployment URL (e.g., `https://your-project.vercel.app`)

## Development

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API
- [Payload CMS Documentation](https://payloadcms.com/docs) - learn about Payload CMS
- [Supabase Documentation](https://supabase.com/docs) - learn about Supabase
- [Vercel Documentation](https://vercel.com/docs) - learn about deploying to Vercel
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial
