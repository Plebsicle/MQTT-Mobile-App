# HiveMQ Cloud React Native Demo

This Expo React Native app connects to a HiveMQ Cloud MQTT broker over secure WebSockets and publishes a fixed test message to the `fan/on` topic.

## Setup

Create a `.env` file in the project root:

```env
EXPO_PUBLIC_HIVEMQ_BROKER_URL=your-cluster.s1.eu.hivemq.cloud
EXPO_PUBLIC_HIVEMQ_PORT=8884
EXPO_PUBLIC_HIVEMQ_USERNAME=your-hivemq-username
EXPO_PUBLIC_HIVEMQ_PASSWORD=your-hivemq-password
```

Install dependencies and run the app:

```powershell
npm install
npx expo start --clear
```

## Notes

- Use port `8884` for secure WebSockets.
- The app connects on startup.
- Press the button to publish `Hello from React Native! Connection Working.` to `fan/on`.
- For development only: `EXPO_PUBLIC_` variables are bundled into the client app.
