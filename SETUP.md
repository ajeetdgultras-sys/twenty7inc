# Twenty7 Inc. landing pages on Hostinger

1. Create a dedicated landing-page subdomain in Hostinger and enable HTTPS. The pages use root-relative links, so place the contents of `public_html` at that subdomain's document root.
2. Create a directory called `twenty7-private` next to that document root, outside the folder served by the website. Copy the contents of the package's `private` directory into it.
3. Use PHP 8.2 or newer. In the private directory, run `composer install --no-dev --optimize-autoloader` to install PHPMailer.
4. Copy `smtp.example.php` to `smtp.php` inside the private directory. Set a newly issued Google app password for access@digitalultras.com and restrict the file to the hosting account. Do not upload the credential file to the document root.
5. Submit a test enquiry from the deployed site. Confirm that both inboxes receive it and that the visitor reaches /thank-you/. The form redirects only after Gmail SMTP accepts the email.

The SMTP endpoint sends to contact.2wenty7@gmail.com and access@digitalultras.com. The visitor email is used only for Reply-To. The original ChatGPT Sites preview is separate from this package.
