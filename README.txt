HENRY CHARLES INVESTMENT MANAGEMENT — EMAIL OTP STARTER

This is a deployable front-end starter, not a live website yet.

1) SUPABASE EMAIL CONFIRMATION CODE
- Open your Supabase project: https://supabase.com/dashboard/project/mkhaccactnvgzquaipw
- Go to Authentication > Providers > Email and enable Email provider / email confirmations.
- Go to Authentication > Email Templates > Confirm signup.
- Change the template to use the token code, not a confirmation URL. Example:
  <h2>Confirm your account</h2>
  <p>Your confirmation code is: {{ .Token }}</p>
- Save. The code template must include {{ .Token }}.
- In Authentication > URL Configuration, set your deployed site URL as Site URL and add it to Redirect URLs.
- For production delivery, configure a reliable SMTP provider under Authentication > SMTP Settings. Default email service may be rate-limited.

2) ADD THE PUBLISHABLE KEY
- Open app.js.
- The publishable key you previously supplied is already inserted in app.js. If you rotate it, replace it with the new publishable key.
- Never place a secret/service_role key in browser code.

3) DEPLOY
- Upload index.html, styles.css and app.js to a static host such as Netlify or Vercel.
- Then set the deployed URL in Supabase Authentication > URL Configuration.
- Test sign-up using an email address you control. Confirm that a 6-digit code arrives and verifies.

IMPORTANT LIMITATIONS
- No company valuation, regulatory licence, real investment balance, deposit processing, withdrawal processing, or transaction ledger is fabricated.
- Dashboard balance and investment activity intentionally show “Not available” until a properly secured ledger and verified company information are connected.
- Do not accept client funds through this starter. Get the required legal/regulatory checks and secure backend review before offering investment services.
- The frontend uses Supabase's public client key only. Apply database Row Level Security before storing client data.
