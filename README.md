# LinkedIn Clone (Flutter)

A LinkedIn-style mobile app built with Flutter: a scrolling feed of posts, a notifications screen, and a chat list that opens into a conversation. Built as a mobile development coursework project, so the data is local sample content rather than a backend.

## Screens

| Screen | File | What it does |
|---|---|---|
| Shell | `main.dart` | Material app with a bottom navigation bar (Home, Notifications, Chat), a search field in the app bar, and the profile avatar. |
| Feed | `home.dart` | `ListView` of post cards: author, avatar, text, image, like and comment counts. |
| Notifications | `notifications.dart` | List of notification entries with icon, text and time. |
| Chats | `chat.dart` | Conversation list with avatar, name, last message and timestamp. |
| Chat detail | `chat_detail.dart` | Single conversation view with message bubbles and an input row. |

## Structure

```
main.dart            app shell and bottom navigation
home.dart            feed screen
notifications.dart   notifications screen
chat.dart            conversation list
chat_detail.dart     one conversation
models/
  post_model.dart        Post (author, images, text, likes, comments)
  notification_model.dart
  chat_model.dart
  message_model.dart
assets/images/       avatars, post images and icons used by the sample data
```

State is plain `StatefulWidget` state and the sample posts, chats and notifications are defined as lists in the screens. There is no network layer, database or authentication.

## Run

```bash
flutter pub get
flutter run
```

Requires a Flutter SDK (Dart 3 or newer) and an emulator or connected device. The project is a single Flutter app: the Dart files sit at the repository root next to `pubspec.yaml`.

## Notes

- The app targets phones only. Layout is built for a narrow portrait screen.
- The sample images are bundled assets and are used for demonstration only.
