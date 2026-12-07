# 📱 Track My Pantry

**Track My Pantry** is an iOS app prototype, born as a project for a university mobile-applications course (LAM), that aims to help users track the contents of their pantry.
It is written in **Swift** with **UIKit** and **Storyboards** in Xcode.

---

## 🚧 Project status

The app is a **work in progress**. What is implemented today:

✅ **Login screen**, with checks on email and password before the request is sent
✅ **Registration screen**: username, email, password and password confirmation, each with its own validation rules (username of at least 4 characters with letters and `_`; password of at least 6 characters with an uppercase letter, a lowercase letter, a number and a special character)
✅ Navigation between login, registration and the home page, with alerts that explain what is wrong
✅ Test targets (unit and UI) created by Xcode

⏳ **Not implemented yet:** the home page is an empty screen, so adding, editing and deleting pantry items is still to do.

⚠️ Login and registration talk to a server of the university lab (`lam21.iot-prism-lab.cs.unibo.it`) made available for the course. That server may no longer be online, so these requests can fail even though the app itself builds and runs.

---

## 📂 Project Structure

- `Tracciare_dispensa.xcodeproj` – Xcode project
- `Tracciare_dispensa/` – App source files
  - `AppDelegate.swift` – Application lifecycle
  - `FileController/ViewController.swift` – Login
  - `FileController/RegistrazioneViewController.swift` – Registration
  - `FileController/HomePageViewController.swift` – Home page (placeholder)
  - `Base.lproj/Main.storyboard`, `LaunchScreen.storyboard` – Screens
  - `Assets.xcassets` – App icons and resources
  - `Info.plist` – App configuration
- `Tracciare_dispensaTests/` – Unit test target
- `Tracciare_dispensaUITests/` – UI test target

---

## ⚙️ Requirements

- A Mac with **Xcode** (a recent version may offer to update the project settings: accept)
- iOS 12.1 or later (deployment target of the project)

---

## 💡 Getting Started

1. Clone this repository: `git clone https://github.com/LinariLuca/Track_my_pantry.git`
2. Open the project: `open Tracciare_dispensa.xcodeproj`
3. Select a simulator or a connected device
4. Build and run (⌘ + R)

---

## 🧪 Testing

1. In Xcode choose the **Tracciare_dispensa** scheme
2. Press ⌘ + U (or **Product > Test**)

---

## 📌 Future work / possible improvements

1. Build the home page: list, add, edit and delete pantry items
2. Send the data as JSON over the course server API, once it is available again
3. Keep the user logged in (token in the Keychain)

---

## 📬 Contact & Support

For questions, suggestions, or contributions, feel free to contact me:

📧 **luca.linari@gmail.com**
