# 07. Security, Compliance & Identity Verification - Catalyst Platform

## 1. Regulatory Compliance in Nigeria

To operate a legal, trustable marketplace platform in Nigeria, Catalyst enforces compliance with three key regulatory frameworks:

### A. Nigeria Data Protection Regulation (NDPR) / Data Protection Act
1. **Consent Management**: Explicit check-box consent required during registration for data collection and identity verification.
2. **BVN Data Privacy**: Bank Verification Numbers (BVN) are **never stored as plain text**. They are hashed via HMAC-SHA256 with a unique application salt (`bvn_hash`), used solely for one-time API verification against identity databases (Paystack/SmileID).
3. **Data Encryption**: All database connections and web traffic are encrypted using TLS 1.3/SSL.

### B. Anti-Money Laundering (AML) & Know Your Customer (KYC)
- **Threshold Rule**: Creators can earn up to ₦50,000 without identity verification. Higher payout thresholds (over ₦50,000) require mandatory BVN or NIN validation.
- **Corporate Client KYC**: Companies posting jobs exceeding ₦1,000,000 budget require corporate verification (CAC Certificate / RC Number check).

---

## 2. Identity Verification Workflow (BVN & NIN)

Catalyst integrates **Paystack Identity Resolution API** or **Smile Identity SDK** for instant verification of creators.

```
[Creator Enters BVN + Date of Birth + Bank Account]
                        │
                        ▼
       [API Call to Paystack Resolve BVN]
                        │
                        ▼
   [Paystack Returns: First Name, Last Name, Phone]
                        │
                        ▼
   [Catalyst Engine Matches Profile Name vs BVN Name]
                        │
       ┌────────────────┴────────────────┐
       ▼                                 ▼
[Name Match Score >= 85%]        [Name Mismatch / Fail]
       │                                 │
       ▼                                 ▼
[Set bvn_status = VERIFIED]     [Flag for Admin Manual Review]
```

### Automated Name Matching Logic (PHP Example):
```php
public function verifyCreatorIdentity(User $user, string $bvn, string $dob): bool
{
    $response = Http::withToken(config('paystack.secret_key'))
        ->post("https://api.paystack.co/bvn/match", [
            'bvn' => $bvn,
            'account_number' => $user->bank_account_number,
            'bank_code' => $user->bank_code,
            'first_name' => $user->first_name,
            'last_name' => $user->last_name,
            'dob' => $dob
        ]);

    $data = $response->json();
    if ($data['status'] && $data['data']['is_blacklisted'] === false) {
        $user->update([
            'bvn_nin_status' => 'VERIFIED',
            'bvn_hash' => hash_hmac('sha256', $bvn, config('app.key'))
        ]);
        return true;
    }

    return false;
}
```

---

## 3. cPanel Security Hardening Blueprint

Shared and VPS cPanel servers require specific security configurations to protect user data and financial ledgers:

### A. Root Directory & Public HTML Isolation
Ensure the Laravel project root directory is located **outside** `public_html`. Only the `public/` directory files should be inside `public_html`.

**Directory Structure on cPanel:**
* `/home/username/catalyst_app/` (Contains code, `.env`, `vendor/`, `storage/`)
* `/home/username/public_html/` (Contains `index.php`, `css/`, `js/`, `.htaccess`)

**Modifying `public_html/index.php`:**
```php
// Point to outer catalyst_app directory
require __DIR__.'/../catalyst_app/vendor/autoload.php';
$app = require_once __DIR__.'/../catalyst_app/bootstrap/app.php';
```

### B. Security Rules in `.htaccess`
Place in `public_html/.htaccess`:
```apache
<IfModule mod_rewrite.c>
    <IfModule mod_negotiation.c>
        Options -MultiViews -Indexes
    </IfModule>

    RewriteEngine On

    # Force HTTPS (SSL)
    RewriteCond %{HTTPS} off
    RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]

    # Block access to hidden dotfiles (except .well-known for AutoSSL)
    RewriteCond %{REQUEST_URI} "!(^|/)\.well-known([^/]+)?$"
    RewriteRule "(^|/)\." - [F]

    # Handle Front Controller
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteRule ^ index.php [L]
</IfModule>

# Security Headers
<IfModule mod_headers.c>
    Header set X-Content-Type-Options "nosniff"
    Header set X-Frame-Options "SAMEORIGIN"
    Header set X-XSS-Protection "1; mode=block"
    Header set Referrer-Policy "strict-origin-when-cross-origin"
</IfModule>
```

### C. File Upload Security
Deliverables submitted by creators (PDFs, images, ZIPs) present potential security risks if executable scripts (`.php`, `.phtml`, `.exe`) are uploaded.

1. **Strict File Extension Validation**: Allow only `.pdf`, `.png`, `.jpg`, `.jpeg`, `.zip`, `.mp4`, `.docx`. Block executable MIME types.
2. **Storage Symlink Security**: Uploaded deliverables are stored in `storage/app/private/deliverables/` (non-publicly accessible).
3. **Signed Temporary URLs**: Clients access deliverables via temporary S3/Local signed URLs expiring in 60 minutes.

---

## 4. Fraud Prevention & Rate Limiting

1. **Card Fraud Detection**: Monitor IP address locations vs bank account origin. Flag transactions with multiple failed card attempts within 10 minutes.
2. **Rate Limiting Middleware**:
   - Proposal Submission: Max 10 proposals per hour per creator.
   - Bank Account Lookup (NIBSS API): Max 5 inquiries per minute per user to prevent account enumerations.
   - API Auth endpoints (`/login`): Max 5 attempts per minute per IP.
