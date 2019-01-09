Configuration

First you need to create your NetworkClientConfiguration configuration with your custom or one of the provided session manager drivers. We're going to use the AlamofireSessionManager.

```swift
struct MainAPIConfiguration: NetworkClientConfiguration {
    let baseUrl = "https://api.example.com"
    let sessionManager = AlamofireSessionManager()
}
```

Now we can pass this configuration to the network client.

```swift
let networkClient = NetworkClient(configuration: MainAPIConfiguration())
```