#!/usr/bin/env node

const https = require("https");
const fs = require("fs");
const path = require("path");
const os = require("os");
const tar = require("tar");

const REPO_OWNER = "Superrrcharrrged";
const REPO_NAME = "llm-constitution";
const VERSION = "v1.0.0";

const TMP_DIR = fs.mkdtempSync(path.join(os.tmpdir(), "llm-constitution-"));
const ARCHIVE_URL = `https://github.com/${REPO_OWNER}/${REPO_NAME}/archive/refs/tags/${VERSION}.tar.gz`;

const TARGET_DIR = path.resolve(process.cwd(), ".llm");
const FILES = ["SYSTEM.md", "WORKFLOW.md", "TESTING.md", "RESET.md"];

function download(url, dest) {
  return new Promise((resolve, reject) => {
    const file = fs.createWriteStream(dest);
    https.get(url, response => {
      if (response.statusCode !== 200) {
        reject(new Error(`Failed to download ${url}`));
        return;
      }
      response.pipe(file);
      file.on("finish", () => file.close(resolve));
    }).on("error", reject);
  });
}

async function run() {
  try {
    console.log(`Installing LLM rules (${VERSION})…`);

    const archivePath = path.join(TMP_DIR, "rules.tar.gz");
    await download(ARCHIVE_URL, archivePath);

    await tar.x({
      file: archivePath,
      cwd: TMP_DIR,
      strip: 1
    });

    fs.mkdirSync(TARGET_DIR, { recursive: true });

    for (const file of FILES) {
      const src = path.join(TMP_DIR, file);
      const dest = path.join(TARGET_DIR, file);

      if (!fs.existsSync(src)) {
        console.error(`Missing ${file} in rules repo`);
        process.exit(1);
      }

      const content = fs.readFileSync(src, "utf8");
      const header = `> Derived from ${REPO_NAME} ${VERSION}\n\n`;

      fs.writeFileSync(dest, header + content);
    }

    const claudePath = path.join(process.cwd(), "claude.md");
    if (!fs.existsSync(claudePath)) {
      fs.writeFileSync(
        claudePath,
        `Read and follow .llm/SYSTEM.md, .llm/WORKFLOW.md, and .llm/TESTING.md.\n`
      );
    }

    console.log("✔ LLM rules installed into .llm/");
  } catch (err) {
    console.error("❌ Failed to install LLM rules");
    console.error(err.message);
    process.exit(1);
  }
}

run();
