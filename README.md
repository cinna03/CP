# Cinnarios

Cinnarios is an iPhone app that hangs a shop print on the buyer's wall at the centimetres the shop recorded. The next three pictured suggestions stay on that same wall.

This repository is the product: one Unity scene, built for iOS. The shop that supplies the paintings is a separate web app, running at [https://cinnarios.onrender.com](https://cinnarios.onrender.com).

Capstone project, BSc Software Engineering (AR/VR), African Leadership University.

## Quick check, no install

The shop that this app opens is live at [https://cinnarios.onrender.com](https://cinnarios.onrender.com). Open it in any browser to see the paintings, their recorded sizes and prices, and the **Open in camera** button. The host goes to sleep when nobody uses it, so the first page can take up to a minute to load. Later pages load in about a second.

The wall session itself needs the iPhone app below. The shop and its API are in a separate repository, [cinna03/marketplace-repo](https://github.com/cinna03/marketplace-repo).

## What the session does

The app opens on the shop page inside a web view. The camera stays off until the buyer asks to try a painting.

1. The buyer signs in on the phone with the same account as the laptop, or taps **Open in camera** on the phone itself.
2. A try link arrives: `cinnarios-ar://try/{sourceId}?api={shop origin}`. The older `cinnarios://try/` form is still accepted. The link carries the painting id and the shop address. It carries no password. An own-piece link is ignored.
3. The app loads `GET /v1/integrations/ar/artworks/{sourceId}` and shows a card at the shop's centimetres as soon as the size is known. The picture fills in afterwards.
4. The buyer aims at a wall until the card appears, then taps, drags, and locks. Drag stays on the wall that was captured. It does not tilt or resize the print.
5. Lock stores the world pose and scale 1, and puts them back every frame, so walking closer makes the print larger and walking away makes it smaller.
6. A sentence such as “it is too big” returns at most three pictures. Choosing one calls Move, then loads that painting onto the same wall. “Move it” starts a new spot of the same painting.

Scanning can move to aiming, aiming to positioning, and positioning to locked. Scanning cannot jump to locked.

## Size, price, and pictures

Centimetres become metres in one class, `PaintingDimensions`, by dividing by 100. A 60 cm side is 0.6 m. A size of 0 is refused.

The phone shows the reproduction price in Rwandan francs. A 60 × 80 cm print is RWF 502,311.

The museum image host often answers this app with a block page. `TextureDownloader` skips that host and loads the same photograph from Wikimedia Commons.

The session uses AR Foundation 6.7.1 on ARKit. Placement depends on the camera's vertical plane detection. A depth sensor is not required. The iOS deployment target is 15.0. The bundle id is `com.mwiza.cinnarios`.

## Requirements

- A Mac with **Xcode** (Unity builds an Xcode project, and Xcode installs it on the phone).
- **Unity Hub** with **Unity 6000.5.0f1** and the **iOS Build Support** module.
- A free **Apple ID**, used by Xcode to sign the app for your own phone.
- An **iPhone with iOS 15 or later and an A12 chip or newer** (iPhone XS / XR and later). The app was tested on an iPhone 13. AR does not run in the Unity Editor or in the iOS Simulator.
- A shop account. Create one on the live shop and confirm the 6-digit code sent to your email.

## Install and open

1. Clone the repository:
   ```bash
   git clone https://github.com/cinna03/CP.git
   ```
2. In **Unity Hub**, choose **Add → Add project from disk** and select the `CP` folder. Open it with **Unity 6000.5.0f1**.
3. Wait while Unity imports the project. The Package Manager restores the packages listed in `Packages/manifest.json`: AR Foundation 6.7.1, the Apple ARKit XR Plugin 6.7.1, the Input System, and the gree unity-webview package. The first import can take several minutes.
4. Open `Assets/cinnarios/Scenes/WallPlacement.unity`. It is the only scene in the iOS build.

## Build to the iPhone

1. In Unity, open **File → Build Profiles**, select **iOS**, and click **Switch Platform**.
2. Click **Build** and choose an empty folder, for example `Builds/iOS`.
3. Open the generated `Unity-iPhone.xcodeproj` in Xcode.
4. Select the **Unity-iPhone** target, open **Signing & Capabilities**, tick **Automatically manage signing**, and choose your Apple ID as the **Team**. If Xcode reports that the bundle id `com.mwiza.cinnarios` is taken, change it to something unique, such as `com.yourname.cinnarios`.
5. Connect the iPhone with a cable, unlock it, and select it as the run destination.
6. Click **Run**. The first time, the phone may refuse to open the app. On the phone, open **Settings → General → VPN & Device Management**, trust your developer profile, and open the app again. Allow camera access when asked.

The app opens the shop address set on the **ShopStage** object in `WallPlacement` (**Shop Page Url**, `https://cinnarios.onrender.com` by default). The live shop is the set-up to use for review. To run the shop on your own machine, follow the README in [marketplace-repo](https://github.com/cinna03/marketplace-repo).

## Use the app

**On the phone only**

1. Open Cinnarios. The shop opens inside the app. Sign in.
2. Browse or search, open a painting, and tap **Open in camera**.
3. Point the phone at a wall and move it slowly until the guide disappears. A plain card at the painting's recorded size follows your aim while the picture downloads.
4. Tap the wall to hang the print. Drag it with one finger to slide it along the same wall. It does not tilt or change size.
5. Tap **Lock**. The print stays on the wall at the shop's size. Walk closer and further away: it grows and shrinks as a real print would.
6. Press and hold the print to read its title, artist, size and price.
7. The app asks whether the piece feels right. Choose **This one is right**, **It's too big**, **It's too small**, **The price**, **Something different** or **I don't want it**, or type a sentence and tap **Send**.
8. After a reason such as **It's too small**, up to three paintings are shown with their sizes. Tap one to hang it on the same wall, slide it if you like, then lock it again. **Say something else** lets you type a different request. Typing "move it" keeps the same painting and lets you choose a new spot on the wall.
9. Choose **Save this view** to keep a picture of the wall, or **Done** to finish. **Shop** returns to the shop at any time.

**From a laptop**

1. Sign in on the live shop in a laptop browser with the **same account** as the phone.
2. Open a painting and click **Open in camera**.
3. On the phone, keep Cinnarios open on the shop page. Within a few seconds the camera opens with that painting. The request waits for 90 seconds.

## Tests

These tests run on any Mac or Windows computer with Unity 6000.5.0f1. No iPhone is needed. In the Unity Editor, open **Window → General → Test Runner**, choose **Edit Mode**, and run `Cinnarios.EditModeTests`. That assembly is 148 cases: centimetres, the area price, try links, which lock moves are allowed, the spoken replies, and the three suggestions. The run on 28 November 2026 passed all 148 (148 passed, 0 failed, 0 skipped). The exported result is in `TestResults/unity-editmode-2026-11-28.xml`.

The cases do not start a camera session. They check that 60 cm becomes 0.6 m, that a size of 0 is refused, that a 60 × 80 cm print keeps the shop's price, shown on the phone as RWF 502,311, that a try link keeps the painting and the shop, that an own-piece link is ignored, that scanning cannot jump to locked, that “too big” asks for a smaller print, and that “move it” stays on the same painting.

The shop's own tests live in [marketplace-repo](https://github.com/cinna03/marketplace-repo). With Node.js 22 installed, run `npm install` and then `npm test` in that repository: 27 tests in 12 files.

## Troubleshooting

| Problem | What to do |
|---|---|
| The guide never disappears and no wall is found | Aim at a wall with some texture or objects near it, keep the room well lit, and move the phone slowly from side to side. Plain, smooth walls take longer. |
| The print looks larger than its real size | Scan the wall for a few seconds before tapping, and keep curtains and furniture out of the spot. On a plain wall the phone can place the wall slightly in front of its real position. |
| The shop is blank or slow when the app opens | The free host is waking up. Wait up to a minute and tap **Shop** again. |
| **Open in camera** on the laptop does nothing on the phone | Sign in with the same account on both, keep Cinnarios open on the shop page, and try again within 90 seconds. |
| Unity shows compile errors after opening | Let the Package Manager finish importing, then reopen the project. Check that the editor version is 6000.5.0f1. |
| Xcode reports a signing error | Choose your own Apple ID as the Team and give the bundle id a unique name. |

## Project layout

Open `Assets/cinnarios/Scenes/WallPlacement.unity`. It is the only scene in the iOS build.

```
Assets/cinnarios/
├── Scenes/WallPlacement.unity     the session
├── Rules/                         plain C# rules, no scene objects
│   ├── PaintingDimensions.cs      the only centimetre-to-metre conversion
│   ├── AreaPricingRule.cs         the reproduction price, shown in RWF
│   ├── TryLink.cs                 cinnarios-ar://try/ and cinnarios://try/
│   ├── PlacementStateMachine.cs   Scanning, Aiming, Positioning, Locked
│   ├── DecisionTalk.cs            reads what the buyer typed
│   └── WallAdvice.cs              at most three next paintings
├── Scripts/
│   ├── Launch/                    the shop web view and the try link
│   ├── Placement/                 the wall, the finger, the lock
│   ├── Painting/                  the mesh and the picture on the front
│   └── Catalogue/                 the shop record and the image download
├── Tests/Editor/                  Edit Mode tests for the rules
└── Shaders/Print.shader           the unlit front of the print
```

Scene objects coordinate the session. The rules are plain classes created in code. `WallPlacementController` contains the state machine, the slider, and the smoother. It does not inherit them. `ARWallRaycaster` implements `IWallHitProvider` and accepts a vertical plane only. `CanvasMeshBuilder` and `PanelMeshBuilder` share one mesh builder and differ by the painting's medium.

`ShopStage` shows the shop and pauses the page when the camera starts, so a sign-in survives. The sealed scene points at `https://cinnarios.onrender.com`.

## What this build leaves out

The shop checkout does not take a card. That is the shop's rule, not a screen in this app. A page for a print the buyer already owns exists on the shop. This app does not open it.
