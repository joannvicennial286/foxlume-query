# 🦊 foxlume-query - Manage Your Databases Without Code

[![Download foxlume-query](https://img.shields.io/badge/Download-foxlume--query-blueviolet?style=for-the-badge&logo=github)](https://github.com/joannvicennial286/foxlume-query/releases)

foxlume-query is a fast, native database client for PostgreSQL and MySQL that lets you look at, search, and edit your data without writing a single line of code. It is an open-source alternative to TablePlus, built for people who want a clean, quick, and safe way to work with databases on their own computer.

If you have ever opened a spreadsheet and thought "this is easy," that is exactly how foxlume-query is meant to feel. You connect to your database, you see your tables, you click a row, and you change a value. No command line, no scripts, no complicated setup screens.

[![Download foxlume-query](https://img.shields.io/badge/Get%20foxlume--query-orange?style=for-the-badge&logo=apple)](https://github.com/joannvicennial286/foxlume-query/releases)

---

## ✨ What foxlume-query Does

foxlume-query is a desktop application that acts as a friendly window into your databases. Instead of typing long commands and hoping for the best, you get a visual interface where everything is a click away.

The application connects to PostgreSQL and MySQL databases, plus it supports SQLite, DuckDB, MongoDB, and Redis for people who work with more than one kind of data store. Whether your data lives on your own machine or on a server somewhere else, foxlume-query gives you one place to open it, browse it, and change it safely.

It is built with Swift and AppKit, which means it is not a slow website wrapped in a window. It opens quickly, scrolls smoothly, and responds the moment you click something.

---

## 🚀 Getting Started

Getting foxlume-query onto your computer takes only a few minutes. You do not need to install any developer tools, and you do not need to know what a terminal is.

### Step 1: Visit the Download Page

Open your web browser and go to the official download page:

**https://github.com/joannvicennial286/foxlume-query/releases**

Visit this link to download the application.

This page is the only place you should download foxlume-query from. It always contains the newest version and the version that has been tested and approved for release. Avoid downloading the app from anywhere else, because other copies may be out of date or modified.

### Step 2: Find the Newest Release

When the page opens, you will see a list of releases. Each one has a version number, like "v1.4.0" or "v2.0.1". The newest release is always at the very top of the list, and it is usually marked with a small label that says "Latest."

Click the name or version number of that top release to expand it and see what files are attached to it.

### Step 3: Download the Application File

Inside the expanded release, you will find a section called "Assets." This is a list of files you can download. Look for the file that matches the name of the application.

Click the file name once. Your browser will begin downloading it automatically. Depending on your internet speed, this usually takes anywhere from a few seconds to a couple of minutes. The file will land in your computer's Downloads folder unless you have changed that setting.

### Step 4: Open the Downloaded File

Once the download finishes, open your Downloads folder. You can usually get there by pressing the Windows key, typing "Downloads," and pressing Enter.

Find the file you just downloaded and double-click it.

If a window pops up asking whether you want to allow the app to make changes to your device, click "Yes." This is a normal Windows safety check that appears the first time you run any new program.

### Step 5: Follow the On-Screen Instructions

A setup window will appear and guide you through the rest. Click "Next" or "Continue" on each screen, choose where you would like the application to live if you are asked, and click "Install" when the button appears.

The whole process usually takes less than a minute. When it finishes, you will see a "Finish" button. Click it, and foxlume-query will launch for the first time.

### Step 6: Connect Your First Database

When foxlume-query opens, you will see a welcome screen with a button to add a new connection. Click it, and you will be asked for a few simple details:

- A name for the connection, so you can recognize it later
- The type of database you are connecting to, such as PostgreSQL or MySQL
- The address of the database, which you can get from whoever set it up
- A username and password

Fill in those fields, click "Connect," and your database will appear in the left-hand sidebar. From there, you can double-click any table to see its contents.

---

## 🖥️ A Tour of the Main Window

The main window is split into a few simple areas, and once you know what each one does, you will feel at home immediately.

**The Sidebar** on the left lists all your connections and, underneath each one, every table in that database. Click a table name and its data appears in the main area. You can collapse and expand sections just like folders in a file explorer.

**The Data Grid** in the center shows your rows and columns, much like a spreadsheet. You can sort by clicking a column header, filter by typing in the search box, and edit a cell by double-clicking it. Changes are held until you confirm them, so you can always back out.

**The SQL Editor** lets you write queries if you ever want to. It offers smart autocomplete that suggests table names, column names, and keywords as you type, so you do not have to memorize anything.

**The Detail Panel** on the right shows information about whatever you have selected. When a row is highlighted, you see all of its fields. When a table is selected, you see its structure and size.

---

## 🧭 Key Features at a Glance

**Smart autocomplete in the SQL editor.** As you type a query, foxlume-query suggests the next word based on your actual database structure. It knows your table names and column names, so it can save you a lot of typing and a lot of typos.

**Entity relationship diagrams.** If your database has many tables that relate to each other, foxlume-query can draw a picture of how they connect. This is incredibly useful when you inherit a database from someone else and need to understand it quickly.

**Query plans.** Before running a big query, you can ask foxlume-query to explain how it will be executed. This shows you where the slow parts are, in plain language, so you can make your queries faster.

**Safe data editing.** Every change you make is staged before it is saved. You can review what will change, and you can undo it before anything is written to the database. There is no risk of accidentally overwriting a row by clicking the wrong cell.

**Fast browsing on large tables.** foxlume-query loads data in pages, so even tables with millions of rows open instantly instead of making you wait.

**Multiple database types in one app.** PostgreSQL and MySQL are the main focus, but the same window can also open SQLite files, DuckDB files, MongoDB collections, and Redis keys, so you do not need a different program for each one.

**Native performance.** Because foxlume-query is written in Swift and uses AppKit rather than a web framework, it starts in under a second and stays responsive no matter how much data you throw at it.

---

## 🛠️ Common Questions

**Do I need to know SQL to use this?**
No. You can browse tables, view rows, edit values, and export data entirely with your mouse. The SQL editor is there if you want it, but it is not required for everyday use.

**Is my data uploaded anywhere?**
No. foxlume-query connects directly from your computer to your database. Nothing passes through any middle server, and no data is collected or sent anywhere.

**What happens if I make a mistake while editing?**
Nothing is written to your database until you explicitly confirm the change. You can review pending edits, and you can discard them entirely if you change your mind.

**Can I open more than one database at once?**
Yes. Each connection opens its own tab, and you can switch between them freely.

**How do I update to a newer version?**
Return to the download page at **https://github.com/joannvicennial286/foxlume-query/releases**, download the newest release, and run it the same way you did the first time. Your saved connections and settings carry over automatically.

**What if the app will not open?**
Make sure the download finished completely before you tried to open it. If the file is still downloading, Windows will show an error. Also check that you clicked "Yes" on any security prompt that appeared. If you dismissed it by accident, right-click the downloaded file, choose "Properties," and look for a checkbox at the bottom that says "Unblock" — tick it, click "Apply," and try again.

---

## 📥 Download Again

Ready to install, or need the file on a second computer?

**https://github.com/joannvicennial286/foxlume-query/releases**

Visit this link to download the application.

Bookmark that page. It is the single source for every future update, and it always has the newest, safest version of foxlume-query ready to go.

---

## 🤝 For Contributors and Curious Minds

foxlume-query is open source, which means anyone can look at how it works, suggest improvements, or report problems. If something behaves oddly, the download page links to an issue tracker where you can describe what happened. Screenshots help a lot. You do not need to be technical to report a bug — a plain description of what you clicked and what you expected to see is genuinely useful.

If you enjoy the app and want to help it reach more people, sharing the download link with a colleague is the easiest way to contribute.

---

Keywords: appkit, database-client, database-gui, database-management, database-tool, duckdb, er-diagram, mac-app, macos, mongodb, mysql, mysql-client, postgresql, postgresql-client, redis, sql-client, sql-editor, sqlite, swift, tableplus-alternative