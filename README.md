# Xero

Personal habit, coding and focus tracker. Track daily habits, completion percentage, streaks, heatmaps and coding sessions with Supabase synchronization.

**Live application:** [xero-evh.pages.dev](https://xero-evh.pages.dev)

## Downloads

| Platform | File |
|---|---|
| Windows 10/11 (64-bit) | [Xero-Windows.exe](Xero-Windows.exe) |
| Android 8 or later | [Xero-Android.apk](Xero-Android.apk) |
| Complete web and native source | [Xero-Source.zip](Xero-Source.zip) |

The native shells load the hosted application using an embedded OS WebView. Windows requires Microsoft Edge WebView2 Runtime. The Windows executable is portable and unsigned; Android is a locally signed test APK. Initial sign-in requires internet, and the same authorized user ID synchronizes records through Supabase across platforms. Public registration is disabled.

## Development

Extract Xero-Source.zip, then run `npm ci`, `npm test`, and `npm run dev` from the project directory. `npm run build` generates the Cloudflare Pages build in dist/. The archive includes the source, Supabase schema, native shell source and the original Capacitor/Tauri project configurations.

The 15 web/model/sync tests passed. APK signature and Windows executable format were verified; real-device installation and live cross-device synchronization require testing. The Cloudflare deployment was a direct upload and is not connected to GitHub automatic deployment.

Keep user passwords, signing keys and service-role credentials outside the repository.
