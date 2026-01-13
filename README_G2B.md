# G2B Consulting - Strapi CMS Backend

This is the Strapi CMS backend for the G2B Consulting website's tender (pályázatok) management.

## 🚀 Quick Start

### Local Development

```bash
# Install dependencies (already done)
npm install

# Start Strapi in development mode
npm run develop
```

Admin panel will be available at: http://localhost:1337/admin

### First Time Setup

1. **Create Admin User**
   - On first run, you'll be prompted to create an admin account
   - Fill in your details and remember your credentials

2. **Create Content Type: Palyazat**
   
   Go to **Content-Type Builder** and create a collection type named `palyazat` with these fields:

   | Field | Type | Settings |
   |-------|------|----------|
   | cim | Text (Short) | Required |
   | leiras | Rich Text | Required |
   | hatarido | Date | Required |
   | tamogatas_osszege | Text (Short) | Optional |
   | jogosultak | Enumeration | Required, Values: `Lakossági`, `Vállalati`, `Önkormányzati` |
   | link | Text (Short) | Optional |
   | slug | UID (from cim) | Required, Unique |
   | aktiv | Boolean | Default: true |

3. **Configure API Permissions**
   
   - Go to **Settings** → **Users & Permissions** → **Public**
   - Enable `find` and `findOne` for `palyazat`
   - Save

4. **Add Content**
   
   - Go to **Content Manager** → **Palyazatok**
   - Click **Create new entry**
   - Fill in the tender details
   - Save and Publish

## ☁️ Deploy to Strapi Cloud

### Option 1: From Git Repository

1. Push this project to GitHub
2. Go to [Strapi Cloud](https://cloud.strapi.io)
3. Create new project → Deploy from GitHub
4. Select your repository
5. Deploy

### Option 2: Using CLI

```bash
# Login to Strapi Cloud
npm run strapi login

# Deploy
npm run strapi deploy
```

## 🔗 Connect to Frontend

After deploying to Strapi Cloud, you'll get a URL like:
```
https://your-project-name.strapiapp.com
```

Update the frontend's `.env.local`:
```bash
NEXT_PUBLIC_STRAPI_API_URL=https://your-project-name.strapiapp.com
```

## 📝 Sample Tender Data

Here's example data for testing:

```json
{
  "cim": "Lakossági energiatároló program",
  "leiras": "A támogatás összege: 2,5 millió Ft vissza nem térítendő támogatás.\n\nAz otthoni energiatároló ára átlagosan ~3,2 millió Ft, de pályázattal ez akár 700 ezer Ft-ból is kivitelezhető.\n\nAz pályázhat, akinek van napeleme, vagy vállalja a napelemes rendszer kivitelezés megvalósítását.",
  "hatarido": "2026-03-15",
  "tamogatas_osszege": "2,5 millió Ft vissza nem térítendő támogatás",
  "jogosultak": "Lakossági",
  "slug": "lakossagi-energiatarolo-program",
  "aktiv": true
}
```

## 🛠️ Available Commands

```bash
# Development mode (auto-reload on changes)
npm run develop

# Start production server
npm run start

# Build admin panel
npm run build

# Deploy to Strapi Cloud
npm run deploy

# Show all commands
npm run strapi
```

## 📚 Documentation

For detailed setup instructions, see the main project documentation:
- `STRAPI_CLOUD_SETUP.md` in the frontend project

## 🔧 Configuration

- **Database**: SQLite (development) - Located in `.tmp/data.db`
- **For Production**: Use PostgreSQL (automatically configured on Strapi Cloud)
- **Media**: Local filesystem (development), Cloud storage (production)

## 🔐 Security Notes

1. Never commit `.env` file
2. Use strong admin password
3. Keep Strapi updated
4. Enable 2FA on Strapi Cloud
5. Regular backups (automatic on Cloud)

## 📦 Project Structure

```
g2b_strapi/
├── config/          # Configuration files
├── database/        # Database files (SQLite in dev)
├── public/          # Public assets
├── src/
│   └── api/         # API endpoints (auto-generated)
├── .env             # Environment variables (don't commit)
└── package.json     # Dependencies
```

## 🌐 API Endpoints

Once configured, your API will be available at:

```bash
# Get all active tenders
GET /api/palyazatok?filters[aktiv][$eq]=true

# Get tender by slug
GET /api/palyazatok?filters[slug][$eq]=your-slug

# Get tender by ID
GET /api/palyazatok/:id
```

## 🆘 Support

- [Strapi Documentation](https://docs.strapi.io)
- [Strapi Cloud Docs](https://docs.strapi.io/cloud/intro)
- [Strapi Discord](https://discord.strapi.io)

---

**Created**: January 13, 2026
**Strapi Version**: 5.33.2
**Project**: G2B Consulting Website
