# Mailer

The Mailer utility provides config-driven SMTP email sending with EJS template rendering, layout support, batch sending, and i18n integration.

## Configuration

Email SMTP profiles are defined in `config/app.json` under the `emails` key:

```json
{
    "emails": {
        "default": {
            "host": "smtp.example.com",
            "port": 587,
            "secure": false,
            "user": "noreply@example.com",
            "password": "your-smtp-password",
            "from": "\"My App\" <noreply@example.com>",
            "name": "My App"
        },
        "support": {
            "host": "smtp.example.com",
            "port": 465,
            "secure": true,
            "user": "support@example.com",
            "password": "your-smtp-password",
            "from": "\"Support Team\" <support@example.com>",
            "name": "Support Team"
        }
    }
}
```

### Config Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `host` | string | Yes | SMTP server hostname |
| `port` | number | Yes | SMTP port (587 for STARTTLS, 465 for TLS) |
| `secure` | boolean | No | Use TLS. Auto-detected: `true` for port 465, `false` otherwise |
| `user` | string | Yes | SMTP username |
| `password` | string | Yes | SMTP password |
| `from` | string | No | Default "From" address. Falls back to `"Name" <user>` |
| `name` | string | No | Display name for the "From" field |

## Sending Emails

### Simple Email

```typescript
import { Mailer } from '@rapidd/core';

const result = await Mailer.send('default', {
    to: 'user@example.com',
    subject: 'Hello!',
    html: '<h1>Welcome</h1><p>Thanks for signing up.</p>',
});

if (result.success) {
    console.log('Sent:', result.messageId);
} else {
    console.error('Failed:', result.error);
}
```

### With Attachments

```typescript
const result = await Mailer.send('default', {
    to: 'user@example.com',
    subject: 'Your Invoice',
    html: '<p>Please find your invoice attached.</p>',
    attachments: [
        { filename: 'invoice.pdf', path: './invoices/inv-001.pdf' },
        { filename: 'terms.txt', content: 'Terms and conditions...' },
    ],
});
```

### Multiple Recipients

```typescript
const result = await Mailer.send('default', {
    to: ['alice@example.com', 'bob@example.com'],
    subject: 'Team Update',
    html: '<p>Here is your weekly update.</p>',
    cc: 'manager@example.com',
    bcc: 'archive@example.com',
    replyTo: 'team@example.com',
});
```

### Text-Only Email

```typescript
const result = await Mailer.send('default', {
    to: 'user@example.com',
    subject: 'Plain text email',
    text: 'This is a plain text email without HTML.',
});
```

## Email Options

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `to` | string or string[] | Yes | Recipient email(s) |
| `subject` | string | Yes | Email subject |
| `html` | string | One of html/text | HTML body |
| `text` | string | One of html/text | Plain text body |
| `cc` | string or string[] | No | CC recipients |
| `bcc` | string or string[] | No | BCC recipients |
| `replyTo` | string | No | Reply-to address |
| `attachments` | EmailAttachment[] | No | File attachments |
| `headers` | object | No | Custom email headers |

### Attachment Options

| Field | Type | Description |
|-------|------|-------------|
| `filename` | string | Display name for the attachment |
| `content` | string or Buffer | Inline content |
| `path` | string | Path to file on disk |
| `href` | string | URL to fetch the attachment from |
| `contentType` | string | MIME type override |
| `encoding` | string | Content encoding |
| `cid` | string | Content-ID for inline images |

## Batch Sending

Send multiple emails in parallel:

```typescript
const results = await Mailer.sendBatch('default', [
    { to: 'alice@example.com', subject: 'Hello Alice', html: '<p>Hi Alice!</p>' },
    { to: 'bob@example.com', subject: 'Hello Bob', html: '<p>Hi Bob!</p>' },
    { to: 'carol@example.com', subject: 'Hello Carol', html: '<p>Hi Carol!</p>' },
]);

for (const result of results) {
    if (result.success) {
        console.log('Sent:', result.messageId);
    } else {
        console.log('Failed:', result.error?.message);
    }
}
```

Each email is sent independently — failures don't affect other emails.

## Template Rendering

### Creating Templates

Create EJS templates in `templates/email/`:

```ejs
<!-- templates/email/welcome.ejs -->
<h1>Welcome, <%= name %>!</h1>

<p>Thanks for joining <strong><%= appName %></strong>.</p>

<% if (locals.activationLink) { %>
<p>Please verify your email:</p>
<p style="text-align: center; margin: 32px 0;">
    <a href="<%= activationLink %>" style="padding: 12px 24px; background: #007bff; color: white; text-decoration: none; border-radius: 4px;">
        Verify Email
    </a>
</p>
<% } %>

<p>Best regards,<br>The <%= appName %> Team</p>
```

### Rendering a Template

```typescript
// Render without sending
const html = Mailer.render('welcome', {
    name: 'Alice',
    appName: 'My App',
    activationLink: 'https://example.com/verify?token=abc',
});
```

### Render and Send

```typescript
await Mailer.sendTemplate('default', 'welcome', {
    to: 'alice@example.com',
    subject: 'Welcome to My App!',
    data: {
        name: 'Alice',
        appName: 'My App',
        activationLink: 'https://example.com/verify?token=abc',
    },
});
```

## Layouts

Templates are wrapped in layouts automatically. Layouts live in `templates/layouts/`.

### Default Layout

The default layout is `templates/layouts/email.ejs`:

```ejs
<!-- templates/layouts/email.ejs -->
<html>
<head>
    <meta charset="utf-8">
    <style>
        body { font-family: Arial, sans-serif; color: #333; }
        .btn { padding: 12px 24px; background: #007bff; color: white; text-decoration: none; border-radius: 4px; }
    </style>
</head>
<body>
    <%- body %>
</body>
</html>
```

The `<%- body %>` tag is where the template content is injected. Note the `<%-` (unescaped) vs `<%=` (escaped).

### Using a Custom Layout

```typescript
// Use the "minimal" layout (templates/layouts/minimal.ejs)
const html = Mailer.render('welcome', { name: 'Alice' }, 'minimal');

// With sendTemplate
await Mailer.sendTemplate('default', 'welcome', {
    to: 'alice@example.com',
    subject: 'Hello!',
    data: { name: 'Alice' },
    layout: 'minimal',
});
```

### Skipping the Layout

```typescript
// No layout wrapping
const html = Mailer.render('welcome', { name: 'Alice' }, false);

// With sendTemplate
await Mailer.sendTemplate('default', 'welcome', {
    to: 'alice@example.com',
    subject: 'Hello!',
    data: { name: 'Alice' },
    layout: false,
});
```

## Internationalization (i18n)

Templates have access to a `__()` translation function that uses the Rapidd i18n system.

### Using Translations in Templates

```ejs
<!-- templates/email/welcome.ejs -->
<h1><%= __('welcome') %></h1>
<p><%= __('signIn') %></p>
<p><%= __('greeting', { name: name }) %></p>
```

Given `locales/en_US.json`:
```json
{
    "welcome": "Welcome",
    "signIn": "Sign In",
    "greeting": "Hello {name}"
}
```

And `locales/de_DE.json`:
```json
{
    "welcome": "Willkommen",
    "signIn": "Anmelden",
    "greeting": "Hallo {name}"
}
```

### Specifying Language

```typescript
// Explicit language parameter
const htmlDe = Mailer.render('welcome', { name: 'Alice' }, 'email', 'de_DE');

// Via data.language (fallback)
const htmlDe = Mailer.render('welcome', { name: 'Alice', language: 'de_DE' });

// Explicit language takes priority over data.language
const htmlFr = Mailer.render('welcome', { name: 'Alice', language: 'de_DE' }, 'email', 'fr_FR');
// Result: French (fr_FR wins)
```

Language resolution order:
1. Explicit `language` parameter
2. `data.language` property
3. Default (`en_US`)

### With sendTemplate

```typescript
await Mailer.sendTemplate('default', 'welcome', {
    to: 'alice@example.com',
    subject: 'Willkommen!',
    data: { name: 'Alice' },
    language: 'de_DE',
});
```

The `__()` function is also available in layouts, not just templates.

## Template Caching

Templates and layouts are cached in memory after first load. Call `clearTemplateCache()` to reload:

```typescript
// Clear all cached templates and layouts
Mailer.clearTemplateCache();
```

Useful during development when editing templates.

## SMTP Connection

The Mailer creates a new SMTP transporter for each `send()` call with these settings:

- **Pool:** Enabled (reuses connections)
- **Max connections:** 5
- **Max messages per connection:** 100
- **TLS:** `rejectUnauthorized` is `true` in production, `false` in development
- **Connection closed** after each `send()` call

### Verify SMTP Connection

```typescript
const isConnected = await Mailer.verify('default');
if (isConnected) {
    console.log('SMTP connection OK');
} else {
    console.log('SMTP connection failed');
}
```

## Utility Methods

```typescript
// List available email configurations
Mailer.listConfigs();
// => ['default', 'support']

// Clear template cache
Mailer.clearTemplateCache();
```

## Render Method Signature

```typescript
Mailer.render(
    template: string,         // Template name (without .ejs extension)
    data?: object,            // Template data/variables
    layout?: string | false,  // Layout name or false to skip (default: 'email')
    language?: string         // Language code (default: 'en_US')
): string;
```

## Error Handling

`Mailer.send()` never throws. It returns a result object:

```typescript
interface EmailResult {
    success: boolean;
    messageId?: string;  // Present on success
    error?: Error;       // Present on failure
}
```

Template rendering errors (missing template, EJS syntax errors) will throw.

## Limitations

- **No HTML-to-text auto-conversion** — You must provide `text` separately if you want a plaintext fallback
- **No built-in email queue** — Emails are sent synchronously. For high-volume sending, use a queue (Bull, BullMQ) and call Mailer from the worker
- **No email preview** — Use `Mailer.render()` to generate HTML and inspect it manually
- **Templates are EJS only** — No support for other template engines

## Best Practices

1. **Use layouts** for consistent email branding — Keep your HTML boilerplate in the layout, content in templates
2. **Use `__()` for user-facing text** — Emails should be in the recipient's language
3. **Always provide a plain text version** — Improves deliverability and accessibility
4. **Use the `"from"` field in config** — Consistent sender identity improves deliverability
5. **Test with `Mailer.render()`** before sending — Render the HTML and check it visually
6. **Clear the template cache** in development — Or restart the server after template changes
7. **Use `sendBatch()`** for bulk emails — Each email is independent, so failures are isolated
