# Unity Engineering Case Studies

Real engineering problems I solved in shipped Unity, XR and multiplayer projects, written so that other Unity developers can reuse the solutions.

Each case study covers the problem, how it was investigated, the architecture, the implementation details, the results and the lessons learned. The code samples are **small examples written for this repository** to show each technique. They are not the original project source, which belongs to the client.

> **How these were built:** I designed and shipped these systems using AI-assisted development. I owned the architecture, the technical decisions, code review, debugging and on-device testing.

## Case studies

### Build size and content delivery
| Case study | Project | Result |
|---|---|---|
| [Cutting an Android APK from 700+ MB to 67 MB with Addressables and Unity CCD](case-studies/build-size-and-content-delivery/apk-700mb-to-67mb/README.md) | The AutoVerse (mobile, multiplayer open world) | APK about 90% smaller; content streams from CCD and is cached |

### Live ops and remote content
| Case study | Project | Result |
|---|---|---|
| [An offline-first, tamper-safe live-content pipeline for a Unity game](case-studies/live-ops-and-remote-content/offline-first-live-content/README.md) | The AutoVerse | Content, branding and missions change in production with no new app build |

### Multiplayer networking
| Case study | Project | Result |
|---|---|---|
| [Adding Photon Fusion multiplayer to a finished single-player game without rewriting it](case-studies/multiplayer-networking/multiplayer-retrofit-adapter-layer/README.md) | The AutoVerse | 16 game scripts touched (about 31 lines); character and car packages unmodified |
| [One city, one traffic: sharing single-player traffic AI across phones](case-studies/multiplayer-networking/shared-traffic-ai-host-simulated/README.md) | The AutoVerse | 12 bytes per car; traffic survives the host leaving |
| [Four players, one car: race-free seat arbitration in Photon Fusion Shared Mode](case-studies/multiplayer-networking/shared-car-seats-fusion-shared-mode/README.md) | The AutoVerse | No double-booked seats and no lost requests, tested on 3 phones |

### XR and mixed reality
| Case study | Project | Result |
|---|---|---|
| [From Revit to Meta Quest: streaming house models into mixed reality and placing them reliably](case-studies/xr-mixed-reality/revit-to-quest-house-placement/README.md) | DEZNAR (Sahar Home Design) | New houses go from Revit to the headset with no app build; door-aligned, floor-grounded placement |
| [Two-hand pinch scaling on Meta Quest that ignores hand-tracking noise](case-studies/xr-mixed-reality/two-hand-pinch-scaling/README.md) | DEZNAR (Sahar Home Design) | 0.25×–4× resize from a floor pivot; release frames and tracking glitches ignored |

## Topics
Unity 6 · C# · Addressables · Unity Cloud Content Delivery · AssetBundles · runtime glTF · Android build optimisation · live ops · Photon Fusion · Meta Quest / XR

## License
The code samples are MIT-licensed. The text and images are all rights reserved, and screenshots belong to their owners. See [LICENSE](LICENSE).

## About
Unity & XR Software Engineer: Meta Quest, AR/VR, Photon Fusion multiplayer, mobile optimisation and runtime content systems.
