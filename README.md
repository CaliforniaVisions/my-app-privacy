[privacy-policy.html](https://github.com/user-attachments/files/26416071/privacy-policy.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Privacy Policy — Facebook Insights App</title>
  <link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=DM+Sans:wght@400;500&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'DM Sans', sans-serif;
      background: #f7f6f2;
      color: #1a1a18;
      line-height: 1.7;
      font-size: 16px;
    }

    header {
      background: #1a1a18;
      color: #f7f6f2;
      padding: 3rem 2rem;
      text-align: center;
    }

    header h1 {
      font-family: 'DM Serif Display', serif;
      font-size: clamp(2rem, 5vw, 3rem);
      font-weight: 400;
      letter-spacing: -0.02em;
      margin-bottom: 0.5rem;
    }

    header p {
      font-size: 0.9rem;
      color: #a8a89e;
      letter-spacing: 0.04em;
      text-transform: uppercase;
    }

    main {
      max-width: 740px;
      margin: 0 auto;
      padding: 3rem 2rem 5rem;
    }

    .effective {
      display: inline-block;
      background: #e8e6de;
      color: #5a5a52;
      font-size: 0.8rem;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      padding: 5px 12px;
      border-radius: 20px;
      margin-bottom: 2.5rem;
    }

    section {
      margin-bottom: 2.5rem;
      padding-bottom: 2.5rem;
      border-bottom: 1px solid #e2e0d8;
    }

    section:last-child {
      border-bottom: none;
    }

    h2 {
      font-family: 'DM Serif Display', serif;
      font-size: 1.4rem;
      font-weight: 400;
      color: #1a1a18;
      margin-bottom: 0.75rem;
      letter-spacing: -0.01em;
    }

    p {
      color: #3d3d38;
      margin-bottom: 0.75rem;
    }

    p:last-child { margin-bottom: 0; }

    ul {
      list-style: none;
      padding: 0;
      margin: 0.5rem 0;
    }

    ul li {
      padding: 6px 0 6px 1.25rem;
      position: relative;
      color: #3d3d38;
    }

    ul li::before {
      content: '—';
      position: absolute;
      left: 0;
      color: #a8a89e;
    }

    a {
      color: #1877F2;
      text-decoration: none;
    }

    a:hover { text-decoration: underline; }

    .highlight-box {
      background: #eef4ff;
      border-left: 3px solid #1877F2;
      border-radius: 0 8px 8px 0;
      padding: 1rem 1.25rem;
      margin: 1rem 0;
    }

    .highlight-box p {
      color: #1a3a6e;
      margin: 0;
      font-size: 0.95rem;
    }

    footer {
      text-align: center;
      padding: 2rem;
      font-size: 0.8rem;
      color: #a8a89e;
      background: #eeecea;
    }
  </style>
</head>
<body>

<header>
  <h1>Privacy Policy</h1>
  <p>Facebook Pages Insights App</p>
</header>

<main>
  <span class="effective">Effective date: <span id="effectiveDate"></span></span>

  <section>
    <h2>Overview</h2>
    <p>This Privacy Policy describes how this personal Facebook Pages Insights application ("the App") handles information. This App is a personal tool built and used solely by its owner to view Facebook Page analytics via the Meta Graph API.</p>
    <div class="highlight-box">
      <p>This App is for personal use only. It is not available to the public and does not collect, store, or share any data from any other user.</p>
    </div>
  </section>

  <section>
    <h2>Information accessed</h2>
    <p>To display page insights, the App accesses the following information from the Meta Graph API on behalf of the app owner:</p>
    <ul>
      <li>Facebook Page names and basic details</li>
      <li>Page follower and fan counts</li>
      <li>Page reach, impressions, and engagement metrics</li>
      <li>Post-level performance data (impressions, reactions, comments)</li>
    </ul>
    <p>This data is accessed in real time directly from Facebook's API and is displayed only within the App interface.</p>
  </section>

  <section>
    <h2>Data storage</h2>
    <p>The App does not store, log, transmit, or persist any data. All information is loaded from the Meta Graph API and displayed temporarily in the user's browser session. When the session ends or the page is closed, no data is retained.</p>
    <p>Access tokens entered into the App are held only in browser memory for the duration of the session and are never sent to any third-party server.</p>
  </section>

  <section>
    <h2>Data sharing</h2>
    <p>The App does not share any data with any third parties. It communicates only with Facebook's Graph API (<code>graph.facebook.com</code>) using the access token provided by the app owner.</p>
  </section>

  <section>
    <h2>Cookies and tracking</h2>
    <p>This App does not use cookies, analytics trackers, advertising pixels, or any form of tracking technology.</p>
  </section>

  <section>
    <h2>Meta platform data use</h2>
    <p>Data retrieved via the Meta Graph API is used solely to display insights to the app owner within their own browser. It is not used for advertising, profiling, or any commercial purpose. This App complies with <a href="https://developers.facebook.com/terms/" target="_blank">Meta's Platform Terms</a> and <a href="https://developers.facebook.com/devpolicy/" target="_blank">Meta's Developer Policies</a>.</p>
  </section>

  <section>
    <h2>Your rights</h2>
    <p>As this App is for personal use only and stores no data, there is no personal data to access, correct, or delete. If you have questions about how Meta handles your data, please refer to <a href="https://www.facebook.com/privacy/policy/" target="_blank">Meta's Privacy Policy</a>.</p>
  </section>

  <section>
    <h2>Changes to this policy</h2>
    <p>This policy may be updated occasionally to reflect changes in the App. Any updates will be reflected with a new effective date at the top of this page.</p>
  </section>

  <section>
    <h2>Contact</h2>
    <p>This is a personal app. For any questions about this privacy policy, you may contact the app owner directly.</p>
  </section>
</main>

<footer>
  &copy; <span id="year"></span> — Personal Use Only &nbsp;·&nbsp; Facebook Pages Insights App
</footer>

<script>
  const now = new Date();
  document.getElementById('effectiveDate').textContent = now.toLocaleDateString('en-US', { year: 'numeric', month: 'long', day: 'numeric' });
  document.getElementById('year').textContent = now.getFullYear();
</script>

</body>
</html>
