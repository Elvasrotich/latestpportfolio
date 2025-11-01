# EmailJS Setup Guide for Portfolio Contact Form

This guide will help you set up EmailJS to receive contact form submissions directly in your Gmail inbox at `elvasrotichkipkoech@gmail.com`.

## Step 1: Create EmailJS Account

1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Click "Sign Up" and create a free account
3. Verify your email address
4. Log in to your dashboard

## Step 2: Set Up Email Service (Gmail)

1. In your EmailJS dashboard, click **"Email Services"** in the left sidebar
2. Click **"Add New Service"**
3. Select **"Gmail"** from the list
4. Click **"Connect Account"**
5. A popup will appear asking for Gmail permissions:
   - Sign in with your Gmail account (`elvasrotichkipkoech@gmail.com`)
   - Grant EmailJS permission to send emails on your behalf
6. Give your service a name (e.g., "Portfolio Gmail")
7. Click **"Create Service"**
8. **Copy the Service ID** (it looks like `service_xxxxxx`) - you'll need this later

## Step 3: Create Email Template

1. In your EmailJS dashboard, click **"Email Templates"** in the left sidebar
2. Click **"Create New Template"**
3. Configure the template as follows:

### Template Settings:
- **Template Name:** Portfolio Contact Form

### Email Subject:
```
New Contact Message from {{from_name}}
```

### HTML Body:
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>New Contact Message</title>
    <style>
        body { font-family: Arial, sans-serif; line-height: 1.6; color: #333; }
        .header { background: linear-gradient(135deg, #00ff88, #00d4ff); color: white; padding: 20px; border-radius: 8px 8px 0 0; }
        .content { padding: 20px; background: #f9f9f9; border-radius: 0 0 8px 8px; }
        .field { margin-bottom: 15px; }
        .label { font-weight: bold; color: #00ff88; }
        .footer { margin-top: 20px; padding-top: 15px; border-top: 1px solid #ddd; font-size: 12px; color: #666; }
    </style>
</head>
<body>
    <div class="header">
        <h2>📧 New Contact Form Message</h2>
        <p>You have received a new message from your portfolio website.</p>
    </div>

    <div class="content">
        <div class="field">
            <span class="label">From:</span> {{from_name}}
        </div>

        <div class="field">
            <span class="label">Email:</span> {{from_email}}
        </div>

        <div class="field">
            <span class="label">Message:</span><br>
            <div style="margin-top: 8px; white-space: pre-wrap; background: white; padding: 15px; border-radius: 4px; border: 1px solid #ddd;">
                {{message}}
            </div>
        </div>

        <div class="footer">
            <p><strong>Portfolio Contact Form</strong></p>
            <p>Sent on: {{current_date}}</p>
            <p>This message was sent from your portfolio website contact form.</p>
        </div>
    </div>
</body>
</html>
```

4. Click **"Save"**
5. **Copy the Template ID** (it looks like `template_xxxxxx`) - you'll need this later

## Step 4: Get Your Public Key

1. In your EmailJS dashboard, click **"Account"** in the left sidebar
2. Go to the **"General"** tab
3. **Copy your Public Key** (it looks like a long string of characters)

## Step 5: Update Your JavaScript Configuration

1. Open `script.js` in your project
2. Find these lines at the top:

```javascript
const EMAILJS_SERVICE_ID = 'your_service_id'; // Replace with your EmailJS service ID
const EMAILJS_TEMPLATE_ID = 'your_template_id'; // Replace with your EmailJS template ID
const EMAILJS_PUBLIC_KEY = 'your_public_key'; // Replace with your EmailJS public key
```

3. Replace the placeholder values with your actual IDs:

```javascript
const EMAILJS_SERVICE_ID = 'service_xxxxxx'; // Your actual Service ID
const EMAILJS_TEMPLATE_ID = 'template_xxxxxx'; // Your actual Template ID
const EMAILJS_PUBLIC_KEY = 'your_actual_public_key'; // Your actual Public Key
```

## Step 6: Test the Contact Form

1. Save all your changes
2. Open `portfolio.html` in your browser
3. Scroll to the contact section
4. Fill out the form with test data:
   - Name: Test User
   - Email: test@example.com
   - Message: This is a test message
5. Click "Send Message"
6. Check your Gmail inbox (`elvasrotichkipkoech@gmail.com`) for the email
7. Also check your spam folder if you don't see it immediately

## Troubleshooting

### Form shows "Failed to send message"
1. Check browser console (F12 → Console) for error messages
2. Verify all three IDs in `script.js` are correct
3. Make sure your EmailJS account is verified
4. Check that your Gmail service is properly connected

### Emails going to spam
1. Check your Gmail spam folder
2. Mark legitimate emails as "Not spam"
3. Add `no-reply@emailjs.com` to your contacts if needed

### Service connection issues
1. Go back to EmailJS dashboard → Email Services
2. Reconnect your Gmail account
3. Make sure you granted all necessary permissions

## Email Validation Features

The contact form includes:
- **Real-time email validation** using regex
- **Required field validation** for all inputs
- **User-friendly error messages**
- **Success notifications** when email is sent

## Security Notes

- EmailJS handles email sending securely
- Your Gmail credentials are not stored in your code
- Only the Service ID, Template ID, and Public Key are exposed
- All email content is sent securely through EmailJS servers

## Monthly Limits (Free Plan)

- 200 emails per month
- 50KB per email
- Perfect for portfolio contact forms

## Need Help?

If you encounter issues:
1. Check the EmailJS documentation: https://www.emailjs.com/docs/
2. Verify all IDs are copied correctly
3. Test with the exact values from your EmailJS dashboard
4. Check browser console for detailed error messages

Your contact form is now ready to receive messages directly in your Gmail!
