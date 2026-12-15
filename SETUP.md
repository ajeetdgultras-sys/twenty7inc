# Deploy Twenty7 Inc. landing pages on Hostinger

1. In Hostinger, find the existing document root for **twenty7inc.in**. Copy only the contents of this repository's `public_html/ad/` into an `ad/` folder inside that document root. Leave the main site's root files in place.
2. Next to the domain's document root, create `twenty7-private/` outside the web-accessible folder. Copy the contents of this repository's `private/` directory into it.
3. Use PHP 8.2 or newer. In `twenty7-private/`, run `composer install --no-dev --optimize-autoloader`.
4. Copy `smtp.example.php` to `smtp.php` inside `twenty7-private/` and enter a newly issued Google app password for access@digitalultras.com. Keep `smtp.php` outside the document root and out of Git.
5. Test the five URLs below, then submit a test enquiry. Confirm both inboxes receive the email and the browser reaches `/ad/thank-you/` after Gmail SMTP accepts the message. If a path is intercepted by a CMS route, check that the server is configured to serve existing files and directories under `/ad/`.

| Page | URL path |
| --- | --- |
| Delhi NCR | `/ad/` |
| Noida | `/ad/pr-agency-in-noida/` |
| Gurugram | `/ad/pr-agency-in-gurugram/` |
| Faridabad | `/ad/pr-agency-in-faridabad/` |
| India | `/ad/pr-agency-in-india/` |

The endpoint is `/ad/enquiry.php`. Notifications go to contact.2wenty7@gmail.com and access@digitalultras.com. The visitor's email is used for Reply-To.
