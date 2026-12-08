
require("dotenv").config();

const express = require("express");
const session = require("express-session");
const MongoStore = require("connect-mongo").default;
const mongoose = require("mongoose");
const path = require("path");
const fs = require("fs");

const app = express();
const PORT = process.env.PORT || 3000;

app.set("trust proxy", 1);

app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// ===== SESSION =====

app.use(session({
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,

  store: MongoStore.create({
    mongoUrl: process.env.MONGO_URI,
    collectionName: "sessions"
  }),

  cookie: {
    httpOnly: true,
    sameSite: "lax",
    secure: process.env.NODE_ENV === "production",
    maxAge: 24 * 60 * 60 * 1000
  }
}));

// ===== ADMIN SETTINGS =====

const ADMIN_USER = process.env.ADMIN_USER || "admin";
const ADMIN_PASS = process.env.ADMIN_PASS;

// ===== MONGODB MODEL =====

const requestSchema = new mongoose.Schema({
  id: {
    type: Number,
    required: true,
    unique: true
  },
  name: {
    type: String,
    required: true
  },
  phone: {
    type: String,
    required: true
  },
  problem: {
    type: String,
    required: true
  },
  message: {
    type: String,
    default: ""
  },
  status: {
    type: String,
    default: "pending"
  },
  date: {
    type: String,
    default: ""
  }
}, {
  versionKey: false
});

const Request = mongoose.models.Request ||
  mongoose.model("Request", requestSchema);

// ===== DATABASE CONNECTION =====

let dbPromise;
let migrationPromise;

async function connectDB() {
  if (mongoose.connection.readyState === 1) {
    return;
  }

  if (!process.env.MONGO_URI) {
    throw new Error("MONGO_URI environment variable is missing");
  }

  if (!dbPromise) {
    dbPromise = mongoose.connect(process.env.MONGO_URI)
  .then(() => {
    console.log("MongoDB CONNECTED SUCCESSFULLY");
  })
  .catch(error => {
    dbPromise = null;
    throw error;
  });
  }

  await dbPromise;
}

// ===== MIGRATE EXISTING JSON DATA =====

async function migrateOldData() {
  if (!migrationPromise) {
    migrationPromise = (async () => {
      const existingCount = await Request.countDocuments();

      if (existingCount > 0) {
        console.log("MongoDB already contains requests. Migration skipped.");
        return;
      }

      const DB_FILE = path.join(__dirname, "request.json");

      if (!fs.existsSync(DB_FILE)) {
        console.log("No old request.json file found.");
        return;
      }

      const raw = fs.readFileSync(DB_FILE, "utf8").trim();

      if (!raw) return;

      const oldData = JSON.parse(raw);

      if (!Array.isArray(oldData) || oldData.length === 0) {
        return;
      }

      const migratedData = oldData.map(item => ({
        id: Number(item.id) || Date.now(),
        name: item.name || "",
        phone: item.phone || "",
        problem: item.problem || item.message || "",
        message: item.problem || item.message || "",
        status: item.status || "pending",
        date: item.date || new Date().toLocaleString("en-PK", {
          timeZone: "Asia/Karachi"
        })
      }));

      await Request.insertMany(migratedData);

      console.log(
        `${migratedData.length} old requests migrated to MongoDB.`
      );
    })().catch(error => {
      migrationPromise = null;
      throw error;
    });
  }

  await migrationPromise;
}

// ===== DATABASE MIDDLEWARE =====

async function ensureDatabase(req, res, next) {
  try {
    await connectDB();
    await migrateOldData();
    next();
  } catch (error) {
    console.error("Database Error:", error.message);

    res.status(500).json({
      success: false,
      error: "Database connection failed"
    });
  }
}

// ===== LOGIN MIDDLEWARE =====

function requireLogin(req, res, next) {
  if (req.session.loggedIn) {
    return next();
  }

  return res.status(401).json({
    error: "Unauthorized. Please login."
  });
}

// ===== PUBLIC PAGES =====

app.get("/", (req, res) => {
  res.sendFile(path.join(__dirname, "public", "index.html"));
});

app.get("/login", (req, res) => {
  res.sendFile(path.join(__dirname, "public", "login.html"));
});

// ===== LOGIN =====

app.post("/login", (req, res) => {
  const { username, password } = req.body;

  if (
    username === ADMIN_USER &&
    ADMIN_PASS &&
    password === ADMIN_PASS
  ) {
    req.session.loggedIn = true;
    return res.redirect("/admin");
  }

  res.send(
    "Invalid credentials ❌ <a href='/login'>Try Again</a>"
  );
});

// ===== LOGOUT =====

app.get("/logout", (req, res) => {
  req.session.destroy(() => {
    res.redirect("/login");
  });
});

// ===== PROTECTED ADMIN PAGE =====

app.get("/admin", requireLogin, (req, res) => {
  res.sendFile(path.join(__dirname, "public", "admin.html"));
});

app.get("/admin.html", requireLogin, (req, res) => {
  res.sendFile(path.join(__dirname, "public", "admin.html"));
});

// ===== STATIC FILES =====

app.use(express.static(path.join(__dirname, "public")));

// ===== SUBMIT CUSTOMER REQUEST =====

app.post("/submit-request", ensureDatabase, async (req, res) => {
  try {
    const name = req.body.name;
    const phone = req.body.phone;
    const problem = req.body.problem || req.body.message;

    if (
      !name || !phone || !problem ||
      !name.trim() || !phone.trim() || !problem.trim()
    ) {
      return res.status(400).json({
        success: false,
        error: "All fields are required"
      });
    }

    const newRequest = await Request.create({
      id: Date.now(),
      name: name.trim(),
      phone: phone.trim(),
      problem: problem.trim(),
      message: problem.trim(),
      status: "pending",
      date: new Date().toLocaleString("en-PK", {
        timeZone: "Asia/Karachi"
      })
    });

    res.json({
      success: true,
      message: "Request saved successfully",
      request: newRequest
    });

  } catch (error) {
    console.error("Submit Error:", error);

    res.status(500).json({
      success: false,
      error: "Could not save request"
    });
  }
});

// ===== GET ALL REQUESTS =====

app.get("/api/requests", ensureDatabase, requireLogin, async (req, res) => {
  try {
    const data = await Request.find().sort({ id: -1 });
    res.json(data);
  } catch (error) {
    console.error("Fetch Error:", error);

    res.status(500).json({
      error: "Could not fetch requests"
    });
  }
});

// ===== OLD ADMIN ROUTE =====

app.get("/requests", ensureDatabase, requireLogin, async (req, res) => {
  try {
    const data = await Request.find().sort({ id: -1 });
    res.json(data);
  } catch (error) {
    res.status(500).json({
      error: "Could not fetch requests"
    });
  }
});

// ===== UPDATE REQUEST =====

app.put("/update/:id", ensureDatabase, requireLogin, async (req, res) => {
  try {
    const { name, phone } = req.body;
    const problem = req.body.problem || req.body.message;

    if (
      !name || !phone || !problem ||
      !name.trim() || !phone.trim() || !problem.trim()
    ) {
      return res.status(400).json({
        success: false,
        error: "Name, phone and problem are required"
      });
    }

    const updated = await Request.findOneAndUpdate(
      { id: Number(req.params.id) },
      {
        name: name.trim(),
        phone: phone.trim(),
        problem: problem.trim(),
        message: problem.trim()
      },
      { new: true, runValidators: true }
    );

    if (!updated) {
      return res.status(404).json({
        success: false,
        error: "Request not found"
      });
    }

    res.json({
      success: true,
      message: "Request updated successfully"
    });

  } catch (error) {
    console.error("Update Error:", error);

    res.status(500).json({
      success: false,
      error: "Could not update request"
    });
  }
});

// ===== TOGGLE STATUS =====

app.post("/toggle/:id", ensureDatabase, requireLogin, async (req, res) => {
  try {
    const item = await Request.findOne({
      id: Number(req.params.id)
    });

    if (!item) {
      return res.status(404).json({
        success: false,
        error: "Request not found"
      });
    }

    item.status = item.status === "done" ? "pending" : "done";

    await item.save();

    res.json({
      success: true,
      status: item.status
    });

  } catch (error) {
    console.error("Toggle Error:", error);

    res.status(500).json({
      success: false,
      error: "Could not update status"
    });
  }
});

// ===== DELETE REQUEST =====

app.post("/delete/:id", ensureDatabase, requireLogin, async (req, res) => {
  try {
    const deleted = await Request.findOneAndDelete({
      id: Number(req.params.id)
    });

    if (!deleted) {
      return res.status(404).json({
        success: false,
        error: "Request not found"
      });
    }

    res.json({
      success: true,
      message: "Request deleted successfully"
    });

  } catch (error) {
    console.error("Delete Error:", error);

    res.status(500).json({
      success: false,
      error: "Could not delete request"
    });
  }
});

// ===== EXPORT FOR VERCEL =====

module.exports = app;

// ===== LOCAL SERVER =====

if (!process.env.VERCEL) {
  app.listen(PORT, () => {
    console.log(`Server running on http://localhost:${PORT}`);
  });
}

