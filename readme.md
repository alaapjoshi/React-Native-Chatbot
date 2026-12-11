<p align="center"><img src="docs/images/banner.png" alt="React Native Chatbot with an example conversation on iPhone"></p>

React Native Chatbot is a small Expo app for developers learning to send prompts to the OpenAI API and display replies in a chat interface.

![React Native 0.71.8](https://img.shields.io/badge/React_Native-0.71.8-007BFF)
![Expo SDK 48](https://img.shields.io/badge/Expo_SDK-48-000020)
[![MIT license](https://img.shields.io/badge/license-MIT-007BFF)](LICENSE)

## Highlights

- **3 launch targets** with dedicated Expo scripts for Android, iOS, and web.
- **121 lines in `App.js`** cover the chat UI, message state, and API request.
- User prompts and assistant replies appear in distinct bubbles in a scrollable chat.

## Screenshots

| Example conversation | Empty chat |
| --- | --- |
| <img src="assets/example_screen.png" alt="iPhone chat showing a trigonometry question and the assistant's reply" width="240"> | <img src="assets/black_screen.png" alt="Empty iPhone chat with a message field and Send button" width="240"> |

## How it works

Tap Send to add your message to the chat. Axios posts the prompt and a system instruction to the OpenAI Chat Completions endpoint. React Native's `FlatList` displays the reply when it arrives.

## Run it

```sh
npm ci
npm start
```

To launch directly on a target, use `npm run android`, `npm run ios`, or `npm run web`.

The UI starts with an empty API key. To try replies in a local demo, set `apiKey` in [App.js](App.js) and use an account with access to the configured `gpt-3.5-turbo` model. Keep the key out of commits and distributed builds.

## Stack

React Native 0.71.8, React 18.2, Expo SDK 48, Axios, and the OpenAI Chat Completions API.

## Notes

- Chat history lives in memory and clears when the app restarts. Each request carries only the current prompt and system instruction.
- API errors are logged to the console. The repo includes no automated tests.
- A deployment would need a backend to keep the API key out of the client.

Released under the [MIT license](LICENSE).
