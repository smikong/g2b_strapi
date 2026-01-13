# Deploy to Strapi Cloud - Quick Guide

## ✅ Repository Successfully Pushed!

Your Strapi project is now on GitHub:
**https://github.com/smikong/g2b_strapi**

## 🚀 Deploy to Strapi Cloud (2 Options)

### Option 1: Deploy from GitHub (Recommended)

1. **Go to Strapi Cloud**
   - Visit: https://cloud.strapi.io
   - Sign in or create an account

2. **Create New Project**
   - Click "Create Project"
   - Select "Deploy from GitHub"

3. **Connect Repository**
   - Authorize Strapi to access your GitHub
   - Select repository: `smikong/g2b_strapi`
   - Select branch: `main`

4. **Configure & Deploy**
   - Click "Deploy"
   - Wait for deployment (2-5 minutes)
   - You'll get a URL like: `https://g2b-strapi-xxx.strapiapp.com`

### Option 2: Deploy via CLI

```bash
cd /Users/smikong/projects/g2b_strapi

# Login to Strapi Cloud
npm run strapi login

# Deploy
npm run strapi deploy
```

## 📝 After Deployment

### 1. Access Admin Panel
Your admin panel will be at:
```
https://your-project-name.strapiapp.com/admin
```

### 2. Create Admin Account
- First visit will prompt you to create an admin account
- Use a strong password
- Enable 2FA for security

### 3. Create Content Type "Palyazat"

Go to **Content-Type Builder** → **Create new collection type**

Name: `palyazat` (singular)

**Add these fields:**

| Field Name | Type | Settings |
|------------|------|----------|
| cim | Text (Short) | Required |
| leiras | Rich Text | Required |
| hatarido | Date | Required |
| tamogatas_osszege | Text (Short) | Optional |
| jogosultak | Enumeration | Required, Values: `Lakossági`, `Vállalati`, `Önkormányzati` |
| link | Text (Short) | Optional |
| slug | UID (from cim) | Required, Unique |
| aktiv | Boolean | Default: true |

**Save** and wait for server restart.

### 4. Configure API Permissions

1. Go to **Settings** → **Users & Permissions Plugin** → **Roles**
2. Click **Public** role
3. Expand **Palyazat** permissions
4. Enable:
   - ✅ `find` - Get list of entries
   - ✅ `findOne` - Get single entry
5. **Save**

### 5. Add Sample Tender

Go to **Content Manager** → **Palyazatok** → **Create new entry**

Sample data:
```
Cim: Lakossági energiatároló program
Leiras: A támogatás összege: 2,5 millió Ft vissza nem térítendő támogatás.

Az otthoni energiatároló ára átlagosan ~3,2 millió Ft, de pályázattal ez akár 700 ezer Ft-ból is kivitelezhető.

Az pályázhat, akinek van napeleme, vagy vállalja a napelemes rendszer kivitelezés megvalósítását.
Hatarido: 2026-03-15
Tamogatas_osszege: 2,5 millió Ft vissza nem térítendő támogatás
Jogosultak: Lakossági
Slug: lakossagi-energiatarolo-program (auto-generated)
Aktiv: ✅ true
```

**Save** and **Publish**

### 6. Test API

Test your API endpoint:
```bash
curl https://your-project-name.strapiapp.com/api/palyazatok
```

Expected response:
```json
{
  "data": [
    {
      "id": 1,
      "documentId": "...",
      "cim": "Lakossági energiatároló program",
      ...
    }
  ],
  "meta": {...}
}
```

## 🔗 Connect Frontend

### 1. Update Environment Variable

In your Next.js project (g2b), update `.env.local`:
```bash
NEXT_PUBLIC_STRAPI_API_URL=https://your-project-name.strapiapp.com
```

### 2. Test Locally

```bash
cd /Users/smikong/projects/g2b
npm run dev
```

Visit http://localhost:3000 and check if tenders load.

### 3. Update Netlify

1. Go to Netlify Dashboard
2. Select your site
3. Go to **Site settings** → **Environment variables**
4. Add/Update:
   - **Key**: `NEXT_PUBLIC_STRAPI_API_URL`
   - **Value**: `https://your-project-name.strapiapp.com`
5. **Save**
6. Trigger a new deploy

## 🎯 Verification Checklist

- [ ] Strapi Cloud project deployed
- [ ] Admin account created
- [ ] Content type "Palyazat" created with all fields
- [ ] API permissions configured (Public role)
- [ ] Sample tender added and published
- [ ] API endpoint tested and working
- [ ] Frontend `.env.local` updated
- [ ] Local development tested
- [ ] Netlify environment variable updated
- [ ] Production site tested

## 📊 Strapi Cloud Dashboard

Your Strapi Cloud dashboard shows:
- **Project status** (running/stopped)
- **API URL** (copy this for frontend)
- **Admin panel link**
- **Usage metrics** (storage, bandwidth)
- **Backups** (automatic daily backups)
- **Settings** (environment variables, custom domains)

## 🔄 Continuous Deployment

### Auto-Deploy from GitHub

Once connected, every push to the `main` branch will:
1. Trigger automatic deployment
2. Rebuild Strapi
3. Apply any schema changes
4. Restart the server

### Manual Deploy

To manually trigger a deploy:
1. Go to Strapi Cloud Dashboard
2. Select your project
3. Click "Redeploy"

## 🆘 Troubleshooting

### Issue: Deployment Failed

**Solution:**
1. Check build logs in Strapi Cloud dashboard
2. Ensure all dependencies are in `package.json`
3. Check Node version compatibility

### Issue: Can't Access Admin

**Solution:**
1. Verify URL is correct
2. Clear browser cache
3. Check if project is running in dashboard

### Issue: API Returns 403 Forbidden

**Solution:**
1. Check API permissions are set to Public
2. Verify content is published (not draft)
3. Check `aktiv` field is true

### Issue: Frontend Can't Connect

**Solution:**
1. Verify `NEXT_PUBLIC_STRAPI_API_URL` is correct
2. Test API directly with curl
3. Check CORS settings (usually automatic)
4. Rebuild Next.js project

## 📚 Resources

- **Strapi Cloud Docs**: https://docs.strapi.io/cloud/intro
- **Strapi API Docs**: https://docs.strapi.io/dev-docs/api/rest
- **GitHub Repo**: https://github.com/smikong/g2b_strapi
- **Support**: https://discord.strapi.io

## 🎉 Success!

Once completed, you'll have:
- ✅ Strapi Cloud hosting your CMS
- ✅ Admin panel for content management
- ✅ RESTful API for frontend
- ✅ Automatic backups
- ✅ SSL certificate
- ✅ CDN for fast delivery

---

**Repository**: https://github.com/smikong/g2b_strapi
**Status**: ✅ Ready for deployment
**Next Step**: Go to https://cloud.strapi.io and deploy!
