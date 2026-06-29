Viewed 03_Proposed_System.md:4-18

Here is the complete, step-by-step guide to running the NeuroFlow project offline and locally on any other laptop or machine using your exact code. 

You can share these instructions with anyone who needs to evaluate or run your project.

### ⚙️ Phase 1: Prerequisites (One-time Setup)
Before running the code, the new machine must have the underlying runtime environments installed.
1. **Install Node.js:** Download and install Node.js (v18.x or v20.x recommended) from [nodejs.org](https://nodejs.org/).
2. **Install MongoDB (Local):** Download and install [MongoDB Community Server](https://www.mongodb.com/try/download/community). This will run a local database on the machine so the app can function completely offline without internet.

### 📂 Phase 2: Transferring the Code
1. Transfer the entire **`NeuroHub`** project folder to the new laptop using a USB flash drive, OR clone it via Git:
   ```bash
   git clone https://github.com/SahilShaikh-7/NeuroHub.git
   ```
2. Open a Terminal (or Command Prompt / PowerShell) and navigate into the project folder:
   ```bash
   cd path/to/NeuroHub
   ```

### 🔐 Phase 3: Environment Configuration
The project needs to know where the local database is located.
1. In the root of the `NeuroHub` folder (right next to `package.json`), create a new file named **`.env.local`**.
2. Open the file in any text editor (like Notepad or VS Code) and paste the following configuration:
   ```env
   MONGO_URL=mongodb://localhost:27017/neuroflow
   DB_NAME=neuroflow
   CORS_ORIGINS=*
   ```
   *(Note: This tells the Next.js server to connect to the offline database you installed in Phase 1).*

### 📦 Phase 4: Installation & Execution
1. In your terminal (make sure you are still inside the `NeuroHub` folder), install all project dependencies by running:
   ```bash
   npm install
   ```
   *(If you encounter peer dependency errors, run `npm install --legacy-peer-deps` instead).*
2. Once the installation is complete, start the local development server:
   ```bash
   npm run dev
   ```

### 🌐 Phase 5: Accessing the Application
1. Open any web browser (Chrome, Edge, Firefox).
2. Go to the following URL:
   👉 **http://localhost:3000**
3. The NeuroFlow landing page will appear! You can now register a new local account and use the system completely offline.

---

**💡 Important Cross-Platform Note:** 
In your `package.json`, the `"dev"` script currently uses the Windows-specific command `set NODE_OPTIONS=...`. If the *other* laptop happens to be a **Mac or Linux** machine, that command will throw an error. 
If transferring to Mac/Linux, they simply need to change the `"dev"` script inside `package.json` to:
`"dev": "NODE_OPTIONS=--max-old-space-size=512 next dev --hostname 0.0.0.0 --port 3000"`