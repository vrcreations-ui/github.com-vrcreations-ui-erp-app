# ERP iOS App (SwiftUI)

A native iOS Login/Sign Up app that talks to the **same Node/Express
backend** from the `erp-app` project — same `/auth/login`,
`/auth/signup`, `/auth/logout`, `/api/me` routes, same `companies` /
`users` database. No separate backend needed.

## What's included
- `ERPApp.swift` — app entry point, decides Login vs Dashboard on launch
- `Services/Config.swift` — set your backend's URL here
- `Services/AuthService.swift` — networking layer (login/signup/logout/session restore)
- `Models/User.swift` — response models matching the backend's JSON
- `Views/AuthContainerView.swift` — the Log In / Sign Up segmented tabs
- `Views/LoginView.swift` — company code, username, password, **Remember me** toggle
- `Views/SignupView.swift` — create company + admin account
- `Views/DashboardView.swift` — placeholder post-login screen
- `Views/SharedStyles.swift` — shared field/button styling

## How sessions work here
The backend sets an httpOnly `auth_token` cookie on login (JWT, 8 hours
normally, 30 days if "Remember me" is checked). `AuthService` uses
`URLSession` with `HTTPCookieStorage.shared`, which iOS persists to disk
automatically — so the cookie survives an app relaunch exactly like it
would in a browser, and "Remember me" behaves the same way it does on
the web page. No separate token storage code needed.

## Set up the Xcode project (5 minutes)

1. Open Xcode → **File → New → Project → iOS → App**
   - Product Name: `ERPApp`
   - Interface: **SwiftUI**
   - Language: **Swift**
2. Delete the default `ContentView.swift` Xcode generates.
3. Drag the `Models`, `Services`, and `Views` folders (and
   `ERPApp.swift`) from this download into your Xcode project —
   check **"Copy items if needed"** and **"Create groups"**.
4. Open `Services/Config.swift` and confirm `baseURL`:
   - **Simulator** testing against your Mac → `http://localhost:3000` works as-is.
   - **Physical iPhone** → replace with your Mac's LAN IP, e.g.
     `http://192.168.1.23:3000` (Settings → Wi-Fi → your network → IP
     address; make sure your iPhone is on the same Wi-Fi).
   - **Production** → your deployed backend's `https://` URL.
5. For local HTTP testing only: open `Info.plist.snippet.txt` in this
   download and follow its instructions to add the ATS exception —
   otherwise iOS blocks plain `http://` requests. Skip this once your
   backend is on HTTPS.
6. Run the `erp-app` Node backend first (`npm start` in that project),
   then hit ⌘R in Xcode to run the iOS app in the Simulator.

## Flow
- App launches → calls `/api/me` to check for an existing session →
  shows **Dashboard** if logged in, otherwise the **Log In / Sign Up**
  screen.
- **Sign Up** creates a new company + admin user, same as the web page.
- **Log In** asks for company code + username/email + password, with
  a **Remember me** toggle.
- **Log Out** clears the session both client- and server-side.

## Next steps as you grow the app
- Add a proper app icon and launch screen
- Add form validation messages inline per field (currently one error
  line per form, same as the web version)
- If you add role-based screens later, branch on
  `authService.currentUser?.role` in `DashboardView`
- Consider `ASWebAuthenticationSession` or biometric unlock
  (Face ID/Touch ID via `LocalAuthentication`) as a fast re-entry
  option on top of the remembered session
