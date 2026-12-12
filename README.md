<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>حياتك الصحية | البوابة الرسمية لنمط الحياة الصحية</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #f4f8f6;
      --surface: #ffffff;
      --surface-soft: #eaf4ee;
      --ink: #132a22;
      --muted: #4b6359;
      --primary: #1b7a54;
      --primary-dark: #12583c;
      --accent: #e06d53;
      --border: #d5e4dc;
      --shadow: 0 10px 28px rgba(19, 42, 34, 0.06);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: "Cairo", Tahoma, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--ink);
      line-height: 1.75;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    .container {
      width: min(1100px, 92%);
      margin-inline: auto;
    }

    .topbar {
      background: var(--primary-dark);
      color: #e6f4ec;
      font-size: 0.88rem;
      padding: 6px 0;
    }

    .topbar-inner {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
    }

    header.site-header {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: 0 2px 12px rgba(19, 42, 34, 0.04);
    }

    .header-inner {
      display: flex;
      align-items: center;
      justify
