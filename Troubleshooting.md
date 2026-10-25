# Troubleshooting

| Symptom | Fix |
| --- | --- |
| Blank page or a Vite manifest error | Run `npm run build` (or keep `npm run dev` running). |
| Shop shows no products | Run `php artisan catalog:cache-images`, then `php artisan cache:clear`; products without a photo are hidden. |
| E-mails never arrive | `storage/logs/laravel.log` shows the Resend error; usually the from-domain isn't verified. |
| reCAPTCHA missing, or "Invalid domain for site key" | Add the host you're browsing on to the key's domain list, or leave the keys blank locally. |
| Images 404 under XAMPP | Re-run `php artisan storage:link` and check `APP_URL` matches the address bar. |
| Changed `.env` but nothing happens | `php artisan config:clear` |
| Routes break under `localhost/zovita` | Don't run `php artisan route:cache` on a subfolder install; run `php artisan route:clear`. |
| Card payment never marked paid | Payments are confirmed only by webhook. Locally use `PAYMENTS_DRIVER=sandbox`; for Stripe check the webhook endpoint and secret. |
| Prescriptions never auto-accept | The scheduler isn't running: `php artisan schedule:work`. |

Still stuck? [Open an issue](https://github.com/ahmershahdev/zovita/issues/new/choose).
