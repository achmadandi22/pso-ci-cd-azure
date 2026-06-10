# Next.js 13 CRUD — CI/CD to Azure

A simple **Next.js 13** application that demonstrates CRUD (Create, Read, Update, Delete) operations backed by **MongoDB**. The repository also includes a **GitHub Actions** workflow that builds the app and deploys it to **Azure App Service** on every push to `main`.

## Features

- **Create** — add new products through a user-friendly form.
- **Read** — browse the existing products in a table.
- **Update** — edit the information of any product.
- **Delete** — remove a product with a confirmation prompt.

## Tech Stack

- Next.js 13 (App Router)
- MongoDB + Mongoose
- React Hook Form
- Bootstrap 5
- GitHub Actions + Azure App Service (CI/CD)

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/achmadandi22/pso-ci-cd-azure.git
cd pso-ci-cd-azure
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Copy the example file and fill in your own MongoDB connection string:

```bash
cp .env.example .env
```

| Variable      | Description                                              |
| ------------- | -------------------------------------------------------- |
| `MONGODB_URL` | MongoDB connection string (e.g. from MongoDB Atlas).    |

> **Note:** `.env` is git-ignored on purpose — never commit real credentials.

### 4. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Command         | Description                              |
| --------------- | ---------------------------------------- |
| `npm run dev`   | Start the development server.            |
| `npm run build` | Create a production build.               |
| `npm run start` | Run the production build.                |
| `npm run lint`  | Run ESLint.                              |

## Deployment (CI/CD)

The workflow in [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) builds the
app and deploys it to Azure App Service on every push to `main`. It relies on the
following GitHub repository settings:

**Secrets**

- `MONGODB_URL` — MongoDB connection string used at build time.
- `AZURE_WEBAPP_PUBLISH_PROFILE` — publish profile downloaded from the Azure App Service.

**Variables**

- `NODE_VERSION` — Node.js version to build with (e.g. `20`).
- `WEBAPP_NAME` — name of the target Azure Web App.

## License

This project is licensed under the [MIT License](LICENSE).
